---
title: Get Object
api:
    method: GET
    path: '/flex-objects/{type}/{key}'
    description: 'Fetch a single object by key, returning its full serialized data, its label and the stubs of the objects it points at. The response carries an `ETag` you can use for optimistic concurrency on update.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: key
          type: string
          required: true
          description: 'The object key.'
        - name: include
          type: string
          required: false
          description: 'Comma-separated relation fields whose related objects are added to the `__related` stubs as `object` (Flex Objects 2.0.0 and later).'
        - name: lang
          type: string
          required: false
          description: 'A language code such as `fr` (Flex Objects 2.1.0 and later). The object's translatable fields show their value in that language, with the fallback where there is none. The answer has a `Content-Language` header. Ignored when the directory has no translatable fields. An unsupported code answers `422`.'
    request_example: ''
    response_example: '{"data": {"key": "hobbit", "__meta": {"type": "books", "key": "hobbit", "storageKey": "hobbit", "storagePath": "user/data/flex-objects/books/hobbit"}, "title": "The Hobbit", "author": "tolkien", "genres": ["fantasy", "classic"], "genre": "fantasy", "year": 1937, "released": "1937-09-21", "tags": ["tolkien", "adventure"], "published": true, "__label": "The Hobbit", "__related": {"author": {"key": "tolkien", "label": "J. R. R. Tolkien"}, "genres": [{"key": "fantasy", "label": "Fantasy"}, {"key": "classic", "label": "Classic"}]}}}'
    response_codes:
        - code: '200'
          description: 'Success.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `read` permission.'
        - code: '404'
          description: 'Directory or object not found.'
---

Keep the returned `ETag` and send it back as an `If-Match` header when updating, so a concurrent change is detected instead of silently overwritten. The ETag is worked out from the data the caller gets back, without `__label` and `__related`, so a related object being renamed never makes a save fail its `If-Match` check. A stale `If-Match` answers `409`: see [Update Object](#update-object).

The reserved `__meta` object is read-only information for Admin2 (the object's type, key, storage key and, when known, its storage folder). It is never saved: create and update strip it from the request body.

## Fields the caller may not read

The object comes back without the fields the caller may not read: password fields, account credentials (`password`, `hashed_password`, `twofa_secret`, `reset` and `activation_token`) and any field whose `security@` rule the caller fails, wherever it sits in a nested value. A super admin passes `security@: admin.super`, but a password field is never returned to anyone. When the directory's blueprint can't be checked, only its list columns come back.

The ETag follows what the caller sees. It is a hash of the data in the answer, so a field the caller can't read changes nothing about it, and it can't be used to guess such a field one try at a time. A change to a hidden field is no conflict either: [Update Object](#update-object) writes only the fields it is sent, so saving what this endpoint returned leaves the fields it left out as they are. Create and update answer with the same view, and the same applies to the entries of the [trash](#get-trash-entry).

Flex Objects 2.0.0 and later.

## Labels and related objects

Flex Objects 2.0.0 and later add two read-only fields to the object, and to what create and update return:

- `__label`: the object's label, built from the blueprint's top-level `label` template.
- `__related`: for each relation field the caller may see, the key and label of the object it points at (a list of them for a multiple relation). The label is only included when the caller may list the related directory, and a key whose object no longer exists gets `"missing": true`. Without list access the entry is `{"key": "tolkien"}`, which the object's own data already tells. A multiple field labels its first 100 keys.

Labels are built only from fields the caller may see, so a label never gives away a field that is hidden from them.

Add `include=author,genres` to bring the related objects along. Each stub of those fields gets an `object`, the related object as the caller would get it from this endpoint (with `read` on its directory), or as a list row with `list` alone. Without `list` on the related directory there is no `object`. Included objects carry no includes of their own, at most 10 field names are used, unknown names are ignored, and a multiple field includes its first 25 objects. The `__related` part of `GET /flex-objects/books/hobbit?include=author` looks like this:

```json
{
  "author": {
    "key": "tolkien",
    "label": "J. R. R. Tolkien",
    "object": {
      "key": "tolkien",
      "__meta": {
        "type": "authors",
        "key": "tolkien",
        "storageKey": "tolkien",
        "storagePath": "user/data/flex-objects/authors/tolkien"
      },
      "name": "J. R. R. Tolkien",
      "description": "English writer and philologist, author of The Hobbit",
      "published": true,
      "__label": "J. R. R. Tolkien"
    }
  },
  "genres": [
    {
      "key": "fantasy",
      "label": "Fantasy"
    },
    {
      "key": "classic",
      "label": "Classic"
    }
  ]
}
```

## Translations

Flex Objects 2.1.0 and later. In a directory with [translatable fields](/2/advanced/flex/multilingual), the object comes back in its source language, or in the language you ask for with `lang=fr`, and the response says which one in a `Content-Language` header. The same header comes with the answer to an update.

`__meta` gains four values, for the fields the caller may read:

- `language`: the language the values are in.
- `source_language`: the language the object is written in.
- `translatable`: the names of the translatable fields. A directory that has none, and a caller who may read none of them, get `[]`, and no other translation values.
- `translations`: the status of every other language, `complete`, `partial` or `missing`. It is `{}` when there is no other language to report.

```json
{"data": {"key": "the-hobbit", "title": "Le Hobbit", "year": 1937, "__meta": {"type": "books", "key": "the-hobbit", "language": "fr", "source_language": "en", "translatable": ["title", "summary"], "translations": {"fr": "partial", "de": "missing"}}}}
```

The ETag of a view in a language is a hash of that language's own stored values, so it changes only when someone edits that translation. The source view has its own ETag, which ignores the translations. Two people translating different languages, or one editing a shared field while another translates, never conflict. Only two edits of the same language answer `409`.

The stored `_translations` is never returned, and fields with a `security@` rule are blocked in every language.
