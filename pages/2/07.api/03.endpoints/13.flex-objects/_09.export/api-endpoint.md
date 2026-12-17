---
title: Export Directory
api:
    method: GET
    path: '/flex-objects/{type}/export'
    description: 'Export the objects of a directory as a file download in CSV, JSON or YAML (keyed by object key). The same `search`, `filters`, `sort`, `order` and `keys` as the list narrow what is exported.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `books`).'
        - name: format
          type: string
          required: false
          description: '`csv`, `json` or `yaml` (default; `yml` also works).'
        - name: search
          type: string
          required: false
          description: 'Same as on List Objects.'
        - name: filters
          type: object
          required: false
          description: 'Same as on List Objects.'
        - name: sort
          type: string
          required: false
          description: 'Same as on List Objects.'
        - name: order
          type: string
          required: false
          description: '`asc` or `desc`.'
        - name: keys
          type: string
          required: false
          description: 'Comma-separated object keys to export.'
        - name: lang
          type: string
          required: false
          description: 'A language code such as `fr` (Flex Objects 2.1.0 and later). Exports the translatable fields in that language, with the fallback where there is none. The stored translations are never a column of their own.'
        - name: untranslated
          type: string
          required: false
          description: 'A language code such as `fr`: export only the objects whose translation into it is missing or partial (Flex Objects 2.1.0 and later).'
    request_example: ''
    response_example: ''
    response_codes:
        - code: '200'
          description: 'File download (`Content-Disposition: attachment`) as `text/csv`, `application/json` or `application/x-yaml`.'
        - code: '400'
          description: 'Unknown `format`.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing the directory''s `read` permission.'
        - code: '404'
          description: 'Directory type not found or not enabled, or export is not enabled for the directory.'
        - code: '500'
          description: 'The directory''s blueprint could not be initialised, so the export can''t tell which fields to leave out. Run `bin/plugin flex-objects doctor`.'
---

Export only works for directories whose blueprint turns export on (`export: true` in the short form, or `admin.export.enabled`); the built-in user accounts, groups and pages directories don't, and return `404`. Because it returns every field of every object, it needs the directory's `read` permission, not just `list`.

The response is a file download, not the standard JSON envelope, with a filename like `books-2026-12-10.csv` (the type, the date, and the format as extension). `format` is `yaml` by default; `yml` is accepted for `yaml`, and any other value is a `400`.

Flex Objects 2.0.0 and later export the same view the list shows. `search`, `filters`, `sort`, `order` and `keys` work as they do on [List Objects](#list-objects), without pagination, so Admin2's export button hands over exactly the rows on screen. Password and 2FA fields, account credentials and fields a `security@` rule hides from the caller are left out of every format.

```
GET /flex-objects/books/export?format=csv&filters[genre]=scifi&sort=year
```

- **CSV** (`text/csv`): UTF-8 with a byte order mark so spreadsheets read it as UTF-8. The header row is `key` followed by one column per data field in blueprint order (dotted names for nested fields). Lists of plain values are joined with `, `, other arrays and objects are written as JSON, and booleans as `1` and `0`. A cell that starts with `=`, `+`, `-` or `@` (also after spaces or control characters) gets a leading apostrophe so a spreadsheet won't run it as a formula.
- **JSON** (`application/json`): one object keyed by object key, each value holding that object's fields.
- **YAML** (`application/x-yaml`): the same, as YAML.

```
key,published,title,author,genres,genre,year,released,tags,notes
dune,1,Dune,herbert,"scifi, classic",scifi,1965,1965-08-01,"desert, hugo",
dune-messiah,1,"Dune Messiah",herbert,scifi,scifi,1969,1969-10-01,desert,
```

```
hobbit:
  title: 'The Hobbit'
  author: tolkien
  genres:
    - fantasy
    - classic
  genre: fantasy
  year: 1937
  released: '1937-09-21'
  tags:
    - tolkien
    - adventure
  published: true
```

## Translations

Flex Objects 2.1.0 and later. `lang` and `untranslated` work as they do on [List Objects](#list-objects), so an export of `?lang=fr&untranslated=fr` is the list of items a translator still has to do, with the French values and the source text as the fallback. In a directory that isn't translatable they are ignored.
