---
title: Update Object
api:
    method: PATCH
    path: '/flex-objects/{type}/{key}'
    description: 'Update an existing object. The request body contains only the fields to change (a partial merge). Optionally send an `If-Match` header with the ETag from a prior fetch to guard against concurrent edits.'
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
          required: false
          description: 'A language code such as `fr` (Flex Objects 2.1.0 and later). The update is written into that translation. See below.'
    request_example: '{"genres": ["scifi", "classic"], "year": 1980}'
    response_example: '{"data": {"key": "f6e9c48241b58f103778e9ae2bf3452e", "__meta": {"type": "books", "key": "f6e9c48241b58f103778e9ae2bf3452e", "storageKey": "f6e9c48241b58f103778e9ae2bf3452e", "storagePath": "user/data/flex-objects/books/f6e9c48241b58f103778e9ae2bf3452e"}, "title": "Kindred", "author": "butler", "genres": ["scifi", "classic"], "genre": "scifi", "year": 1980, "released": "1979-06-01", "tags": ["time travel"], "__label": "Kindred", "__related": {"author": {"key": "butler", "label": "Octavia E. Butler"}, "genres": [{"key": "scifi", "label": "Science Fiction"}, {"key": "classic", "label": "Classic"}]}}}'
    response_codes:
        - code: '200'
          description: 'Object updated. The response carries the new `ETag`.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `update` permission, missing `list` permission on the directory a changed relation field points at, or the directory is `user-accounts` or `user-groups`, which must be changed through the Users and Groups endpoints.'
        - code: '404'
          description: 'Directory or object not found.'
        - code: '409'
          description: 'The supplied `If-Match` ETag is stale; the object changed since you fetched it.'
        - code: '422'
          description: 'Validation error, including a relation key that does not exist. `detail` and `errors` are plain text: `errors` lists the failed fields as `field` and `message`.'
---

This is a partial update: fields you omit are left untouched. Use `PATCH`, not `POST` (posting to an object URL is not allowed). Send the `ETag` from [Get Object](#get-object) as `If-Match` to refuse the save when the object changed since you fetched it.

If the body sends a file field (`file`, `avatar`, `pagemedia`, or any field with a `destination`) without a file it previously held, that file is deleted from the object's own folder when the object saves. Files stored in a shared destination such as `media://` are only unlinked from the field and stay on disk.

## Relations

Relation fields follow the same rules as on [Create Object](#create-object): every key has to exist in the related directory (`422` otherwise, naming the field), and changing a relation needs `list` on the related directory. Sending the value the object already holds is not a change and always passes, as long as the caller may read the field. For a field the caller may not read, any value sent counts as a change, so an answer never tells whether a guess matched the stored value.

```json
{
  "status": 422,
  "title": "Unprocessable Entity",
  "detail": "Failed to update object: Validation failed: Invalid input in \"Author\"",
  "errors": [
    {
      "field": "author",
      "message": "Invalid input in \"Author\""
    }
  ]
}
```

```json
{
  "status": 403,
  "title": "Forbidden",
  "detail": "Changing 'author' needs permission to list 'authors'."
}
```

## Conflicts and what the caller sees

The `ETag` is a hash of the object as the caller may read it, so fields the caller can't read (see [Get Object](#fields-the-caller-may-not-read)) are left out of the answer and don't count for the ETag. If `If-Match` no longer matches, nothing is saved and the answer is `409`:

```json
{
  "status": 409,
  "title": "Conflict",
  "detail": "The resource has been modified since you last retrieved it. Please fetch the latest version and try again."
}
```

Only a change to a field the caller can read makes an ETag stale. The update writes only the fields it is sent, so saving what Get Object returned leaves a hidden field as it was, and a change someone else made to it is not a conflict.

## The key

A `key` in the body is handled as on [Create Object](#choosing-the-key): it is dropped, and not saved as a stray field, unless the directory's storage takes its keys from a field named `key` or its blueprint declares a `key` field.

Flex Objects 2.0.0 and later.

## Translations

Flex Objects 2.1.0 and later. With `?lang=fr` the body is written into the French translation of a [translatable](/2/advanced/flex/multilingual) directory:

```
PATCH /flex-objects/books/the-hobbit?lang=fr
{"title": "Le Hobbit", "year": 1938}
```

- Only translatable fields are written, field by field. Fields you leave out keep their French value, and an empty string (`""`) removes a field's own French value, so the field falls back to the source text again.
- Shared fields in the body are left alone, not refused. They are named in `ignored`: here `["year"]`. It is in `data.__meta.ignored` and in the envelope as `meta.ignored`, with `meta.language`.
- The answer is the object in that language, with a `Content-Language` header and the ETag of that language. Send that ETag as `If-Match`. Only an edit of the same language makes it stale.
- Without `lang`, or with the source language, the update works as before. It never changes the translations, and `_translations` in a body is dropped.
- An unsupported `lang` answers `422` with the supported languages in `errors[].supported`.
