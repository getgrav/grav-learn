---
title: Upload Draft Media
api:
    method: POST
    path: '/flex-objects/{type}/drafts/{draft}/media'
    description: 'Upload one or more files to a draft. The same checks as for object media apply.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: draft
          type: string
          required: true
          description: 'The draft id: a UUID v4 the client makes up (for example `crypto.randomUUID()`). Stored in lower case.'
        - name: file
          type: file
          required: true
          description: 'File(s) to upload (multipart/form-data). Nested fields like `file[]` are supported.'
    request_example: ''
    response_example: '{"data": [{"filename": "cover.png", "url": "/tmp/flex-objects/drafts/books/3f2b8c1e-7a4d-4e5f-9b6a-2c1d0e9f8a7b/cover.png", "type": "image/png", "size": 298, "dimensions": {"width": 60, "height": 40}, "thumbnail_url": "/api/v1/thumbnails/15466c8510e29a19a2cc96b44913f6a7.png", "modified": "2026-12-10T08:54:39+00:00"}], "meta": {"uploaded": ["cover.png"]}}'
    response_codes:
        - code: '201'
          description: 'File(s) uploaded. `data` lists every file in the draft, and `meta.uploaded` the names this request stored its files under.'
        - code: '400'
          description: 'The draft id is not a UUID v4.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `create` permission, or the draft belongs to another user.'
        - code: '404'
          description: 'Directory type not found or not enabled.'
        - code: '422'
          description: 'No file supplied, a disallowed file type or size, a name reserved for the object''s own data file (such as `item.json`), or a directory without per-object media folders.'
---

Send the file as a `multipart/form-data` request, not JSON. Uploads are validated against Grav's dangerous-extensions list and a 64 MB size cap, exactly as for [Upload Object Media](#upload-object-media), and the same extra form fields `random_name`, `avoid_overwriting`, `accept` and `filesize` (in MB) work. Because those can rename a file, `meta.uploaded` names what each file was stored as. `data` stays the whole list of files in the draft. The `Location` header points at the draft's media list.

The object's own data file shares the media folder once it is created, so a file with its name (for example `item.json` on folder storage) is refused. When you create the object with `_draft`, files that can't be moved stay in the draft and are named in `meta.media_failed` of the create response. See [Create Object](#create-object).

Flex Objects 2.0.0 and later.
