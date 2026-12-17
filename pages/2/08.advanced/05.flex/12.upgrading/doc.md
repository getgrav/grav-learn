---
title: Upgrading to Flex Objects 2
taxonomy:
    category: docs
process:
    twig: false
---

# Upgrading to Flex Objects 2

Flex Objects 2 is built so existing directories keep working: full blueprints, stored data, templates and permissions all carry over. This page lists what you need, the few things that behave differently, and how to move a blueprint to the short form when you want to.

## Requirements

[div class="table-keycol"]

| Package | Version |
| :--- | :--- |
| Grav | 2.2.43 or later, **2.2.47** for Flex Objects 2.1.0 |
| PHP | 8.3 or later |
| API plugin | 1.1.37 or later, 1.1.42 for the translation parts of the REST API |
| Admin2 | 2.2.32 or later, when Admin2 is installed (GPM updates it; it isn't installed for you). 2.2.37 for the translation screens |
| Flex Objects | 2.0.0, or 2.1.0 for [multilingual collections](/2/advanced/flex/multilingual) |

[/div]

Grav 1.7 sites and the classic admin stay on Flex Objects 1.4.x.

Update Grav first, then the plugins:

[codesh=bash]
bin/gpm selfupgrade
bin/gpm update
bin/grav clear
bin/plugin flex-objects doctor
[/codesh]

The doctor checks every enabled directory. Fix anything it reports as an error before going further.

## What keeps working

- **Full blueprints** are used exactly as written. Grav only fills in settings a blueprint leaves out, such as a sidebar route or an edit heading.
- **Stored data** doesn't change format. Nothing is migrated.
- **Templates** in `flex/<type>/collection/` and `flex/<type>/object/` are found in the same places.
- **Declared permissions** (`admin.<type>`, `api.<type>`) are checked as before, with either prefix granting the action.
- **`config.admin.views.list`** and the other `views.*` spellings are still read, as if they were written as `config.admin.list`.
- **Nested detail rows** (`config.admin.list.detail`) still work.

## What behaves differently

- **Short-form blueprints get a `flex.<type>` permission group.** A blueprint counts as short form when it has neither a `config.admin` nor a `config.data.storage` block. Accounts that reached it through the generic `admin.flex-object.<action>` permissions keep their access unless you explicitly deny the new group. Grant the new group to your editors going forward. Full blueprints (with either block) keep the permissions they had, so updating Grav before Flex Objects changes nothing for them.
- **The generic grants have an API counterpart.** `api.flex-object.<action>` now grants what `admin.flex-object.<action>` always has, and the REST API (and so Admin2) accepts either one. They reach every collection without permissions of its own and every collection with a generated `flex.<type>` group, never one that declares its own, and a collection's own explicit deny still wins. Admin2's permission editor offers them as **Flex Objects** and **Flex Objects API**, in place of the old `admin.flex-objects` and `api.flex-objects` groups, which granted nothing.
- **Filters, sorting and `fields=` only accept fields the caller may use.** Password, 2FA and `security@` fields are never filterable, sortable or returned as columns, and fields that aren't list columns need `read` permission. An API client that sorted by such a field now gets the default order.
- **Exports leave out password, 2FA and `security@` fields**, and exports follow the current list view (search, filters, sort).
- **The sidebar badge counts from the index**, so it includes unpublished objects, matching the Collections page and the `/count` endpoint.
- **A blueprint with broken YAML** no longer stops every API request. It is left out of the sidebar and reported by the doctor.

## Moving a blueprint to the short form

You don't have to. When you next edit a blueprint, though, the short form is easier to keep right. Here is the Contacts blueprint as it was before Flex Objects 2, trimmed to two fields:

[codesh=yaml]
title: Contacts
description: Simple contact directory with tags.
type: flex-objects

config:
  admin:
    router:
      path: '/contacts'
    menu:
      list:
        route: '/contacts'
        title: Contacts
        icon: fa-address-card
        authorize: ['admin.contacts.list', 'admin.super']
        priority: 2
    template: default
    permissions:
      admin.contacts:
        type: crudpl
        label: Contacts
      api.contacts:
        type: crudpl
        label: Contacts API
    list:
      title: last_name
      fields:
        last_name:
          link: edit
        email:
    edit:
      title:
        template: "{{ object.last_name ?? 'Last' }}"
    export:
      enabled: true
      method: 'jsonSerialize'
      formatter:
        class: 'Grav\Framework\File\Formatter\YamlFormatter'
      filename: 'contacts'
  data:
    object: 'Grav\Common\Flex\Types\Generic\GenericObject'
    collection: 'Grav\Common\Flex\Types\Generic\GenericCollection'
    index: 'Grav\Common\Flex\Types\Generic\GenericIndex'
    storage:
      class: 'Grav\Framework\Flex\Storage\SimpleStorage'
      options:
        formatter:
          class: 'Grav\Framework\File\Formatter\JsonFormatter'
        folder: user-data://flex-objects/contacts.json
    search:
      options:
        contains: 1
      fields:
        - last_name
        - email

form:
  validation: loose
  fields:
    last_name:
      type: text
      label: Last Name
      validate:
        required: true
    email:
      type: email
      label: Email Address
[/codesh]

And the same directory in the short form:

[codesh=yaml]
title: Contacts
description: Simple contact directory with tags.
type: flex-objects
icon: address-card
label: "{{ object.last_name ?? 'Last' }}"
export: true

config:
  admin:
    permissions:
      admin.contacts:
        type: crudpl
        label: Contacts
      api.contacts:
        type: crudpl
        label: Contacts API
    menu:
      list:
        priority: 2
  data:
    storage: user-data://flex-objects/contacts.json
    search:
      options:
        contains: 1

form:
  validation: loose
  fields:
    last_name:
      type: text
      label: Last Name
      validate:
        required: true
      list: link
      search: true
    email:
      type: email
      label: Email Address
      list: true
      search: true
[/codesh]

What moved where:

- The list columns and search fields became `list` and `search` hints on the fields.
- The edit heading became the top-level `label`, the export block became `export: true`, and the menu icon became the top-level `icon`.
- The router, route, menu title, `authorize`, template and the default object, collection and index classes are filled in, so they were dropped.
- The storage path stays, because this directory's data file is already there. Without it the default would be the same file, but writing it down keeps it clear.
- The `permissions` block stays, so accounts already granted `admin.contacts.*` or `api.contacts.*` keep their access. A directory that keeps a `config.admin` block always needs its own `permissions`.

If your directory has no permissions people rely on yet, drop the whole `config.admin` block instead. The directory then gets a `flex.contacts` group, and the menu priority goes back to the default.

Check the result with:

[codesh=bash]
bin/grav clear
bin/plugin flex-objects doctor contacts
[/codesh]

Then open the list in Admin2 and compare the columns and search with what you had.

## From detail rows to relations

Before Flex Objects 2, a directory could show related rows from another directory with `config.admin.list.detail`, matching a field of one to the key of the other. That still works. A relation field does more: a picker instead of a text box, names instead of keys, a panel on the other side, and a delete rule.

If the linking field already holds the key of the other object, switching is a change to the field and nothing else:

[codesh=yaml]
# Before: a text field holding a company key
company_id:
  type: text
  label: Company

# After: a relation to the companies directory
company_id:
  type: relation
  to: companies
  label: Company
  on_delete: nullify
  list: true
[/codesh]

The stored values stay the same. Remove the `list.detail` block from the companies blueprint afterwards: the relation's panel replaces it. If the field held something other than the key (an email address, say), you'd need to change the data too; the doctor lists every value that doesn't match an existing object.

See [Relations](/2/advanced/flex/relations) for every option.
