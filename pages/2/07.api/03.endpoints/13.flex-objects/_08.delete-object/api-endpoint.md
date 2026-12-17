---
title: Delete Object
api:
    method: DELETE
    path: '/flex-objects/{type}/{key}'
    description: 'Delete an object from a Flex directory, to its trash when the directory has one. For folder-based directories without a trash this also removes the object''s folder, including any attached media. Relations between directories are checked first: `restrict` blocks the delete, `nullify` clears the key on the objects that hold it and `cascade` deletes them.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: key
          type: string
          required: true
          description: 'The object key.'
        - name: permanent
          type: string
          required: false
          description: 'Send `1` (or `true` or `yes`) to skip the trash and delete for good. Without it, a directory with `trash` on moves the object to the trash (Flex Objects 2.0.0 and later).'
    request_example: ''
    response_example: ''
    response_codes:
        - code: '204'
          description: 'Object deleted. When the object itself went to the trash, the `X-Flex-Trash-Entry` header names the entry that restores it.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `delete` permission, a delete that would change objects in a directory the caller may not change (`flex_delete_forbidden`), or the directory is `user-accounts` or `user-groups`, which must be changed through the Users and Groups endpoints.'
        - code: '404'
          description: 'Directory or object not found.'
        - code: '409'
          description: 'Blocked by a `restrict` relation (`flex_restricted`) or too large (`flex_delete_too_large`). See below.'
---

Returns no content on success. In a directory with [`trash`](/2/advanced/flex/trash) on, the object and the objects deleted with it are copied to the trash first, and the delete answers the same `204`.

## Relations and `on_delete`

Each relation field says what deleting the object it points at does to the objects that hold it. Flex Objects 2.0.0 and later check this before anything is written:

- `restrict` (the default): the delete is refused while any object still points at this one.
- `nullify`: the key is removed from those objects, which are saved.
- `cascade`: those objects are deleted too, and so on down the chain.

Use [Get References](#get-references) to see what a delete would do. A delete that can't go ahead answers with an `application/problem+json` body and a `code`:

### 409 `flex_restricted`

Objects still point at this one through a `restrict` relation. `blockers` lists each relation (the reverse name, the directory, the field and its count). `items` holds up to 10 of the objects by key and label, and only for directories the caller may list and filter by that field. Otherwise `items` is an empty list and the `count` is all there is.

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

## The trash

With `trash` on for the directory, a delete keeps the object, its media and everything it cascades to as one batch, which [Restore Trash Entry](#restore-trash-entry) brings back. Flex Objects 2.0.0 and later:

- The `204` carries an `X-Flex-Trash-Entry` header with the id of the entry that restores the delete, the head of its batch. It is sent only when the deleted object itself went to the trash. A delete in a directory without a trash sends none, even when its cascade put objects of other directories in their trash. Pass the id to [Restore Trash Entry](#restore-trash-entry), or list the entries with [List Trash](#list-trash).
- Add `?permanent=1` to skip the trash for this request: the object, and what it cascades to, are deleted for good, and there is no header. `true` and `yes` work too.
- If the trash copy can't be written, the delete doesn't happen.
- A refused delete (`flex_restricted`, `flex_delete_too_large`, `flex_delete_forbidden`) puts nothing in the trash.

```
DELETE /api/v1/flex-objects/books/small-gods
HTTP/1.1 204 No Content
X-Flex-Trash-Entry: 2701a017-5e28-4a0c-b657-c1760b70d7b1
X-Invalidates: flex-objects:books:list, flex-objects:books:delete:small-gods
```

[Batch Update or Delete](#batch) takes `"permanent": true` and gives each deleted key its own `trash` id.

## Translations

Flex Objects 2.1.0 and later. Deleting an object deletes it in every language, and `lang` is ignored. To remove one translation and keep the object, use [Delete Translation](#delete-translation).
