---
title: Load Collection
api:
    method: GET
    path: '/flex-objects/{type}/builder'
    description: 'Read a collection for the builder: its blueprint as an editable model, the YAML of the file, the hash of that file and whether the builder may edit it. Works for collections that are not enabled yet. Super admins only.'
    parameters:
        - name: type
          type: string
          required: true
          description: 'The Flex directory type (e.g. `podcasts`).'
    request_example: ''
    response_example: '{"data": {"type": "podcasts", "blueprint": "blueprints://flex-objects/podcasts.yaml", "enabled": true, "editable": true, "reason": null, "model": {"type": "podcasts", "title": "Podcasts", "description": "Shows we follow", "icon": "microphone", "label": "{{ object.title }}", "export": false, "trash": {"enabled": true, "days": 30}, "storage": "files", "fields": [{"name": "title", "type": "text", "label": "Title", "required": true, "default": null, "help": "", "placeholder": "", "options": null, "list": "link", "search": true, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}, {"name": "host", "type": "text", "label": "Host", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": false, "search": true, "filter": true, "index": false, "relation": null, "locked": false, "extra": {}}, {"name": "episodes", "type": "number", "label": "Episodes", "required": false, "default": null, "help": "", "placeholder": "", "options": null, "list": "column", "search": false, "filter": true, "index": true, "relation": null, "locked": false, "extra": {}}], "extra": {"type": "flex-objects"}}, "yaml": "title: Podcasts\ndescription: ''Shows we follow''\nicon: microphone\nlabel: ''{{ object.title }}''\ntrash: true\ntype: flex-objects\nform:\n  fields:\n    title:\n      type: text\n      label: Title\n      validate:\n        required: true\n      list: link\n      search: true\n    host:\n      type: text\n      label: Host\n      search: true\n    episodes:\n      type: number\n      label: Episodes\n      list: true\n      index: true\n", "hash": "81059320aab04b4288d646b9c64c44f71720cff903c8517ba4d6bc4c7a72042c", "media": false, "notes": [{"code": "storage", "message": "Stored in files. Moving it to database is done from the command line.", "storage": "files", "command": "bin/plugin flex-objects migrate-storage podcasts --to=database --switch"}]}}'
    response_codes:
        - code: '200'
          description: 'Success. A collection the builder may not edit still answers, with `editable` false, the `reason` and no `model`.'
        - code: '401'
          description: 'Unauthorized.'
        - code: '403'
          description: 'Not a super admin, or missing the `api.config.write` permission.'
        - code: '404'
          description: 'No collection of that type (`flex_builder_not_found`), or a type that is not a valid name.'
---
Only super admins who may also save the plugin configuration (`admin.super` and `api.config.write`) may use the builder routes: it writes files Grav loads as configuration and can enable collections. An API key limited to some scopes needs `admin.super` among them. Everyone else gets `403`. `GET /flex-objects` lists `builder` in `meta.features` for callers who may. Flex Objects 2.0.0 and later.

The answer has the `type`, the `blueprint` it was loaded from, whether it is `enabled`, `editable` and, when it is not, the `reason`, then the `model`, the file's `yaml` and its `hash`, `media` (whether objects keep their own media folder) and `notes`. The `hash` is the SHA-256 of the file's text. Send it back with [Save Collection](#save-collection), which refuses to write over a file that changed since.

The builder edits only flat, short-form blueprints in `user/blueprints/flex-objects/`. For anything else `editable` is false, `model` is `null`, and `yaml` and `hash` are still given when the file can be read, so a client can show the file. The `reason` is one of:

| Reason | Meaning |
|--------|---------|
| `builtin` | Accounts, groups and pages have their own screens. |
| `not_user_blueprint` | The blueprint belongs to a plugin, a theme or Grav itself, not to `user/blueprints/flex-objects`. |
| `full_form` | The blueprint uses the full form: a `config` block or `@` directives. |
| `layout` | The form uses tabs, sections, columns or dotted field names. |
| `unreadable` | The file can't be read or isn't valid YAML. |

This is the answer for a collection that is not enabled yet and uses the full form:

```json
{
  "data": {
    "type": "magazines",
    "blueprint": "blueprints://flex-objects/magazines.yaml",
    "enabled": false,
    "editable": false,
    "reason": "full_form",
    "model": null,
    "yaml": "title: Magazines\ndescription: ''\ntype: flex-objects\nicon: list\nlabel: '{{ object.name }}'\n# export: true\nconfig:\n  data:\n    storage: 'user-data://flex-objects/magazines.yaml'\nform:\n  validation: loose\n  fields:\n    published:\n      type: toggle\n      label: Published\n      default: 1\n      options:\n        1: PLUGIN_ADMIN.YES\n        0: PLUGIN_ADMIN.NO\n      validate:\n        type: bool\n      list: true\n    name:\n      type: text\n      label: Name\n      validate:\n        required: true\n      list: link\n      search: true\n    description:\n      type: textarea\n      label: Description\n      search: true\n",
    "hash": "93044ed79ef55c6ac40f792cf5cfcc74f150df5d484881c04588b972db6ceddd",
    "media": false,
    "notes": [
      {
        "code": "full_form",
        "message": "The blueprint uses the full form (a `config` block or `@` directives). Edit it in the YAML file."
      },
      {
        "code": "disabled",
        "message": "This collection is not enabled yet."
      }
    ]
  }
}
```

## The model

The model is plain JSON that [Preview Collection](#preview-collection), [Save Collection](#save-collection) and [Create Collection](#create-collection) take back.

| Field | Meaning |
|-------|---------|
| `type` | The collection's type. |
| `title`, `description`, `icon` | As in the blueprint. |
| `label` | The item label template, such as `{{ object.title }}`. |
| `export` | Whether CSV, JSON and YAML export is on. |
| `trash` | `{ enabled, days }`: the [trash](/2/advanced/flex/trash) setting. `days` is 0 to 3650, and 0 keeps entries until they are purged by hand. |
| `storage` | `files` or `database`. |
| `fields` | The fields, in form order. |
| `extra` | Other settings of the blueprint the builder doesn't edit, written back as they were. |

A field has `name`, `type`, `label`, `required`, `default`, `help`, `placeholder`, `options` (for `select` and `radio`, a list of `{ value, label }`), `list` (`false`, `column` or `link`), `search`, `filter`, `index`, `relation` (`{ to, multiple, on_delete, inverse }`, for a relation field), `locked` and `extra`. A `locked` field is of a kind the builder doesn't offer: it can be moved or removed, and is written back exactly as the file has it. A `null` where a setting is expected means the file holds a value the builder can't represent. The value stays in `extra` and is written back as it was.

`notes` explains the state of the collection. Each note has a `code` and a `message`: the `reason` when the collection can't be edited, `disabled` while it is not enabled, `storage` with the `storage` and the `command` that moves it to the other one (`bin/plugin flex-objects migrate-storage podcasts --to=database --switch`), and `config_override` when `user/config/flex/<type>.yaml` overrides settings of the collection, which the builder never changes.
