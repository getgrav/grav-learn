---
title: Create Object
api:
    method: POST
    path: '/flex-objects/{type}'
    description: 'Create a new object in a Flex directory. The request body holds the object''s field values. The new key is assigned by the directory''s storage and returned in the response and the `Location` header.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: _draft
          type: string
          required: false
          description: 'A draft id (UUID v4) whose uploaded files are moved into the new object''s media folder (Flex Objects 2.0.0 and later).'
    request_example: '{"title": "Kindred", "author": "butler", "genres": ["scifi"], "genre": "scifi", "year": 1979, "released": "1979-06-01", "tags": "time travel"}'
    response_example: '{"data": {"key": "f6e9c48241b58f103778e9ae2bf3452e", "__meta": {"type": "books", "key": "f6e9c48241b58f103778e9ae2bf3452e", "storageKey": "f6e9c48241b58f103778e9ae2bf3452e", "storagePath": "user/data/flex-objects/books/f6e9c48241b58f103778e9ae2bf3452e"}, "title": "Kindred", "author": "butler", "genres": ["scifi"], "genre": "scifi", "year": 1979, "released": "1979-06-01", "tags": ["time travel"], "__label": "Kindred", "__related": {"author": {"key": "butler", "label": "Octavia E. Butler"}, "genres": [{"key": "scifi", "label": "Science Fiction"}]}}}'
    response_codes:
        - code: '201'
          description: 'Object created. The `Location` header points to the new object.'
        - code: '400'
          description: '`_draft` is not a UUID v4.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `create` permission, missing `list` permission on the directory a relation field points at, a `_draft` that belongs to another user, or the directory is `user-accounts` or `user-groups`, which must be changed through the Users and Groups endpoints.'
        - code: '404'
          description: 'Directory type not found or not enabled.'
        - code: '422'
          description: 'Validation error (the object could not be created from the supplied data), including a relation key that does not exist and a key that is already in use. `errors` lists the failed fields as `field` and `message`.'
---

Post to the collection address (no key segment). To attach files to the object afterwards, use the **Upload Object Media** endpoint below with the key returned here. To add files while the object is still being created, see [Create from a draft](#create-from-a-draft).

The body is validated against the directory's blueprint. A failed validation answers `422`. The `detail` is plain text that names each field by its label, and `errors` lists one entry per failed field with the field's key in `field` and a plain-text `message`, so a client can mark the field. There is no HTML markup in either.

```json
{
  "status": 422,
  "title": "Unprocessable Entity",
  "detail": "Failed to create object: Validation failed: Invalid input in \"Author\"",
  "errors": [
    {
      "field": "author",
      "message": "Invalid input in \"Author\""
    }
  ]
}
```

The answer carries the object as the caller may read it: fields the caller may not read are left out, as [Get Object](#fields-the-caller-may-not-read) describes.

## Choosing the key

The storage gives the object its key: a generated id, or the value of the field the directory's storage takes its keys from (the `slug` of a directory whose storage option `key` is `slug`). A `key` in the body is honoured only when the directory's storage takes its keys from a field named `key` (`data.storage.options.key: key`) or its blueprint declares a field named `key`. Anywhere else it is dropped, never saved as a stray field, and the response and the `Location` header carry the key the storage chose. In a directory that takes its key from a field, a create whose key is already in use is refused with `422` instead of replacing the first object.

## Relations

A `relation` field takes the key of an object in the directory it points at (`"author": "butler"`), or a list of keys for a multiple relation (`"genres": ["scifi", "classic"]`). A comma-separated string is also accepted for a multiple relation. Every key has to exist in the related directory, and an unknown key is a `422` naming the field. The message never says which keys do exist, so a writer can't use it to explore a directory they can't see.

Setting a relation field also needs `list` on the related directory. Without it the request is refused with `403` and a message like `Changing 'author' needs permission to list 'authors'.` Flex Objects 2.0.0 and later check both rules.

## Create from a draft

Add `"_draft": "<uuid>"` to the body to move the files uploaded to that [draft](#list-draft-media) into the object's own media folder once it is saved, and drop the draft. The id has to be a UUID v4 and the draft has to be new or your own: anything else is refused (`400` or `403`) before the object is created. It is ignored for a directory whose storage has no per-object media folders.

The object is saved even when some draft files could not be moved. The response then lists them in `meta.media_failed`, and they stay in the draft.

```json
{"data": {"key": "34728625ea5caf9d145a506a90f9d40f", "title": "Parable of the Sower", "...": "..."}, "meta": {"media_failed": ["cover.png"]}}
```

The response also carries `X-Invalidates` tags (`flex-objects:books:list` and `flex-objects:books:create:<key>`) that Admin2 uses to refresh open lists.

## Translations

Flex Objects 2.1.0 and later. A new object is written in the directory's source language. A `lang` for another language answers `422`: create the object without `lang`, then translate it with [Update Object](#update-object).
