---
title: Get Trash Entry
api:
    method: GET
    path: '/flex-objects/{type}/trash/{id}'
    description: 'Return one trash entry with the object as it was stored, the other entries of its batch, the references the delete cleared and the objects it could not keep. Needs `delete` and `read` on the directory.'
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
    response_example: '{"data": {"id": "79d46ddd-223d-4ab6-8cd8-6ab226e3c1f4", "key": "kindred", "label": "Kindred", "deleted_at": 1796899800, "deleted_by": "editor", "batch": "b2e94f60-1c8d-4a37-8f5e-6d0a7c3e91b8", "root": true, "depth": 0, "batch_size": 3, "batch_root": {"type": "books", "key": "kindred", "label": "Kindred"}, "media": false, "object": {"__label": "Kindred", "key": "kindred", "published": true, "title": "Kindred", "author": "butler", "genres": ["scifi"], "genre": "scifi", "year": 1979, "released": "1979-06-01", "tags": ["time travel"]}, "batch_entries": [{"id": "79d46ddd-223d-4ab6-8cd8-6ab226e3c1f4", "type": "books", "key": "kindred", "label": "Kindred", "root": true, "depth": 0}, {"id": "0a5c7e31-9d24-4f8b-b6e2-5d1c3a9f7e40", "type": "reviews", "key": "kindred-marta", "label": "Marta on Kindred", "root": false, "depth": 1}, {"id": "c83b1d6f-2a7e-4915-9e0b-84f5a2c6d3b7", "type": "reviews", "key": "kindred-priya", "label": "Priya on Kindred", "root": false, "depth": 1}], "batch_hidden": 0, "nullified": [], "lost": []}}'
    response_codes:
        - code: '200'
          description: 'Success.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing `api.access`, the directory''s `delete` permission or its `read` permission.'
        - code: '404'
          description: 'Directory not found or not enabled, a directory that never has a trash, or no such entry.'
---
The entry has the fields of a row of [List Trash](#list-trash), with these added. The caller needs `delete` and `read` on the directory. Flex Objects 2.0.0 and later.

- `object`: the stored data, serialized as [Get Object](#get-object) would for this caller, with `__label` first. Password fields, account credentials and fields the caller fails a `security@` rule for are left out, as [Get Object](#fields-the-caller-may-not-read) describes, and when the blueprint can't be checked only the directory's list columns are returned. There is no `__meta` and no `__related`.
- `batch_entries`: the entries of the whole batch in restore order, the root first and then the cascaded entries, shallowest first. Each has `id`, `type`, `key`, `label`, `root` and `depth`, and is listed only when the caller may list its directory. `batch_hidden` counts the entries left out.
- `nullified`: the references the delete cleared in other objects, which a restore puts back where it is safe. Each has the `type` and `key` of the referring object, the `relation` field and the `removed` keys. Only references in directories the caller may list are named.
- `lost`: the objects the delete removed for good, because their directory has no trash, as `type` and `key`. Again only directories the caller may list.

Deleting the genre `humour` clears it from the books that list it, so its entry carries:

```json
{
  "nullified": [
    {"type": "books", "key": "guards-guards", "relation": "genres", "removed": ["humour"]},
    {"type": "books", "key": "small-gods", "relation": "genres", "removed": ["humour"]}
  ],
  "lost": []
}
```

The MCP manifest has no tool for reading one entry.
