---
title: Delete Object
api:
    method: DELETE
    path: '/flex-objects/{type}/{key}'
    description: 'Delete an object from a Flex directory. For folder-based directories this also removes the object''s folder, including any attached media. Relations between directories are checked first: `restrict` blocks the delete, `nullify` clears the key on the objects that hold it and `cascade` deletes them.'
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
    response_example: ''
    response_codes:
        - code: '204'
          description: 'Object deleted.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `delete` permission, a delete that would change objects in a directory the caller may not change (`flex_delete_forbidden`), or the directory is `user-accounts` or `user-groups`, which must be changed through the Users and Groups endpoints.'
        - code: '404'
          description: 'Directory or object not found.'
        - code: '409'
          description: 'Blocked by a `restrict` relation (`flex_restricted`) or too large (`flex_delete_too_large`).'
---

Returns no content on success.

## Relations and `on_delete`

Each relation field says what deleting the object it points at does to the objects that hold it. Flex Objects 2.0.0 and later check this before anything is written:

- `restrict` (the default): the delete is refused while any object still points at this one.
- `nullify`: the key is removed from those objects, which are saved.
- `cascade`: those objects are deleted too, and so on down the chain.

Use [Get References](#get-references) to see what a delete would do. A delete that can't go ahead answers with an `application/problem+json` body and a `code`:

### 409 `flex_restricted`

Objects still point at this one through a `restrict` relation. `blockers` lists each relation (the reverse name, the directory, the field and its count). `items` holds up to 10 of the objects by key and label, and only for directories the caller may list and filter by that field. Otherwise only `count` is given.

```json
{
  "status": 409,
  "title": "Conflict",
  "code": "flex_restricted",
  "detail": "J. R. R. Tolkien can't be deleted while other items point to it.",
  "blockers": [
    {
      "relation": "books",
      "type": "books",
      "field": "author",
      "title": "Books",
      "count": 2,
      "items": [
        {
          "key": "fellowship",
          "label": "The Fellowship of the Ring"
        },
        {
          "key": "hobbit",
          "label": "The Hobbit"
        }
      ]
    }
  ]
}
```

### 409 `flex_delete_too_large`

The delete would change more than 500 other objects (the nullified and cascaded ones together). `writes` is the number it reached when planning stopped.

```json
{
  "status": 409,
  "title": "Conflict",
  "code": "flex_delete_too_large",
  "detail": "The Long Read can't be deleted: it would change more than 500 other items.",
  "writes": 501
}
```

### 403 `flex_delete_forbidden`

The delete would change objects the caller has no right to change. Nullified objects are saved and cascaded ones are deleted, so the caller needs `update` on every directory a delete clears and `delete` on every directory it cascades into. Accounts can only be changed this way by a super admin, and a relation field the caller can't see is never cleared on their behalf. `directories` names the directory and the missing action.

```json
{
  "status": 403,
  "title": "Forbidden",
  "code": "flex_delete_forbidden",
  "detail": "Deleting Classic also changes items you don't have permission to change.",
  "directories": [
    {
      "type": "books",
      "action": "update",
      "title": "Books"
    }
  ]
}
```

The same 409 answers, with counts only, come from the Users and Groups endpoints when an account or group delete is blocked.
