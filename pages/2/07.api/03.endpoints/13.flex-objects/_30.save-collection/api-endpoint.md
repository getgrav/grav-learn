---
title: Save Collection
api:
    method: PUT
    path: '/flex-objects/{type}/builder'
    description: 'Write the changes to a collection the builder may edit, after checking the file did not change since it was read. Keeps a backup of the old file. Super admins only.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `podcasts`).'
        - name: model
          type: object
          required: true
          description: 'The model, as [Load Collection](#load-collection) describes it.'
        - name: hash
          type: string
          required: true
          description: 'The `hash` the builder returned with the file when it was read.'
    request_example: '{"model": {"type": "podcasts", "title": "Podcasts", "description": "Shows we follow", "icon": "microphone", "label": "{{ object.title }}", "export": false, "trash": {"enabled": true, "days": 30}, "storage": "files", "fields": [{"name": "title", "type": "text", "label": "Title", "required": true, "default": null, "help": "", "placeholder": "", "options": null, "list": "link", "search": true, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}, {"name": "episodes", "type": "number", "label": "Episodes", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": "column", "search": false, "filter": true, "index": true, "relation": null, "locked": false, "extra": {}}, {"name": "explicit", "type": "toggle", "label": "Explicit", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": "column", "search": false, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}], "extra": {"type": "flex-objects"}}, "hash": "81059320aab04b4288d646b9c64c44f71720cff903c8517ba4d6bc4c7a72042c"}'
    response_example: '{"data": {"type": "podcasts", "blueprint": "blueprints://flex-objects/podcasts.yaml", "enabled": true, "editable": true, "reason": null, "model": {"type": "podcasts", "title": "Podcasts", "description": "Shows we follow", "icon": "microphone", "label": "{{ object.title }}", "export": false, "trash": {"enabled": true, "days": 30}, "storage": "files", "fields": [{"name": "title", "type": "text", "label": "Title", "required": true, "default": null, "help": "", "placeholder": "", "options": null, "list": "link", "search": true, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}, {"name": "episodes", "type": "number", "label": "Episodes", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": "column", "search": false, "filter": true, "index": true, "relation": null, "locked": false, "extra": {}}, {"name": "explicit", "type": "toggle", "label": "Explicit", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": "column", "search": false, "filter": true, "index": false, "relation": null, "locked": false, "extra": {"validate": {"type": "bool"}}}], "extra": {"type": "flex-objects"}}, "yaml": "title: Podcasts\ndescription: ''Shows we follow''\nicon: microphone\nlabel: ''{{ object.title }}''\ntrash: true\ntype: flex-objects\nform:\n  fields:\n    title:\n      type: text\n      label: Title\n      validate:\n        required: true\n      list: link\n      search: true\n    episodes:\n      type: number\n      label: Episodes\n      list: true\n      index: true\n    explicit:\n      type: toggle\n      label: Explicit\n      validate:\n        type: bool\n      list: true\n", "hash": "367b3031785d94ace71a18fcf116ff1c3c1356c3cb7fd3b7d22b594ca2850f13", "media": false, "notes": [{"code": "storage", "message": "Stored in files. Moving it to database is done from the command line.", "storage": "files", "command": "bin/plugin flex-objects migrate-storage podcasts --to=database --switch"}], "warnings": [{"code": "field_removed", "field": "host", "message": "`host` is removed from the form. Values already stored in objects stay there."}]}}'
    response_codes:
        - code: '200'
          description: 'Saved. The body is what [Load Collection](#load-collection) answers for the new file, plus `warnings`.'
        - code: '400'
          description: '`model` is missing (`flex_builder_invalid`).'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Not a super admin, or missing the `api.config.write` permission.'
        - code: '404'
          description: 'No collection of that type (`flex_builder_not_found`).'
        - code: '409'
          description: 'The collection can''t be edited by the builder (`flex_builder_locked`, with the `reason`), or the file changed since it was read (`flex_builder_changed`, with the current `hash`).'
        - code: '422'
          description: 'No `hash` was sent, or the blueprint has errors (`flex_builder_invalid`, with `doctor` and `warnings`). Nothing was saved.'
        - code: '500'
          description: 'The backup or the file could not be written (`flex_builder_write`). The old file is left as it was.'
---
Only super admins who may also save the plugin configuration (`admin.super` and `api.config.write`) may use the builder routes: it writes files Grav loads as configuration and can enable collections. An API key limited to some scopes needs `admin.super` among them. Everyone else gets `403`. `GET /flex-objects` lists `builder` in `meta.features` for callers who may. Flex Objects 2.0.0 and later.

The change goes through the same steps as [Preview Collection](#preview-collection), and any `error` in `doctor` stops it. Before the file is written, the one on disk is copied to `user/data/flex-objects/.blueprint-backups/<type>/<YmdHis>.yaml`, and the newest 20 backups of each type are kept. The new file is written through a temporary file and a rename, so it is never half written, and the cache is cleared. Saves of one type run one at a time, and the hash is checked once the save holds the lock, so of two saves of the same file only one goes through.

Rows marked `locked` are written back exactly as the file has them, whatever the request sends. The type of an existing collection can't be changed, and neither can its storage: moving it is done with `bin/plugin flex-objects migrate-storage`, and the `storage` note of [Load Collection](#load-collection) names the command.

A file that changed since it was read answers `409`, and nothing is written:

```json
{
  "status": 409,
  "title": "Conflict",
  "detail": "The blueprint file changed since it was opened. Reload it, or copy your changes first.",
  "code": "flex_builder_changed",
  "hash": "93044ed79ef55c6ac40f792cf5cfcc74f150df5d484881c04588b972db6ceddd"
}
```

A model with errors answers `422` and lists them, in the same form as `doctor` of the preview:

```json
{
  "status": 422,
  "title": "Unprocessable Entity",
  "detail": "The blueprint has errors; nothing was saved.",
  "code": "flex_builder_invalid",
  "doctor": [{"level": "error", "message": "`storage_key` is a name every object already uses; pick another.", "hint": "", "code": "name", "field": "storage_key"}],
  "warnings": []
}
```

The response carries an `X-Invalidates` header with `flex-objects:<type>:builder` and `flex-objects:<type>:metadata` tags.
