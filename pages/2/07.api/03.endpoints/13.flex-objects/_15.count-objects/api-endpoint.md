---
title: Count Objects
api:
    method: GET
    path: '/flex-objects/{type}/count'
    description: 'Return the number of objects in a Flex directory, read from its index without loading any object.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
    request_example: ''
    response_example: '{"data": {"count": 10}}'
    response_codes:
        - code: '200'
          description: 'Success.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `list` permission.'
        - code: '404'
          description: 'Directory type not found or not enabled.'
---

Admin2 uses this as the badge on a directory's sidebar entry, so the number refreshes without reloading the sidebar. The count comes from the directory index and takes no search, filters or site publish filter, the same number the overview in [List Directories](#list-directories) shows as `count`. A directory whose storage can't be read reports `0`.

Flex Objects 2.0.0 and later.
