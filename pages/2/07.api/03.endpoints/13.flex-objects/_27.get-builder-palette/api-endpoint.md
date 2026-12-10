---
title: Get Builder Palette
api:
    method: GET
    path: '/flex-objects/builder/palette'
    description: 'Return what the collection builder offers: the field kinds with the settings each one edits, the collections a relation may point at, the storages, the naming rules and the model a new collection starts from. Super admins only.'
    parameters: []
    request_example: ''
    response_example: '{"data": {"types": [{"type": "text", "props": ["label", "required", "default", "placeholder", "help", "list", "search", "filter", "index"], "media": false}, {"type": "textarea", "props": ["label", "required", "default", "placeholder", "help", "list", "search"], "media": false}, {"type": "markdown", "props": ["label", "required", "default", "placeholder", "help", "list", "search"], "media": false}, {"type": "email", "props": ["label", "required", "default", "placeholder", "help", "list", "search", "filter", "index"], "media": false}, {"type": "url", "props": ["label", "required", "default", "placeholder", "help", "list", "search", "filter", "index"], "media": false}, {"type": "tel", "props": ["label", "required", "default", "placeholder", "help", "list", "search", "filter", "index"], "media": false}, {"type": "number", "props": ["label", "required", "default", "placeholder", "help", "list", "filter", "index"], "media": false}, {"type": "toggle", "props": ["label", "required", "default", "help", "list", "filter", "index"], "media": false}, {"type": "select", "props": ["label", "required", "default", "help", "options", "list", "search", "filter", "index"], "media": false}, {"type": "radio", "props": ["label", "required", "default", "help", "options", "list", "search", "filter", "index"], "media": false}, {"type": "date", "props": ["label", "required", "default", "help", "list", "filter", "index"], "media": false}, {"type": "datetime", "props": ["label", "required", "default", "help", "list", "filter", "index"], "media": false}, {"type": "color", "props": ["label", "required", "default", "help", "list", "filter", "index"], "media": false}, {"type": "selectize", "props": ["label", "required", "default", "placeholder", "help", "list", "search", "filter", "index"], "media": false}, {"type": "relation", "props": ["label", "required", "help", "relation", "list", "search", "filter"], "media": false}, {"type": "file", "props": ["label", "required", "help", "list"], "media": true}], "directories": [{"type": "authors", "title": "Authors"}, {"type": "books", "title": "Books"}, {"type": "contacts", "title": "Contacts"}, {"type": "genres", "title": "Genres"}, {"type": "reviews", "title": "Reviews"}, {"type": "user-accounts", "title": "User Accounts (Admin)"}, {"type": "user-groups", "title": "User Groups (Admin)"}], "storages": ["files", "database"], "on_delete": ["restrict", "nullify", "cascade"], "type_pattern": "^[a-z][a-z0-9-]{1,47}$", "name_pattern": "^[a-z_][a-z0-9_]{0,63}$", "reserved_names": ["key", "storage_key", "storage_timestamp", "flex_key", "created_timestamp", "updated_timestamp", "__meta"], "reserved_types": ["blueprints", "builder", "config", "drafts", "new", "trash"], "defaults": {"type": "", "title": "", "description": "", "icon": "", "label": "", "export": false, "trash": {"enabled": true, "days": 30}, "storage": "files", "fields": [], "extra": {}}}}'
    response_codes:
        - code: '200'
          description: 'Success.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Not a super admin, or missing the `api.config.write` permission.'
---
Only super admins who may also save the plugin configuration (`admin.super` and `api.config.write`) may use the builder routes: it writes files Grav loads as configuration and can enable collections. An API key limited to some scopes needs `admin.super` among them. Everyone else gets `403`. `GET /flex-objects` lists `builder` in `meta.features` for callers who may. Flex Objects 2.0.0 and later.

| Field | Meaning |
|-------|---------|
| `types` | The field kinds the builder edits. Each has the `type` (`text`, `textarea`, `markdown`, `email`, `url`, `tel`, `number`, `toggle`, `select`, `radio`, `date`, `datetime`, `color`, `selectize`, `relation` or `file`), the `props` it edits, and `media`, which is true for a kind that needs every object to keep its own media folder (`file`). |
| `directories` | The collections a relation may point at, as `type` and `title`: every enabled directory except `pages`, sorted by title. |
| `storages` | The storages a new collection may use: `files`, and `database` when the site can use it. |
| `on_delete` | What a relation's delete may do: `restrict`, `nullify` or `cascade`. |
| `type_pattern` | The rule for the type of a new collection, as a regular expression without delimiters, ready for a client to build its own. |
| `name_pattern` | The same for the name of a field. |
| `reserved_names` | Field names every object already uses, which a field may not take: `key`, `storage_key`, `storage_timestamp`, `flex_key`, `created_timestamp`, `updated_timestamp` and `__meta`. |
| `reserved_types` | Type names a new collection can't take, because the API and Admin2 use them as fixed address segments: `blueprints`, `builder`, `config`, `drafts`, `new` and `trash`. |
| `defaults` | The model a new collection starts from: the trash on for 30 days, file storage and no fields. See [Load Collection](#load-collection) for the model. |
