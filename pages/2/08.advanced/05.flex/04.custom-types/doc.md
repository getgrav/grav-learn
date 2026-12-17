---
title: Creating a Custom Type
taxonomy:
    category: docs
process:
    twig: false
---

# Creating a Custom Type

For many sites, the main reason to reach for Flex Objects is to define your own data type: records that are neither small enough to live in configuration nor page-like enough to be individual pages. A team directory, a list of events, product entries, testimonials and job listings are all good candidates.

A custom type is defined by a single **blueprint** YAML file. Since Flex Objects 2 that file can be short: a title, the fields, and a few hints on the fields saying which ones to list and search. Grav fills in everything else. When you need more control, every setting can still be written out in full, and what you write always wins.

## The smallest working blueprint

Save this as `user/blueprints/flex-objects/testimonials.yaml`. The file name (`testimonials`) becomes the **type name** you will use everywhere else: in the Admin2 address, the REST API path and the template folders.

[codesh=yaml]
title: Testimonials
type: flex-objects

form:
  fields:
    name:
      type: text
      label: Name
      validate:
        required: true
    quote:
      type: textarea
      label: Quote
[/codesh]

That is a complete directory. With no hints at all, Grav stores the objects in `user/data/flex-objects/testimonials.json`, lists the Name column in Admin2 (the quote is a textarea, so it isn't a default column) with a link to the editor, searches the name, uses the name as the heading of the edit screen, and adds a sidebar entry and a `flex.testimonials` permission group.

> [!IMPORTANT]
> The `type: flex-objects` line is required and must never be changed. It is what tells Grav that this YAML file is a Flex type definition rather than an ordinary form or page blueprint.

### Switch it on

Creating the file is not enough on its own. Open **Collections** in Admin2, find the blueprint under **Available** and click **Enable**. That adds the blueprint to the `directories` list in `user/config/plugins/flex-objects.yaml`, which you can also edit by hand:

[codesh=yaml]
directories:
  - 'blueprints://flex-objects/testimonials.yaml'
[/codesh]

Then check it:

[codesh=bash]
bin/plugin flex-objects doctor testimonials
[/codesh]

The doctor reports anything Grav can't make sense of, such as a list column that names a field that doesn't exist. `0 errors` means the directory is ready.

> [!TIP]
> `bin/plugin flex-objects new <type>` writes a starter short-form blueprint with a published toggle, a name and a description. Add `--title="..."`, `--storage=json|yaml|folder` and `--enable` as needed.

## Field hints

Hints are extra keys on a field in `form.fields`. They affect the directory's list, search and filters, and `translate` decides which values are kept per language. The edit form ignores the others.

[div class="table-keycol"]

| Hint | Values | What it does |
| :--- | :--- | :--- |
| `list` | `true` | Show the field as a column in the Admin2 list. |
| | `link` | Show it as a column that opens the editor when clicked. |
| | `{ width: 10, link: true, label: Live }` | A column with a width (in percent), a link, and a shorter heading than the field label. Each key is optional. |
| `search` | `true` | The list's search box looks in this field. |
| `filter` | `false` | Don't offer a filter for this field, and don't let the list be sorted by it unless it is a column. |
| `index` | `true` | Keep the field's value in the directory index, so filtering and sorting on it don't load every object. Relation fields are always indexed. |
| `translate` | `true` | Keep one value of the field per language. Needs a site with more than one language, and can't be combined with `index`. See [Multilingual Collections](/2/advanced/flex/multilingual). |

[/div]

A field without hints is still stored, edited and returned by the API. Apart from `translate`, hints only decide what the list offers.

### What Grav fills in

Each of these is used only when the blueprint doesn't say otherwise.

[div class="table-keycol"]

| Setting | Default |
| :--- | :--- |
| Storage | One JSON file, `user-data://flex-objects/<type>.json`. |
| List columns | The fields with a `list` hint. With no hints anywhere, the first four fields that hold data, leaving out hidden, password, long text (`textarea`, `markdown`, `editor`) and structured (`list`, `array`) fields. If no column links to the editor, the first text, email, url or tel column does. |
| Search | The fields with `search: true`. Otherwise the columns that link to the editor, and failing that the text columns. Password and 2FA fields, and fields guarded with `security@`, are never searched. |
| Edit screen heading | The top-level `label`, otherwise the first text field. |
| Sidebar entry | The title and `icon`, at `/<type>` in Admin2. The icon defaults to a list icon. |
| Permissions | A `flex.<type>` group with list, create, read, update and delete, shown with the other directories in the group and user editors. Only for blueprints without a `config.admin` block. |
| Export | Off. Turn it on with `export: true`. |

[/div]

### Filters

Admin2 offers a filter for every field the blueprint allows, with a control chosen from the field type:

[div class="table-keycol"]

| Field types | Filter |
| :--- | :--- |
| `toggle`, `checkbox`, `switch` | Yes or no |
| `select`, `radio`, `checkboxes`, `selectize` with options | Pick one or more values |
| `date`, `datetime`, `time`, `month`, `week` | From and to |
| `number`, `range` | From and to |
| `text`, `email`, `url`, `tel`, `textarea` | Contains |
| `relation` | Pick one or more related objects |

[/div]

File and media fields, `markdown`, `editor`, `list`, `array` and password fields have no filter. Add `filter: false` to take any other field out.

## Top-level keys

[div class="table-keycol"]

| Key | Example | What it does |
| :--- | :--- | :--- |
| `title` | `Team` | The name in Admin2 and the sidebar. |
| `description` | `The people behind the company.` | Shown on the Collections page. |
| `type` | `flex-objects` | Required, always `flex-objects`. |
| `icon` | `users` | A [Font Awesome](https://fontawesome.com/search?ic=free) icon name for the sidebar and Collections page, with or without the `fa-` prefix. |
| `label` | `'{{ object.last_name }}, {{ object.first_name }}'` | How one object is named: the edit screen heading, and the name shown wherever another directory points at it. Only `{{ object.<field> }}` placeholders are filled in, optionally with a fallback (`{{ object.name ?? 'New person' }}`). |
| `export` | `true` | Offer CSV, JSON and YAML downloads in Admin2 and through the API. |
| `translate` | `source: en` | The language the stored data is written in, for fields marked `translate: true`. Defaults to the site's default language. |

[/div]

## A fuller example

This is the team directory from the [worked examples](/2/advanced/flex/examples/team-directory), trimmed a little:

[codesh=yaml]
title: Team
description: The people behind the company, with their role, department and office.
type: flex-objects
icon: users
label: '{{ object.name }}'
export: true

form:
  validation: loose
  fields:
    published:
      type: toggle
      label: Published
      default: 1
      options:
        1: PLUGIN_ADMIN.YES
        0: PLUGIN_ADMIN.NO
      validate:
        type: bool
      list: { width: 8, label: Live }
    name:
      type: text
      label: Name
      validate:
        required: true
      list: link
      search: true
    role:
      type: text
      label: Role
      list: true
      search: true
    department:
      type: select
      label: Department
      options:
        engineering: Engineering
        design: Design
        support: Customer Support
      validate:
        required: true
      list: true
    started:
      type: date
      label: Start date
    pronouns:
      type: text
      label: Pronouns
      filter: false
    bio:
      type: textarea
      label: Short bio
[/codesh]

The list has Live, Name, Role and Department columns. Search looks in the name and role. The filters offer Live (yes or no), Department (choices), Start date (a date range), and Name, Role and Short bio (contains). Pronouns has no filter.

To make one directory point at another, add a `relation` field. That is covered on its own page: [Relations](/2/advanced/flex/relations).

## Choosing the storage

The default single JSON file suits a few hundred small records. For a directory where each object keeps its own images or files, store one folder per object:

[codesh=yaml]
title: Books
type: flex-objects

config:
  data:
    storage:
      class: 'Grav\Framework\Flex\Storage\FolderStorage'
      options:
        folder: 'user-data://flex-objects/books'

form:
  fields:
    title:
      type: text
      label: Title
      list: link
    cover:
      type: file
      label: Cover
      multiple: false
      accept:
        - 'image/*'
[/codesh]

A `config` block that only sets `data` still counts as short form: the list, search, menu and the `flex.books` permission group are filled in as before. `bin/plugin flex-objects new books --storage=folder` writes this for you. All the storage classes and formatters are listed in the [Blueprint Reference](/2/advanced/flex/custom-types/blueprint-reference#storage).

## The full form

Before Flex Objects 2 every setting had to be written out under `config`. That still works, and it is how you reach the settings the short form doesn't cover: a default sort order, a page size, nested detail rows, a custom object class, custom permissions. Anything you write under `config` is used exactly as written, and Grav fills in only what is missing.

[codesh=yaml]
title: Contacts
description: Simple contact directory with tags.
type: flex-objects

config:
  data:
    storage: user-data://flex-objects/contacts.json
    ordering:
      last_name: ASC
    search:
      fields:
        - last_name
        - first_name
        - email
  admin:
    list:
      fields:
        last_name:
          link: edit
        first_name:
          link: edit
        email:
        website:
      options:
        per_page: 20
        order:
          by: last_name
          dir: asc
    menu:
      list:
        title: Contacts
        icon: address-card
        priority: 2
    permissions:
      admin.contacts:
        type: crudpl
        label: Contacts
      api.contacts:
        type: crudpl
        label: Contacts API

form:
  validation: loose
  fields:
    published:
      type: toggle
      label: Published
      default: 1
      options:
        1: PLUGIN_ADMIN.YES
        0: PLUGIN_ADMIN.NO
      validate:
        type: bool
    last_name:
      type: text
      label: Last Name
      validate:
        required: true
    first_name:
      type: text
      label: First Name
      validate:
        required: true
    email:
      type: email
      label: Email Address
    website:
      type: url
      label: Website URL
    tags:
      type: selectize
      label: Tags
      validate:
        type: commalist
[/codesh]

You can mix the two. A blueprint with a `config.admin.list.options` block and hints on its fields gets its columns from the hints and its page size from the block.

> [!WARNING]
> A blueprint that has a `config.admin` block keeps exactly the permissions it declares and gets no `flex.<type>` group. If it declares none, only super admins and accounts holding the generic `admin.flex-object.*` or `api.flex-object.*` permissions can use it. Declare a `permissions` block, as above, or leave `config.admin` out. See [Permissions](/2/advanced/flex/custom-types/blueprint-reference#permissions).

## Blueprint anatomy

[codesh=yaml]
title: Contacts               # Human-readable name
description: A directory...    # Short description
type: flex-objects            # Always flex-objects, never change
icon: address-card            # Short form: sidebar icon
label: '{{ object.name }}'    # Short form: how one object is named
export: true                  # Short form: CSV, JSON and YAML downloads

config: {}       # Storage, Admin2 list/edit/menu/permissions, frontend templates (all optional)
blueprints: {}   # Directory-wide configure form (optional)
form: {}         # The per-object edit form and its fields, with hints
[/codesh]

Every `config` option is described in the **[Blueprint Reference](/2/advanced/flex/custom-types/blueprint-reference)**.

## Two classic gotchas

Two mistakes catch nearly everyone writing their first Flex blueprint. Both come from treating a Flex blueprint like an ordinary Grav form.

**Do not use the simple list field format.** Grav forms let you describe fields as a plain list (the format shown in **[Create a simple single form](/2/forms/forms)**). Flex does not support that shorthand. Always write `form.fields` as a keyed map, where each field's key is its name and its value is the field configuration, exactly as in the examples above.

**Do not include a `process` section in the form.** A regular Grav form uses a `process` block to define what happens on submit (send an email, save to a file, and so on). Flex ignores that section entirely, because saving is handled by the storage layer. Adding one does nothing and only causes confusion, so leave it out.

> [!WARNING]
> Be careful when you change the blueprint of a type that already has saved records. Make sure existing objects still load and save cleanly under the new blueprint. Renaming or removing a field can leave older records unable to display. Run the doctor after every change.

## Where to go next

- **[Relations](/2/advanced/flex/relations)**: link one directory to another.
- **[Blueprint Reference](/2/advanced/flex/custom-types/blueprint-reference)** covers every `config`, `blueprints`, and `form` option, including storage strategies, formatters, permissions, list-field options, and export.
- **[Displaying Flex Content](/2/advanced/flex/frontend)**: templates, layouts and the shortcode.
- The **[REST API endpoints](/2/api/endpoints/flex-objects)** document how to read and write your type over HTTP.
