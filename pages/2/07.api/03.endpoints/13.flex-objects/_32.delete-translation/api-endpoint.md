---
title: Delete Translation
api:
    method: DELETE
    path: '/flex-objects/{type}/{key}/translations/{lang}'
    description: 'Remove one language''s translation of an object. The object and its other languages stay. Needs `update` on the directory.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: key
          type: string
          required: true
          description: 'The object key.'
        - name: lang
          type: string
          required: true
          description: 'The language to remove, a code such as `fr`. It can be a language the site no longer supports. The source language answers `422`.'
    request_example: ''
    response_example: '{"data": {"translations": {"de": "complete"}}}'
    response_codes:
        - code: '200'
          description: 'The translation is removed, or the object had none. `translations` is the status of each other language, `complete`, `partial` or `missing`.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `update` permission, or the directory is `user-accounts` or `user-groups`.'
        - code: '404'
          description: 'Directory or object not found.'
        - code: '409'
          description: 'The `If-Match` ETag of that language is stale: the translation changed since you fetched it.'
        - code: '422'
          description: 'The directory has no translatable fields the caller may read, `lang` is the source language, or `lang` is not a language code.'
---

Flex Objects 2.1.0 and later. Removes every value stored for one language of an object in a [translatable](/2/advanced/flex/multilingual) directory. The object keeps its source values and its other translations, and the removed language reads as the fallback again, so the object shows the source text in that language until someone translates it again. It needs `api.access` and `update` on the directory, the same as editing.

It is a route of its own, so a request that loses its query string can never delete the object itself. To delete the object in every language, use [Delete Object](#delete-object).

```
DELETE /flex-objects/books/the-hobbit/translations/fr
```

```json
{"data": {"translations": {"de": "complete"}}}
```

- **`If-Match`** is optional. Send the ETag that [Get Object](#get-object) gave you for that language, and the delete is refused with `409` if the translation changed in the meantime. The ETag of a language only changes when that language changes.
- **Fields the caller can't change stay.** A translated value of a field the caller may not read or may not write is kept, and only the rest of the language goes. When nothing is left that the caller may remove, the object isn't saved.
- **A language the site no longer supports** can be removed too. This is how stale languages are cleaned up one object at a time, and [`translations prune`](/2/advanced/flex/multilingual#from-the-command-line) does it for a whole directory.
- **The source language** answers `422`: its values are the object itself, not a translation.

The response carries `X-Invalidates` tags (`flex-objects:books:list` and `flex-objects:books:update:<key>`) that Admin2 uses to refresh open lists. In the MCP server the tool is `flex_remove_translation`.
