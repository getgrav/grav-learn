---
title: List Objects
api:
    method: GET
    path: '/flex-objects/{type}'
    description: 'List the objects in a Flex directory with search, typed filters, sorting, column selection and pagination. Each item is reduced to the directory''s configured list fields (or the ones requested with `fields`), plus `key`, `__label` and, for relation columns, `__related`.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: page
          type: integer
          required: false
          description: 'Page number for pagination (default 1).'
        - name: per_page
          type: integer
          required: false
          description: 'Number of results per page. Defaults to the directory''s `admin.list.options.per_page`, else the API default (20); capped at 1000.'
        - name: search
          type: string
          required: false
          description: 'Search term applied across the directory''s searchable fields the caller may read.'
        - name: filters
          type: object
          required: false
          description: 'Field filters: `filters[field]=value` (exact), `filters[field][]=a&filters[field][]=b` or `filters[field][in]=a,b` (any of), `filters[field][from]` and `[to]` (inclusive range of numbers or dates), `filters[field][contains]=text` (substring). A JSON object string works too. Fields that are unknown or not allowed for the caller are ignored.'
        - name: sort
          type: string
          required: false
          description: 'Field to sort by. Defaults to the directory''s `admin.list.options.order.by`, else unsorted. An unknown or disallowed field, or a multiple relation, falls back to the default order.'
        - name: order
          type: string
          required: false
          description: 'Sort direction: `asc` or `desc`. Defaults to the directory''s configured order direction, else `asc`.'
        - name: fields
          type: string
          required: false
          description: 'Comma-separated columns to return instead of the configured list columns, for example `fields=title,year` (Flex Objects 2.0.0 and later).'
        - name: keys
          type: string
          required: false
          description: 'Comma-separated object keys to limit the list to (Flex Objects 2.0.0 and later).'
        - name: include
          type: string
          required: false
          description: 'Comma-separated relation fields whose related objects are added to each row''s `__related` stubs (Flex Objects 2.0.0 and later).'
        - name: lang
          type: string
          required: false
          description: 'A language code such as `fr` (Flex Objects 2.1.0 and later). Rows show the values in that language, with the fallback for fields without one, and search, filters and sort use them. Ignored when the directory has no translatable fields. An unsupported code answers `422`.'
        - name: untranslated
          type: string
          required: false
          description: 'A language code such as `fr`: only the objects whose translation into it is missing or partial (Flex Objects 2.1.0 and later). Ignored for the source language.'
    request_example: ''
    response_example: '{"data": [{"key": "parable", "published": null, "title": "Parable of the Sower", "author": "butler", "genres": ["scifi"], "year": 1993, "__label": "Parable of the Sower", "__related": {"author": {"key": "butler", "label": "Octavia E. Butler"}, "genres": [{"key": "scifi", "label": "Science Fiction"}]}}, {"key": "dispossessed", "published": true, "title": "The Dispossessed", "author": "le-guin", "genres": ["scifi"], "year": 1974, "__label": "The Dispossessed", "__related": {"author": {"key": "le-guin", "label": "Ursula K. Le Guin"}, "genres": [{"key": "scifi", "label": "Science Fiction"}]}}], "meta": {"pagination": {"page": 1, "per_page": 2, "total": 10, "total_pages": 5}}, "links": {"self": "/api/v1/flex-objects/books?page=1&per_page=2", "next": "/api/v1/flex-objects/books?page=2&per_page=2", "last": "/api/v1/flex-objects/books?page=5&per_page=2"}}'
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

The `key` on each item is the object identifier you pass as `{key}` to the single-object endpoints. Each row carries the directory's list columns, or the columns you pick with `fields`. A directory with no configured list columns returns each object's full data to callers with `read`, and only the key to callers who have `list` alone. When the directory configures a related detail list (`admin.list.detail`) that the user can see, each row also carries a `__detail` object describing the related directory, the filter that selects its records, and whether the user can edit or delete them. List columns that point at an image or file field add a `__media` preview.

Flex Objects 2.0.0 and later add `__label` to every row, and `__related` for each relation column. `__label` is the object's label (the blueprint's top-level `label`), `__related` holds one entry per relation field, `{"key": "tolkien", "label": "J. R. R. Tolkien"}` for a single relation and a list of those for a multiple one. The label is only added when the caller may list the related directory; otherwise the entry is `{"key": "tolkien"}`. A key whose object is gone gets `"missing": true`. At most the first 100 keys of a multiple field get a label.

## Filters

Send filters as `filters[field]=value` query parameters, or as one JSON object string (`filters={"year":{"from":"1960"}}`). Empty values are dropped, so a cleared filter input filters nothing.

- `filters[genre]=crime`: exact match.
- `filters[genre][]=crime&filters[genre][]=fantasy`: matches any of the values.
- `filters[genre][in]=crime,fantasy`: the same, in one value.
- `filters[year][from]=1960&filters[year][to]=1970`: an inclusive range. Numbers compare as numbers, anything else as a point in time (ISO dates, unix seconds, or any date format PHP understands). A date-only `to` includes the whole day.
- `filters[title][contains]=dune`: case-insensitive substring, for text fields.

Several operators on one field must all match, and so must several fields. Toggle and checkbox fields take `1`, `0`, `true`, `false`, `yes`, `no`, `on` or `off`, and an unset toggle counts as false. A field that holds a list of plain values (tags, a multiple select) matches when any of its values does. A relation field filters by the key of the related object, so `filters[author][in]=tolkien,herbert` finds the books of either author and `filters[genres]=fantasy` finds the books whose genre list holds it. The object key itself can be filtered as `key` or `id`.

Filters on fields that don't exist, or that the caller may not use, are ignored. They never raise an error and never empty the list.

## Sorting

`sort` takes a field the caller may use, or one of `key`, `storage_key`, `storage_timestamp`, `created_timestamp` and `updated_timestamp`. Text sorts naturally and ignores letter case, empty values come first (last with `order=desc`), and equal values keep the order of their keys, so pages never overlap. A single relation sorts by the related key, not by its label.

A `sort` value that is unknown, not allowed for the caller, or a multiple relation (a list of keys has no order) is ignored, and the directory's default order is used.

## Picking columns, keys and related objects

- `fields=title,year`: the columns each row returns, with dotted names for nested data. A name has to be a configured list column or a field the same rules as filters allow. Names that fail are dropped, and when none are left the configured columns come back. Accounts and groups always use their configured columns.
- `keys=hobbit,dune` (or `keys[]=hobbit`): only those objects. Search, filters and sort still apply, and keys that don't exist are skipped.
- `include=author,genres`: adds the related object to each stub of those relation fields, as `object`, built the way [Get Object](#get-object) returns it for this caller. At most 10 names are used, unknown names are ignored, and a multiple field includes its first 25 objects per row. Included objects carry no includes of their own. The field has to be among the columns the row returns.

## Which fields a caller may use

Filters, `sort` and `fields` only take fields the blueprint declares that hold a single value. They never take password and 2FA fields, account credentials and tokens, or fields a `security@` rule hides from the caller, and they never reach into lists, `array` or `key-value` fields. A field with `filter: false` in the blueprint can't be filtered. A caller who may `list` but not `read` the directory is held to its list columns: filtering, sorting or picking any other field needs `read`. `search` likewise only reads the search fields the caller may see.

## Filters and sort on relation and indexed fields

Relation fields, and fields marked `index: true` in the blueprint, are kept in the directory index. Filtering and sorting on them reads the index, so only the page of objects that is returned gets loaded, whatever the size of the directory. The result is the same as when the objects are read.

```
GET /flex-objects/books?filters[author][in]=tolkien,herbert&filters[year][from]=1930&sort=year&order=desc&fields=title,author,year
```

## Translations

Flex Objects 2.1.0 and later. In a directory with [translatable fields](/2/advanced/flex/multilingual), `lang=fr` returns each row as it reads in French: translatable fields show their French value, or the fallback (the languages named in `system.languages.content_fallback`, then the source language) where there is none. Search, filters and sorting work on those values. Without `lang` the rows are in the source language, as before.

```
GET /flex-objects/books?lang=fr&sort=title&filters[genre]=fantasy
GET /flex-objects/books?untranslated=fr
```

`untranslated=fr` keeps the objects that don't have a complete French translation yet. It works with every other parameter, and `untranslated` in the source language is ignored.

Each row of a translatable directory carries a `__meta` object: `language` (the language of the row's values), `source_language`, `translatable` (the translatable fields the caller may read) and `translations` (the status of each other language: `complete`, `partial` or `missing`). Rows of a directory that isn't translatable have no `__meta`.

```json
{"key": "the-hobbit", "title": "Le Hobbit", "__meta": {"language": "fr", "source_language": "en", "translatable": ["title", "summary"], "translations": {"fr": "partial", "de": "missing"}}}
```

A `lang` that isn't one of the site's languages answers `422`, and `errors[].supported` lists the languages that are. A caller who may read none of the translatable fields has nothing to translate, so `lang` is ignored for them.
