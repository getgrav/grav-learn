---
title: List Directories
api:
    method: GET
    path: '/flex-objects'
    description: 'List the enabled custom Flex directories the current user is allowed to view, with their admin list/edit config, search settings, resolved list-column field types, object count, last change, the caller''s permissions and export formats. Built-in directories that already have dedicated admin UI (pages, user-accounts, user-groups) are excluded.'
    parameters:
        - name: include
          type: string
          required: false
          description: 'Set to `available` to also list blueprints that are not enabled yet. Only for callers who may save the plugin configuration (Flex Objects 2.0.0 and later).'
    request_example: ''
    response_example: '{"data": [{"type": "authors", "title": "Authors", "description": "Writers whose books are in the library", "icon": "fa-user", "list": {"fields": {"published": null, "name": {"link": "edit"}}, "title": "name"}, "edit": {"title": {"template": "{{ object.name }}"}}, "search": {"fields": ["name", "description"]}, "field_types": {"published": "toggle", "name": "text"}, "field_options": {"published": {"1": "Yes", "0": "No"}}, "export": {"enabled": false, "formats": []}, "count": 6, "updated": 1796892579, "storage": "files", "enabled": true, "blueprint": "blueprints://flex-objects/authors.yaml", "can": {"list": true, "read": true, "create": true, "update": true, "delete": true, "export": false}, "doctor": {"errors": 0, "warnings": 0}, "builder": {"editable": false, "reason": "full_form"}}, {"type": "books", "title": "Books", "description": "Books in the library", "icon": "fa-book", "list": {"fields": {"published": null, "title": {"link": "edit"}, "author": null, "genres": null, "year": null}, "title": "title"}, "edit": {"title": {"template": "{{ object.title }}"}}, "search": {"fields": ["title"]}, "field_types": {"published": "toggle", "title": "text", "author": "relation", "genres": "relation", "year": "number"}, "field_options": {"published": {"1": "Yes", "0": "No"}}, "export": {"enabled": true, "method": "jsonSerialize", "formatter": {"class": "Grav\\Framework\\File\\Formatter\\YamlFormatter"}, "filename": "books", "formats": ["csv", "json", "yaml"]}, "count": 10, "updated": 1796892554, "storage": "files", "enabled": true, "blueprint": "blueprints://flex-objects/books.yaml", "can": {"list": true, "read": true, "create": true, "update": true, "delete": true, "export": true}, "doctor": {"errors": 0, "warnings": 0}, "builder": {"editable": false, "reason": "full_form"}}], "meta": {"features": ["relations", "trash", "builder", "database"]}}'
    response_codes:
        - code: '200'
          description: 'Success.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Missing `api.access` permission.'
---

Each entry's `type` is the Flex directory key you pass as `{type}` to the object endpoints below. A directory is listed when it is enabled, its blueprint has an `admin` section that is not disabled, and the caller may `list` it. The built-in `pages`, `user-accounts` and `user-groups` directories have their own Admin2 screens and are never listed here. Blueprints written in the short form get an `admin` section automatically in Flex Objects 2.0.0.

Permissions come from the blueprint. A directory without permissions of its own uses `flex.<type>.<action>` (for example `flex.books.list`), and a blueprint that declares its own groups keeps them (for example `admin.contacts.list` or `api.contacts.list`). Either prefix is enough, super admins may do everything, and every caller also needs `api.access`.

Each entry carries the directory's list columns, search settings and field types, the same as [Get Directory Metadata](#get-directory-metadata) returns without `fields`, `media` and `relations`. Flex Objects 2.0.0 and later add:

- `count`: the number of objects, read from the directory index (no object is loaded). Search, filters and the site's publish filter do not apply.
- `updated`: unix time of the newest change in the directory, or `null` when it is empty.
- `enabled` and `blueprint`: always `true` for listed directories, and the blueprint URL.
- `can`: what the caller may do through the generic routes, as `list`, `read`, `create`, `update`, `delete` and `export` booleans. `export` is true only with `read` and when the blueprint turns export on.
- `export`: `enabled` and `formats` (`csv`, `json`, `yaml`), next to any export settings of the blueprint itself.
- `doctor`: super admins only, the number of `errors` and `warnings` the doctor found. Run `bin/plugin flex-objects doctor` for the details. A directory whose blueprint fails to load is still listed for super admins, with `count` and `updated` as `null`, every `can` value `false` and the findings in `doctor`.
- `storage`: `files`, or `database` when the directory keeps its objects in the Flex Objects database. It is read from the directory's configuration, so no storage is opened. The stand-in for a blueprint that fails to load has none.
- `builder`: super admins who may also save the plugin configuration only. `editable` says whether the [collection builder](#load-collection) may edit the directory, and `reason` why not (`builtin`, `not_user_blueprint`, `full_form`, `layout` or `unreadable`), or `null`. Every entry carries it, including the stand-ins and the entries that are not enabled yet.

## Directories that are not enabled yet

Add `include=available` to also list the blueprints in `blueprints://flex-objects` that are not enabled. Only callers who may save the plugin configuration (`api.config.write`) get them; for anyone else the parameter is ignored. These entries are short, with `enabled` set to `false`:

```json
{"type": "contacts", "title": "Contacts", "description": "Simple contact directory with tags.", "icon": "fa-address-card", "blueprint": "blueprints://flex-objects/contacts.yaml", "enabled": false}
```

Enabling a directory is done by saving the plugin configuration (`directories` in `plugins.flex-objects`) through the configuration endpoints. There is no separate enable endpoint.

## What the server supports

`meta.features` lists what this Flex Objects version can do, so a client shows only the screens that have a server behind them (Admin2 shows the trash, builder and storage parts only when the matching feature is listed):

```json
{"data": ["..."], "meta": {"features": ["relations", "trash", "builder", "database"]}}
```

- `relations`, `trash` and `database` are always listed. They are the [relations](#get-references) between directories, the [trash](#list-trash) and the Flex Objects database for `storage: database`.
- `builder` is listed only for a caller who may use the [collection builder](#get-builder-palette): a super admin who may also save the plugin configuration.
