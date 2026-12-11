---
title: Create Collection
api:
    method: POST
    path: '/flex-objects/builder'
    description: 'Create a new collection: write its blueprint to `user/blueprints/flex-objects/<type>.yaml`, and enable it when asked. Super admins only.'
    parameters:
        - name: model
          type: object
          required: true
          description: 'The model, as [Load Collection](#load-collection) describes it. Its `type` names the new collection.'
        - name: enable
          type: boolean
          required: false
          description: 'Send `true` to enable the collection at once, the same as Enable does in Admin2.'
    request_example: '{"model": {"type": "podcasts", "title": "Podcasts", "description": "Shows we follow", "icon": "microphone", "label": "{{ object.title }}", "fields": [{"name": "title", "type": "text", "label": "Title", "required": true, "list": "link", "search": true}, {"name": "host", "type": "text", "label": "Host", "search": true}, {"name": "episodes", "type": "number", "label": "Episodes", "list": "column", "index": true}]}, "enable": true}'
    response_example: '{"data": {"type": "podcasts", "blueprint": "blueprints://flex-objects/podcasts.yaml", "enabled": true, "editable": true, "reason": null, "model": {"type": "podcasts", "title": "Podcasts", "description": "Shows we follow", "icon": "microphone", "label": "{{ object.title }}", "export": false, "trash": {"enabled": true, "days": 30}, "storage": "files", "fields": [{"name": "title", "type": "text", "label": "Title", "required": true, "default": null, "help": "", "placeholder": "", "options": null, "list": "link", "search": true, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}, {"name": "host", "type": "text", "label": "Host", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": false, "search": true, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}, {"name": "episodes", "type": "number", "label": "Episodes", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": "column", "search": false, "filter": true, "index": true, "relation": null, "locked": false, "extra": {}}], "extra": {"type": "flex-objects"}}, "yaml": "title: Podcasts\ndescription: ''Shows we follow''\nicon: microphone\nlabel: ''{{ object.title }}''\ntrash: true\ntype: flex-objects\nform:\n  fields:\n    title:\n      type: text\n      label: Title\n      validate:\n        required: true\n      list: link\n      search: true\n    host:\n      type: text\n      label: Host\n      search: true\n    episodes:\n      type: number\n      label: Episodes\n      list: true\n      index: true\n", "hash": "81059320aab04b4288d646b9c64c44f71720cff903c8517ba4d6bc4c7a72042c", "media": false, "notes": [{"code": "storage", "message": "Stored in files. Moving it to database is done from the command line.", "storage": "files", "command": "bin/plugin flex-objects migrate-storage podcasts --to=database --switch"}], "warnings": []}}'
    response_codes:
        - code: '201'
          description: 'Created. The body is what [Load Collection](#load-collection) answers for the new file, plus `warnings`, with `enabled` true when `enable` was sent.'
        - code: '400'
          description: '`model` is missing (`flex_builder_invalid`).'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Not a super admin, or missing the `api.config.write` permission.'
        - code: '409'
          description: 'A collection of that type exists already (`flex_builder_exists`).'
        - code: '422'
          description: 'The type is not allowed, or the blueprint has errors (`flex_builder_invalid`, with `doctor` and `warnings`). Nothing was written.'
        - code: '500'
          description: 'The folder or the file could not be written (`flex_builder_write`).'
---
Only super admins who may also save the plugin configuration (`admin.super` and `api.config.write`) may use the builder routes: it writes files Grav loads as configuration and can enable collections. An API key limited to some scopes needs `admin.super` among them. Everyone else gets `403`. `GET /flex-objects` lists `builder` in `meta.features` for callers who may. Flex Objects 2.0.0 and later.

The model's `type` has to start with a letter and use 2 to 48 lower case letters, numbers and dashes (`type_pattern` in [Get Builder Palette](#get-builder-palette)), and may not be one of the `reserved_types`. Either refusal is a `422` `flex_builder_invalid` whose `doctor` holds one `type` error:

```json
{
  "status": 422,
  "title": "Unprocessable Entity",
  "detail": "`trash` is a reserved name; choose another type.",
  "code": "flex_builder_invalid",
  "doctor": [{"level": "error", "message": "`trash` is a reserved name; choose another type.", "hint": "", "code": "type"}],
  "warnings": []
}
```

A type that any blueprint already uses, enabled or not, wherever the file lives, answers `409` `flex_builder_exists`. The new file gets `type: flex-objects` and, unless the model sets `trash` itself, `trash: true` for 30 days. The model goes through the same steps as [Preview Collection](#preview-collection), any `error` in `doctor` stops the create, and the file is written atomically. A new collection can use `files` storage, or `database` when `storages` of the palette lists it.

With `enable` the collection is added to the directories of the Flex Objects plugin, so it is live at once and shows up in [List Directories](#list-directories). Without it the collection exists but is not enabled, and `notes` says so. The response carries an `X-Invalidates` header with a `flex-objects:<type>:builder` tag, and with `enable` also `flex-objects:<type>:create`, `plugins:update:flex-objects` and `plugins:list`.
