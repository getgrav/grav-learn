---
title: List Related Objects
api:
    method: GET
    path: '/flex-objects/{type}/{key}/related/{name}'
    description: 'List the objects a relation of an object leads to, in either direction: the targets of a relation field of the object, or the objects whose relation field points at it. Rows come from the related directory''s own list, with `meta.related` describing the relation.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: key
          type: string
          required: true
          description: 'The object key.'
        - name: name
          type: string
          required: true
          description: 'A relation field of the directory, or the reverse name of a relation that points at it.'
        - name: page
          type: integer
          required: false
          description: 'Page number for pagination (default 1).'
        - name: per_page
          type: integer
          required: false
          description: 'Results per page, as on List Objects.'
        - name: search
          type: string
          required: false
          description: 'Same as on List Objects, applied to the related directory.'
        - name: filters
          type: object
          required: false
          description: 'Same as on List Objects, applied to the related directory.'
        - name: sort
          type: string
          required: false
          description: 'Same as on List Objects. Without it a forward relation keeps the stored order.'
        - name: order
          type: string
          required: false
          description: '`asc` or `desc`.'
        - name: fields
          type: string
          required: false
          description: 'Columns to return, as on List Objects.'
        - name: include
          type: string
          required: false
          description: 'Relation fields of the related directory to include, as on List Objects.'
    request_example: ''
    response_example: '{"data": [{"key": "wizard", "title": "A Wizard of Earthsea", "year": 1968, "__label": "A Wizard of Earthsea"}, {"key": "left-hand", "title": "The Left Hand of Darkness", "year": 1969, "__label": "The Left Hand of Darkness"}, {"key": "dispossessed", "title": "The Dispossessed", "year": 1974, "__label": "The Dispossessed"}], "meta": {"pagination": {"page": 1, "per_page": 20, "total": 3, "total_pages": 1}, "related": {"name": "books", "direction": "inverse", "type": "books", "field": "author", "multiple": false}}, "links": {"self": "/api/v1/flex-objects/authors/le-guin/related/books?page=1&per_page=20"}}'
    response_codes:
        - code: '200'
          description: 'Success.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '404'
          description: 'Directory, object or relation not found, or the caller may not list the directory, follow the relation or list the other directory.'
---

Returns the objects a relation of one object leads to, as rows of the related directory's own list: its list columns, `__label`, `__related` and `__media`, in the standard paginated envelope. The query accepts the same `page`, `per_page`, `search`, `filters`, `sort`, `order`, `fields` and `include` as [List Objects](#list-objects) does for the returned directory, and `meta.related` says what was followed.

`{name}` is one of two things, so the same route works in both directions:

- **A relation field of `{type}`** (forward). `GET /flex-objects/books/hobbit/related/genres` lists the genres of the book, in the order they are stored unless you sort. Keys of objects that no longer exist are left out. The caller has to be able to see the field (`read`, or `list` when the field is a list column) and to list the related directory.
- **A reverse name** (inverse). `GET /flex-objects/authors/le-guin/related/books` lists the books whose `author` field holds `le-guin`. The reverse name is the `inverse` of the relation field (it defaults to the type of the directory that holds the field, and `inverse: false` hides it). The caller has to be able to list the other directory and filter it by that field.

`meta.related` is `{"name", "direction": "forward" or "inverse", "type", "field", "multiple"}`: the directory the rows come from and the field that links them.

A caller who may not list `{type}` gets `404` for any key, so the route says nothing about which objects exist. A name the caller may not use also answers `404`, the same as an unknown one, and the `detail` lists only the relations the caller can use. A relation to a directory the caller can't see is never named, and neither is the permission it lacks. For example, a caller without `list` on `authors` asking `books/hobbit/related/author` gets:

```json
{"status": 404, "title": "Not Found", "detail": "'books' has no relation 'author'. Relations: genres."}
```

A forward relation returns rows of the target directory, here the genres of a book:

```json
{"data": [{"key": "fantasy", "title": "Fantasy", "__label": "Fantasy"}, {"key": "classic", "title": "Classic", "__label": "Classic"}], "meta": {"pagination": {"page": 1, "per_page": 20, "total": 2, "total_pages": 1}, "related": {"name": "genres", "direction": "forward", "type": "genres", "field": "genres", "multiple": true}}, "links": {"self": "/api/v1/flex-objects/books/hobbit/related/genres?page=1&per_page=20"}}
```

Flex Objects 2.0.0 and later, with Grav 2.2.43 or later.
