---
title: List Draft Media
api:
    method: GET
    path: '/flex-objects/{type}/drafts/{draft}/media'
    description: 'List the files uploaded to a draft: media added on the create screen before the object exists.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: draft
          type: string
          required: true
          description: 'The draft id: a UUID v4 the client makes up (for example `crypto.randomUUID()`). Stored in lower case.'
    request_example: ''
    response_example: '{"data": [{"filename": "cover.png", "url": "/tmp/flex-objects/drafts/books/3f2b8c1e-7a4d-4e5f-9b6a-2c1d0e9f8a7b/cover.png", "type": "image/png", "size": 298, "dimensions": {"width": 60, "height": 40}, "thumbnail_url": "/api/v1/thumbnails/15466c8510e29a19a2cc96b44913f6a7.png", "modified": "2026-12-10T08:54:39+00:00"}]}'
    response_codes:
        - code: '200'
          description: 'Success.'
        - code: '400'
          description: 'The draft id is not a UUID v4.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `create` permission, or the draft belongs to another user.'
        - code: '404'
          description: 'Directory type not found or not enabled.'
        - code: '422'
          description: 'The directory has no per-object media folder (single-file storage).'
---

Flex Objects 2.0.0 and later. A file field on the create screen has no object to attach files to yet. Draft media solves that: the client makes up a draft id (a UUID v4), uploads files under it, and sends the id as `_draft` in the [Create Object](#create-object) request. The files then move into the new object's media folder and the draft is removed. The three draft routes are [List Draft Media](#list-draft-media), [Upload Draft Media](#upload-draft-media) and [Delete Draft Media](#delete-draft-media).

A draft needs a directory whose objects have their own media folder (`media.per_object` in [Get Directory Metadata](#get-directory-metadata)), and the `create` permission on it. The draft belongs to the user who uploaded to it first. Anyone else gets `403`. Drafts older than a day are removed whenever somebody uploads to a draft. Files wait in `tmp://flex-objects/drafts/<type>/<draft>/` until then.

A draft nobody has uploaded to yet lists no files, and so does a draft after its object was created, since the draft is gone by then.
