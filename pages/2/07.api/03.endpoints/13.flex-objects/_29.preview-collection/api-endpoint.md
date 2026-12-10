---
title: Preview Collection
api:
    method: POST
    path: '/flex-objects/builder/preview'
    description: 'Work out what saving or creating a collection would write, without writing anything: the old and new YAML, the doctor''s findings and the warnings. Super admins only.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The collection''s type.'
        - name: model
          type: object
          required: true
          description: 'The model, as [Load Collection](#load-collection) describes it.'
        - name: new
          type: boolean
          required: false
          description: 'Send `true` to preview a collection that does not exist yet. The old YAML is then empty and there is no `hash`.'
    request_example: '{"type": "podcasts", "new": true, "model": {"title": "Podcasts", "description": "Shows we follow", "icon": "microphone", "label": "{{ object.title }}", "fields": [{"name": "title", "type": "text", "label": "Title", "required": true, "list": "link", "search": true}, {"name": "host", "type": "text", "label": "Host", "search": true}, {"name": "episodes", "type": "number", "label": "Episodes", "list": "column", "index": true}]}}'
    response_example: '{"data": {"yaml_old": "", "yaml_new": "title: Podcasts\ndescription: ''Shows we follow''\nicon: microphone\nlabel: ''{{ object.title }}''\ntrash: true\ntype: flex-objects\nform:\n  fields:\n    title:\n      type: text\n      label: Title\n      validate:\n        required: true\n      list: link\n      search: true\n    host:\n      type: text\n      label: Host\n      search: true\n    episodes:\n      type: number\n      label: Episodes\n      list: true\n      index: true\n", "doctor": [{"level": "info", "message": "No user group is granted `flex.podcasts`, so only super admins can use this directory.", "hint": "Grant `flex.podcasts.list` (and the other actions you need) to a group in Admin2."}], "warnings": [], "model": {"type": "podcasts", "title": "Podcasts", "description": "Shows we follow", "icon": "microphone", "label": "{{ object.title }}", "export": false, "trash": {"enabled": true, "days": 30}, "storage": "files", "fields": [{"name": "title", "type": "text", "label": "Title", "required": true, "default": null, "help": "", "placeholder": "", "options": null, "list": "link", "search": true, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}, {"name": "host", "type": "text", "label": "Host", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": false, "search": true, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}, {"name": "episodes", "type": "number", "label": "Episodes", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": "column", "search": false, "filter": true, "index": true, "relation": null, "locked": false, "extra": {}}], "extra": {"type": "flex-objects"}}, "hash": null}}'
    response_codes:
        - code: '200'
          description: 'Success. Problems in the model are reported in `doctor`, not as an error status.'
        - code: '400'
          description: '`type` or `model` is missing (`flex_builder_invalid`).'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Not a super admin, or missing the `api.config.write` permission.'
        - code: '404'
          description: 'No collection of that type (`flex_builder_not_found`).'
        - code: '409'
          description: 'The collection can''t be edited by the builder (`flex_builder_locked`, with the `reason`).'
---
Only super admins who may also save the plugin configuration (`admin.super` and `api.config.write`) may use the builder routes: it writes files Grav loads as configuration and can enable collections. An API key limited to some scopes needs `admin.super` among them. Everyone else gets `403`. `GET /flex-objects` lists `builder` in `meta.features` for callers who may. Flex Objects 2.0.0 and later.

Preview and save run the same steps: the model is normalized and checked, the YAML is written as block-style text with a fixed key order and the default values left out, that text is read back, and Grav's blueprint normalizer and the plugin's doctor run on the result in memory. Nothing is written.

| Field | Meaning |
|-------|---------|
| `yaml_old` | The file as it is now, or an empty string for `new`. |
| `yaml_new` | The file a save would write. |
| `doctor` | The findings. Each has a `level` (`error`, `warning` or `info`), a `message` and a `hint`. A problem found in the model itself also has a `code` and, for a field, the `field`. Any `error` stops a save or a create. |
| `warnings` | Changes worth a second look that don't block anything. Each has a `code`, a `message` and, for a field, the `field`. |
| `model` | The model as the builder understood it, which is the one a save would write. |
| `hash` | The hash of the current file, which a save needs. `null` for `new`. |

The warning codes are `field_removed` (a field leaves the form, and values already stored in objects stay), `type_changed` (existing values aren't converted), `query_values` (changing which fields of a database collection are listed, searched, filtered or indexed rebuilds its query values), `comments` (the file has comments, which a rewrite drops, though the backup keeps them), `config_override` (a `user/config/flex/<type>.yaml` overrides settings) and `label_field` (the label names a field the collection doesn't have).

This is the answer for an existing collection after the `host` field is removed and an `explicit` toggle is added:

```json
{
  "data": {
    "yaml_old": "title: Podcasts\ndescription: 'Shows we follow'\nicon: microphone\nlabel: '{{ object.title }}'\ntrash: true\ntype: flex-objects\nform:\n  fields:\n    title:\n      type: text\n      label: Title\n      validate:\n        required: true\n      list: link\n      search: true\n    host:\n      type: text\n      label: Host\n      search: true\n    episodes:\n      type: number\n      label: Episodes\n      list: true\n      index: true\n",
    "yaml_new": "title: Podcasts\ndescription: 'Shows we follow'\nicon: microphone\nlabel: '{{ object.title }}'\ntrash: true\ntype: flex-objects\nform:\n  fields:\n    title:\n      type: text\n      label: Title\n      validate:\n        required: true\n      list: link\n      search: true\n    episodes:\n      type: number\n      label: Episodes\n      list: true\n      index: true\n    explicit:\n      type: toggle\n      label: Explicit\n      validate:\n        type: bool\n      list: true\n",
    "doctor": [
      {
        "level": "info",
        "message": "No user group is granted `flex.podcasts`, so only super admins can use this directory.",
        "hint": "Grant `flex.podcasts.list` (and the other actions you need) to a group in Admin2."
      }
    ],
    "warnings": [
      {
        "code": "field_removed",
        "field": "host",
        "message": "`host` is removed from the form. Values already stored in objects stay there."
      }
    ],
    "model": {
      "type": "podcasts",
      "title": "Podcasts",
      "description": "Shows we follow",
      "icon": "microphone",
      "label": "{{ object.title }}",
      "export": false,
      "trash": {
        "enabled": true,
        "days": 30
      },
      "storage": "files",
      "fields": [
        {
          "name": "title",
          "type": "text",
          "label": "Title",
          "required": true,
          "default": null,
          "help": "",
          "placeholder": "",
          "options": null,
          "list": "link",
          "search": true,
          "filter": true,
          "index": false,
          "relation": null,
          "locked": false,
          "extra": {}
        },
        {
          "name": "episodes",
          "type": "number",
          "label": "Episodes",
          "required": false,
          "default": null,
          "help": "",
          "placeholder": "",
          "options": null,
          "list": "column",
          "search": false,
          "filter": true,
          "index": true,
          "relation": null,
          "locked": false,
          "extra": {}
        },
        {
          "name": "explicit",
          "type": "toggle",
          "label": "Explicit",
          "required": false,
          "default": null,
          "help": "",
          "placeholder": "",
          "options": null,
          "list": "column",
          "search": false,
          "filter": true,
          "index": false,
          "relation": null,
          "locked": false,
          "extra": {}
        }
      ],
      "extra": {
        "type": "flex-objects"
      }
    },
    "hash": "81059320aab04b4288d646b9c64c44f71720cff903c8517ba4d6bc4c7a72042c"
  }
}
```

With `new` set, a type that is already taken adds an `exists` error to `doctor`, so a client can tell before it asks to create. A model with a problem is still answered with `200`, for example a field named `key`:

```json
{"level": "error", "message": "`key` is a name every object already uses; pick another.", "hint": "", "code": "name", "field": "key"}
```

Preview doesn't refuse a reserved type name. A type such as `trash` gets a `warning` from the doctor, and [Create Collection](#create-collection) refuses it.
