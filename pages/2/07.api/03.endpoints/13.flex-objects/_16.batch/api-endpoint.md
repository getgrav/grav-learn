---
title: Batch Update or Delete
api:
    method: POST
    path: '/flex-objects/{type}/batch'
    description: 'Update or delete several objects of a directory in one request. Every key is reported on its own, so a partial failure still answers 200.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: action
          type: string
          required: true
          description: '`delete` or `update`.'
        - name: keys
          type: array
          required: true
          description: 'The object keys to act on (1 to 500).'
        - name: data
          type: object
          required: false
          description: 'Required for `update`: the field values to merge into every object.'
        - name: permanent
          type: boolean
          required: false
          description: 'For `delete`: `true` skips the trash and deletes for good. Only the JSON value `true` counts. Without it, a directory with `trash` on moves each object to the trash (Flex Objects 2.0.0 and later).'
        - name: lang
          type: string
          required: false
          description: 'A language code such as `fr`, in the query string (Flex Objects 2.1.0 and later). For `update`: write `data` into that translation. Ignored for `delete`.'
    request_example: '{"action": "delete", "keys": ["asimov", "tolkien", "nope"]}'
    response_example: '{"data": {"results": [{"key": "asimov", "ok": true, "trash": "9d3c5e72-1f48-4b06-a7d9-2e6b8f0c4a31"}, {"key": "tolkien", "ok": false, "error": "J. R. R. Tolkien can''t be deleted while other items point to it.", "code": "flex_restricted", "blockers": [{"relation": "books", "type": "books", "field": "author", "title": "Books", "count": 2, "items": [{"key": "fellowship", "label": "The Fellowship of the Ring"}, {"key": "hobbit", "label": "The Hobbit"}]}]}, {"key": "nope", "ok": false, "error": "Object ''nope'' not found in ''authors''."}], "ok": 1, "failed": 2}}'
    response_codes:
        - code: '200'
          description: 'The request was handled. Check `results`: `ok` and `failed` count the keys that succeeded and failed.'
        - code: '400'
          description: 'Unknown `action`, missing or oversized `keys`, or an update without usable `data`.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `update` or `delete` permission, or the directory is `user-accounts` or `user-groups`.'
        - code: '404'
          description: 'Directory type not found or not enabled.'
---

Update or delete up to 500 objects in one request. The permission for the action (`update` or `delete` on the directory) is checked once. Then every key is handled on its own, so one failure doesn't stop the rest, and the answer is `200` even when some keys failed. Admin2 uses it for bulk actions and for inline toggles (one key).

A request is refused with `400` when `action` is not `delete` or `update`, `keys` is empty or holds more than 500 keys, or an update has no `data` (or `data` holds no field of the blueprint). Duplicate keys are handled once. The `user-accounts` and `user-groups` directories can't be changed this way, and `pages` is not served by the generic routes at all.

## Update

`data` is merged into each object and validated like a single `PATCH` (no `If-Match`). Only fields of the blueprint are used; storage and meta fields are dropped. Relation fields follow the same rules as on [Update Object](#update-object), per key. Each result has `key` and `ok`, plus `error` when the key failed. Here two books are updated and one key doesn't exist:

```json
{"data": {"results": [{"key": "hobbit", "ok": true}, {"key": "fellowship", "ok": true}, {"key": "missing", "ok": false, "error": "Object 'missing' not found in 'books'."}], "ok": 2, "failed": 1}}
```

An object that fails validation reports the problem as plain text, without the HTML markup the single endpoints carry:

```json
{"data": {"results": [{"key": "hobbit", "ok": false, "error": "Validation failed: Invalid input in \"Author\""}], "ok": 0, "failed": 1}}
```

## Delete

Each key is checked the way a single [Delete Object](#delete-object) is. A key that is blocked, too large or not allowed reports the same `code` as the single delete (`flex_restricted` with `blockers`, `flex_delete_too_large` with `writes`, `flex_delete_forbidden` with `directories`) next to its `error` text. The deletes of one request may change at most 500 other objects together (nullified and cascaded objects count). The key that would go past the limit, and every key after it, answers `flex_delete_too_large` without running.

```json
{"data": {"results": [{"key": "classic", "ok": false, "error": "Deleting Classic also changes items you don't have permission to change.", "code": "flex_delete_forbidden", "directories": [{"type": "books", "action": "update", "title": "Books"}]}, {"key": "fantasy", "ok": false, "error": "Deleting Fantasy also changes items you don't have permission to change.", "code": "flex_delete_forbidden", "directories": [{"type": "books", "action": "update", "title": "Books"}]}], "ok": 0, "failed": 2}}
```

The same events a single save or delete fires are fired for every key that succeeds. The `X-Invalidates` header names the list and each changed key; for more than 20 keys it names only the list and the action, so proxies don't reject a long header.

With `trash` on for the directory, each key that went to the trash has `trash`, the id of the entry that restores that delete and what it cascaded to. A key whose own object did not go to the trash has none (a delete in a directory without a trash, `permanent`, or an object whose cascade only reached other directories' trash). Send `"permanent": true` with `delete` to skip the trash for the whole request. See [Delete Object](#the-trash) and [Restore Trash Entry](#restore-trash-entry).

```json
{"data": {"results": [{"key": "fantasy", "ok": true, "trash": "6a9d3f12-c5b8-4e07-9d41-3b7e0a8c5f26"}, {"key": "crime", "ok": true, "trash": "0c71e4a9-5d2b-4f83-b19e-7a3d6c8e2f05"}], "ok": 2, "failed": 0}}
```

Flex Objects 2.0.0 and later.

## Translations

Flex Objects 2.1.0 and later. `POST /flex-objects/books/batch?lang=fr` with `"action": "update"` writes `data` into the French translation of every key, with the rules of [Update Object](#update-object): only translatable fields are written, `""` removes a field's own value, and the shared fields in `data` are left alone. The answer lists them in `ignored`, and the envelope has `meta.ignored` and `meta.language`.

```json
{"data": {"results": [{"key": "hobbit", "ok": true}, {"key": "dune", "ok": true}], "ok": 2, "failed": 0, "ignored": ["year"]}}
```

A batch update in a translation whose `data` holds only shared fields answers `400`: "A batch update in a translation may only set translatable fields: shared fields are edited in the source language." A batch `delete` always deletes each item in every language, whatever `lang` says.
