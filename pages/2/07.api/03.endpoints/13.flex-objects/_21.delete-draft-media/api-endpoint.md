---
title: Delete Draft Media
api:
    method: DELETE
    path: '/flex-objects/{type}/drafts/{draft}/media/{filename}'
    description: 'Delete a single file from a draft (along with any `.meta.yaml` sidecar).'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: draft
          type: string
          required: true
          description: 'The draft id: a UUID v4 the client makes up (for example `crypto.randomUUID()`). Stored in lower case.'
        - name: filename
          type: string
          required: true
          description: 'The file name to delete, as listed in the draft.'
    request_example: ''
    response_example: ''
    response_codes:
        - code: '204'
          description: 'File deleted.'
        - code: '400'
          description: 'The draft id is not a UUID v4.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `create` permission, or the draft belongs to another user.'
        - code: '404'
          description: 'Directory type not found, or the file is not in this draft.'
        - code: '422'
          description: 'The directory has no per-object media folder (single-file storage).'
---

Returns no content on success. Flex Objects 2.0.0 and later.
