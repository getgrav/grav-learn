---
title: Restore Trash Entry
api:
    method: POST
    path: '/flex-objects/{type}/trash/{id}/restore'
    description: 'Bring a deleted object back from the trash, with everything deleted along with it unless `scope` says otherwise. Needs `create` on every directory it writes to.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: id
          type: string
          required: true
          description: 'The trash entry id, a UUID v4 from [List Trash](#list-trash). Any other value, or the id of an entry of another directory, answers 404.'
        - name: scope
          type: string
          required: false
          description: '`batch` (default) restores the whole batch the entry belongs to, parents first. `entry` restores only this entry.'
    request_example: '{"scope": "batch"}'
    response_example: '{"data": {"restored": [{"type": "genres", "key": "humour"}], "relinked": [{"type": "books", "key": "guards-guards", "relation": "genres"}, {"type": "books", "key": "small-gods", "relation": "genres"}], "skipped": [], "dangling": [], "lost": [], "failed": []}}'
    response_codes:
        - code: '200'
          description: 'Restored. The body lists what came back, what was put back, what was skipped and what could not be.'
        - code: '400'
          description: '`scope` is not `batch` or `entry`.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing `api.access` or the directory''s `create` permission, or `create` on another directory of the batch (`flex_trash_forbidden`, with `types`).'
        - code: '404'
          description: 'Directory not found or not enabled, a directory that never has a trash, or no such entry.'
        - code: '409'
          description: 'An object with the same key exists again (`flex_trash_conflict`), the entry belongs to an object that is not there (`flex_trash_dangling`), or a directory of the batch is not enabled (`flex_trash_unavailable`).'
        - code: '500'
          description: 'The restore stopped partway (`flex_trash_restore_failed`).'
        - code: '503'
          description: 'The directory is being moved between storages (`flex_storage_migrating`). Try again later.'
---
Restoring writes each object back exactly as it was stored, through a normal save, so the usual events fire and search indexes see it. No validation runs, so an object comes back even when its blueprint has changed since. Its media is copied back. Flex Objects 2.0.0 and later.

With `scope` `batch` (the default) every entry of the batch comes back, parents before children: the root, then the cascaded entries shallowest first, then the references the delete cleared. With `entry` only this entry comes back. That is refused with `flex_trash_dangling` while an object the entry cascades from is not there, such as a review whose book is still in the trash: restore the batch instead.

## Permissions

The caller needs `api.access` and `create` on the entry's directory, and then `create` on every directory the restore writes to, which is more than one when the batch crosses directories. An API key limited to some scopes is capped by them. A reference put back needs `update` on the directory of the referring object and permission to see the relation field. Without them that reference is skipped with the reason `forbidden`, which is not an error, and the rest of the restore goes ahead.

## The result

| Part | Meaning |
|------|---------|
| `restored` | The objects that came back, as `type` and `key`. |
| `relinked` | References that were put back, by referring object (`type`, `key`) and `relation` field. A single relation that is empty gets its key back. A multiple relation gets the keys it lost added again. |
| `skipped` | References left as they are, each with a `reason`: `changed` (a single relation holds another value now), `missing` (the referring object, or the relation, is gone) or `forbidden` (the caller may not change it). |
| `dangling` | Relations of restored objects that point at objects that no longer exist: the object's `type` and `key`, the `relation` field and the missing `keys`. The object still comes back as stored. |
| `lost` | Objects the delete removed for good, because their directory has no trash, as `type` and `key`. |
| `failed` | Parts that could not be written, each with `type`, `key`, `part` (`media`, or `relink` with the `relation`) and a `message`. The entry stays in the trash, and restoring it again finishes the job. |

`skipped`, `lost` and `failed` list only directories the caller may list, and `dangling` only relations the caller may see that point at a directory the caller may list. An entry leaves the trash once its object, its media and the references it puts back are all written. The response carries an `X-Invalidates` header with a `flex-objects:<type>:list` tag for each directory written to.

## Refusals

These answer with `application/problem+json` and a `code`. Nothing is restored for the first three.

```json
{
  "status": 409,
  "title": "Conflict",
  "code": "flex_trash_conflict",
  "detail": "\"Kindred\" exists again, so it cannot be restored. Delete or rename the live item first.",
  "conflicts": [{"type": "books", "key": "kindred", "label": "Kindred"}]
}
```

- `409` `flex_trash_conflict`: an object with the same key is live again. `conflicts` lists each with `type`, `key` and `label`. The label comes from the stored data as the caller may see it.
- `409` `flex_trash_dangling`: `scope` `entry` on an entry that cascades from an object that isn't there. `missing` lists each missing object as `type`, `key` and the `relation` field.
- `409` `flex_trash_unavailable`: a directory of the batch is not enabled now. `types` names them.
- `403` `flex_trash_forbidden`: `types` names the directories the caller may not create in.
- `500` `flex_trash_restore_failed`: the restore stopped at one object. `restored` lists what is back and `failed` what could not be written. The rest is still in the trash, and restoring again finishes it.

An MCP server offers this route as `flex_restore_trash`, with the same `scope`.
