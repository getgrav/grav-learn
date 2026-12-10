---
title: Purge Trash Entry
api:
    method: DELETE
    path: '/flex-objects/{type}/trash/{id}'
    description: 'Delete the entry''s whole batch from the trash for good. Needs `delete` on every directory in the batch.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: id
          type: string
          required: true
          description: 'The trash entry id, a UUID v4 from [List Trash](#list-trash). Any other value, or the id of an entry of another directory, answers 404.'
    request_example: ''
    response_example: '{"data": {"purged": 3}}'
    response_codes:
        - code: '200'
          description: 'Purged. `purged` is the number of entries removed.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing `api.access` or the directory''s `delete` permission, or `delete` on another directory of the batch (`flex_trash_forbidden`, with `types`).'
        - code: '404'
          description: 'Directory not found or not enabled, a directory that never has a trash, or no such entry.'
        - code: '503'
          description: 'The directory is being moved between storages (`flex_storage_migrating`). Try again later.'
---
Removes every entry of the batch the entry belongs to, with its stored data and media copy, for good. A batch is never split: the entries of the other directories it holds go too. The caller needs `api.access` and `delete` on the directory of the entry and on every directory the batch holds entries of, or none is removed. Flex Objects 2.0.0 and later.

```json
{
  "status": 403,
  "title": "Forbidden",
  "code": "flex_trash_forbidden",
  "detail": "Purging this batch needs permission to delete items in: reviews.",
  "types": ["reviews"]
}
```

Nothing else changes: the live objects stay as they are. There is no tool for this in the MCP manifest.
