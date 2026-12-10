---
title: List Trash
api:
    method: GET
    path: '/flex-objects/{type}/trash'
    description: 'List the entries in the trash of a Flex directory, newest first, with paging and a search over label or key. Needs the directory''s `delete` permission.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: page
          type: integer
          required: false
          description: 'Page number (default 1).'
        - name: per_page
          type: integer
          required: false
          description: 'Entries per page. The API default is 20, capped at 1000.'
        - name: search
          type: string
          required: false
          description: 'Matches the entry''s label or its key, as a case-insensitive part of either.'
    request_example: ''
    response_example: '{"data": [{"id": "79d46ddd-223d-4ab6-8cd8-6ab226e3c1f4", "key": "kindred", "label": "Kindred", "deleted_at": 1796899800, "deleted_by": "editor", "batch": "b2e94f60-1c8d-4a37-8f5e-6d0a7c3e91b8", "root": true, "depth": 0, "batch_size": 3, "batch_root": {"type": "books", "key": "kindred", "label": "Kindred"}, "media": false}, {"id": "2701a017-5e28-4a0c-b657-c1760b70d7b1", "key": "small-gods", "label": "Small Gods", "deleted_at": 1796813400, "deleted_by": "editor", "batch": "e1f3a6c8-7b24-4d90-a3c5-9f08d2b46e17", "root": true, "depth": 0, "batch_size": 1, "batch_root": {"type": "books", "key": "small-gods", "label": "Small Gods"}, "media": false}], "meta": {"pagination": {"page": 1, "per_page": 20, "total": 2, "total_pages": 1}, "trash": {"enabled": true, "days": 30, "count": 2}}, "links": {"self": "/api/v1/flex-objects/books/trash?page=1&per_page=20"}}'
    response_codes:
        - code: '200'
          description: 'Success. `meta.trash` describes the directory''s trash.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing `api.access`, or the directory''s `delete` permission.'
        - code: '404'
          description: 'Directory type not found or not enabled, or a directory that never has a trash (`user-accounts`, `user-groups` and `pages`).'
---
Lists what deletes in a directory with [`trash`](/2/advanced/flex/trash) on have kept, newest first. Each entry stands for one deleted object. Flex Objects 2.0.0 and later. The caller needs `api.access` and `delete` on the directory, and an API key limited to some scopes is capped by them, as on every Flex route. Reading an entry in full also needs `read`: see [Get Trash Entry](#get-trash-entry).

| Field | Meaning |
|-------|---------|
| `id` | The entry's id, a UUID v4. The other trash routes take it. |
| `key` | The deleted object's key. |
| `label` | The object's label, built only from fields the caller may read. Without `list` on the directory it is the key. |
| `deleted_at` | Unix time of the delete. |
| `deleted_by` | The username that deleted it, or `null`. |
| `batch` | The id of the batch. A delete that cascades is one batch: the object that was deleted and everything deleted with it share it, whatever directory each is in. |
| `root` | `true` for the object the delete was asked for, `false` for an object it cascaded to. |
| `depth` | How far down the cascade the entry is: `0` for the root. |
| `batch_size` | How many entries the batch holds, in all directories. |
| `batch_root` | The `type`, `key` and `label` of the object that was deleted, or `null` when the caller may not list that object's directory. |
| `media` | Whether the entry kept a copy of the object's media files. |

`search` is applied before paging. `meta.trash` has `enabled` (whether the directory's `trash` is on now), `days` (how long entries are kept, `0` until purged by hand) and `count`, the number of entries the directory's trash holds in all, whatever the search or the page. A directory whose trash was turned off later still lists the entries it kept, with `enabled` false. A directory that never had one answers `200` with an empty list.

Listing also purges the entries that are past their retention, at most once an hour for each directory.

An MCP server such as [grav-mcp](https://github.com/getgrav/grav-mcp) offers this route as `flex_list_trash`.
