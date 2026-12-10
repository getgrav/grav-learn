---
title: Empty Trash
api:
    method: DELETE
    path: '/flex-objects/{type}/trash'
    description: 'Delete every entry in the directory''s trash for good. Needs `delete` on the directory.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
    request_example: ''
    response_example: '{"data": {"purged": 2}}'
    response_codes:
        - code: '200'
          description: 'Emptied. `purged` is the number of entries removed.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing `api.access` or the directory''s `delete` permission.'
        - code: '404'
          description: 'Directory not found or not enabled, or a directory that never has a trash.'
        - code: '503'
          description: 'The directory is being moved between storages (`flex_storage_migrating`). Try again later.'
---
Removes the entries of this directory, with their stored data and media copies. Unlike [Purge Trash Entry](#purge-trash-entry) it needs `delete` on this directory only: the entries that other directories hold in the same batches stay in their own trash. An empty trash answers `{"data": {"purged": 0}}`. Flex Objects 2.0.0 and later.
