---
title: Get References
api:
    method: GET
    path: '/flex-objects/{type}/{key}/references'
    description: 'Say what deleting an object would do: whether a `restrict` relation blocks it, and for each relation that points at it how many objects would be cleared (`nullify`) or deleted (`cascade`). Nothing is changed.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: key
          type: string
          required: true
          description: 'The object key.'
    request_example: ''
    response_example: '{"data": {"blocked": false, "writes": 5, "relations": [{"relation": "books", "type": "books", "field": "genres", "title": "Books", "on_delete": "nullify", "field_label": "Genres", "count": 5, "items": [{"key": "dune", "label": "Dune"}, {"key": "fellowship", "label": "The Fellowship of the Ring"}, {"key": "hobbit", "label": "The Hobbit"}, {"key": "left-hand", "label": "The Left Hand of Darkness"}, {"key": "orient", "label": "Murder on the Orient Express"}]}]}}'
    response_codes:
        - code: '200'
          description: 'Success.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `delete` permission, or the directory is `user-accounts` or `user-groups`.'
        - code: '404'
          description: 'Directory or object not found.'
---

Answers "what happens if I delete this?" without deleting anything, so a client can word its confirmation. It reads the same plan the [Delete Object](#delete-object) request follows, and needs what the delete needs: the directory's `delete` permission. The `user-accounts` and `user-groups` directories are refused, since their deletes have their own endpoints.

- `blocked`: `true` when a `restrict` relation stops the delete (the `409 flex_restricted` case).
- `writes`: how many other objects the delete would update (`nullify`) or delete (`cascade`). Past 500 the delete is refused as too large.
- `relations`: one entry per relation field that points at this object: `relation` (the reverse name), `type` and `title` of the directory holding the field, `field` and `field_label`, `on_delete` (`restrict`, `nullify` or `cascade`), `count`, and `items`, up to 10 of the objects by `key` and `label`. `items` is only filled for directories the caller may list and filter by that field, otherwise only `count` tells how many.

Deleting the genre `classic` (the example response above) would clear it from 5 books. Deleting an author who still has books is blocked:

```json
{"data": {"blocked": true, "writes": 0, "relations": [{"relation": "books", "type": "books", "field": "author", "title": "Books", "on_delete": "restrict", "field_label": "Author", "count": 2, "items": [{"key": "fellowship", "label": "The Fellowship of the Ring"}, {"key": "hobbit", "label": "The Hobbit"}]}]}}
```

Deleting a book would also delete its reviews (`cascade`):

```json
{"data": {"blocked": false, "writes": 2, "relations": [{"relation": "reviews", "type": "reviews", "field": "book", "title": "Reviews", "on_delete": "cascade", "field_label": "Book", "count": 2, "items": [{"key": "hobbit-cozy", "label": "A cozy classic"}, {"key": "hobbit-slow", "label": "Slow start"}]}]}}
```

An object nothing points at gives an empty list:

```json
{"data": {"blocked": false, "writes": 0, "relations": []}}
```

Flex Objects 2.0.0 and later, with Grav 2.2.43 or later.
