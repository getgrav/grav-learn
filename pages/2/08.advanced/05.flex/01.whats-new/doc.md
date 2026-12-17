---
title: What's New in Flex Objects 2
taxonomy:
    category: docs
process:
    twig: false
---

# What's New in Flex Objects 2

Flex Objects 2.0 makes custom data much quicker to set up and lets directories point at each other. A directory used to need a long blueprint with storage, list columns, search fields, a menu entry and a permissions block spelled out by hand. Now a title and a list of fields is enough, and Grav fills in the rest. Fields can also be relations, so a book can point at its author, a review at its book, and an event at its venue and speakers, with Admin2, Twig and the REST API all following those links.

Flex Objects 2.0.0 needs **Grav 2.2.43** or later, **PHP 8.3** or later, the **API** plugin 1.1.37 or later and, where Admin2 is installed, **Admin2 2.2.32** or later. Grav 1.7 sites and the classic admin stay on the 1.4.x line.

Flex Objects 2.1.0 adds [multilingual collections](#multiple-languages) and needs **Grav 2.2.47** or later, with **API 1.1.42** and **Admin2 2.2.37** for the REST and Admin2 parts.

> [!TIP]
> The fastest way to see it all working is to download one of the [worked examples](/2/advanced/flex/examples). Each one is a zip you copy into a site's `user` folder.

## Short-form blueprints

This is a complete directory. Save it as `user/blueprints/flex-objects/team.yaml` and enable it:

[codesh=yaml]
title: Team
type: flex-objects
icon: users
label: '{{ object.name }}'
export: true

form:
  validation: loose
  fields:
    name:
      type: text
      label: Name
      validate:
        required: true
      list: link
      search: true
    department:
      type: select
      label: Department
      options:
        engineering: Engineering
        design: Design
        support: Customer Support
      list: true
    email:
      type: email
      label: Email
      list: true
      search: true
    pronouns:
      type: text
      label: Pronouns
      filter: false
[/codesh]

From that, Grav works out where the objects are stored (`user/data/flex-objects/team.json`), the Admin2 list columns and which one links to the editor, the fields the search box looks in, the sidebar entry with its icon, the heading of the edit screen, CSV/JSON/YAML export and a `flex.team` permission group. Anything you spell out yourself is kept exactly as written, so older full blueprints keep working unchanged. See [Creating a Custom Type](/2/advanced/flex/custom-types) for every hint and default.

There is also a command that writes a starter blueprint for you:

[codesh=bash]
bin/plugin flex-objects new recipes --title="Recipes" --enable
[/codesh]

## Relations

A `relation` field holds the key of an object in another directory, or a list of keys with `multiple: true`:

[codesh=yaml]
author:
  type: relation
  label: Author
  to: authors
  on_delete: restrict
  list: true
genres:
  type: relation
  label: Genres
  to: genres
  multiple: true
  on_delete: nullify
[/codesh]

What that gives you:

- **Admin2** edits the field with a searchable picker (chips you can reorder for `multiple`), shows names instead of keys in the list, and adds a panel under the edit form of the other side, so an author's page lists their books with an **Add** button.
- **Deletes follow a rule** you choose per field: `restrict` refuses to delete an author who still has books, `nullify` clears the link, and `cascade` deletes the reviews of a deleted book too. The whole delete is checked before anything is written, and Admin2 shows exactly what will happen.
- **Twig** gets `object.related('author')`, `object.referencedBy('books')` and `collection.preloadRelated('author', 'genres')`.
- **The REST API** gets `include=author,genres`, `/flex-objects/{type}/{key}/related/{name}` in both directions, and `/references` to ask what a delete would change.

Relation fields and fields marked `index: true` are kept in the directory index, so filtering and sorting on them don't load every object. The [Relations](/2/advanced/flex/relations) page covers all of it.

## Admin2

![The Admin2 Collections page: a card for each enabled directory with its icon, description, number of items and last update, and an Available section with an Enable button for the Contacts blueprint](/2/advanced/flex/administration/collections-overview.png)

- A **Collections** page lists every directory with its size and last change, plus the blueprints you've installed but not switched on yet, each with an **Enable** button.
- **Filters** built from the field types: yes/no, choices, date ranges, number ranges, text and relations. The search, filters, sort order and page are kept in the URL, so a filtered list can be bookmarked or shared.
- **Bulk actions**: select rows to delete them together or set a yes/no or choice field on all of them.
- **Export** of exactly what the list shows, as CSV, JSON or YAML.
- A **column chooser**, remembered for each person and directory.
- **Live counts** in the sidebar.
- Files added while creating an object are kept in a private draft and moved into the object's folder when it is saved.

See [Managing Flex in Admin2](/2/advanced/flex/administration).

## The REST API

The [Flex Objects endpoints](/2/api/endpoints/flex-objects) gained typed filters (`filters[field][from]`, `[to]`, `[contains]`, `[in]`), `fields=` to pick columns, `include=` for related objects, a `batch` endpoint for up to 500 updates or deletes, `count`, `related`, `references`, export of the current view, and directory metadata that describes every field's filter control and every relation.

## The doctor

[codesh=bash]
bin/plugin flex-objects doctor
[/codesh]

The doctor checks every enabled directory (or one, if you name it) for broken YAML, missing files or classes, unwritable storage, list or search fields that don't exist, relations pointing at directories that aren't enabled, reverse names that clash, delete loops and keys of objects that no longer exist. Super admins see the same findings in Admin2. See [Troubleshooting](/2/advanced/flex/troubleshooting).

## Database storage

Large directories can live in SQLite, MySQL, MariaDB or PostgreSQL instead of one JSON file or one folder per object. One line in a blueprint turns it on:

[codesh=yaml]
storage: database
[/codesh]

Lists, filters, sorting, search and relation lookups are then answered by the database, so they don't load every object. A command moves an existing directory over and checks the copy before it switches:

[codesh=bash]
bin/plugin flex-objects migrate-storage books --to=database --switch
[/codesh]

Nothing is deleted from the old storage, and the same command moves a directory back. See [Database Storage](/2/advanced/flex/database-storage).

## Trash

With `trash: true` in a blueprint, a deleted object is kept for 30 days instead of being removed. It is saved together with its media and with everything the delete changed: the objects a `cascade` removed and the links a `nullify` cleared. Restoring puts all of that back. Admin2 has a Trash page for each directory, the REST API and the `trash` command can list, restore and purge, and a delete in Admin2 offers an Undo. See [Trash](/2/advanced/flex/trash).

## Collection Builder

Super admins can create a directory and edit its fields in Admin2, without writing YAML. The builder shows a review of the exact change before it writes the blueprint, keeps the last 20 versions of the file, and refuses blueprints it can't edit safely rather than rewriting them. See [Collection Builder](/2/advanced/flex/collection-builder).

## Multiple languages

Flex Objects 2.1.0 makes a collection multilingual in two parts. The labels of a collection (its title, field labels, help texts, placeholders and option names) translate through language keys that Flex derives from the blueprint, such as `FLEX_BOOKS.FIELDS.TITLE.LABEL`, and the Translations section of Admin2 lists them under **Flex Objects**. The values of chosen fields translate too:

[codesh=yaml]
translate:
  source: en
form:
  fields:
    title:
      type: text
      translate: true
[/codesh]

The French title is stored with the object, so `/fr/library` shows it, with a fallback to the source language for items that aren't translated yet. Admin2 gets a language switcher in the editor and the list, a Languages column and an **Untranslated in** filter. The REST API takes `lang` and `untranslated`, `DELETE /flex-objects/{type}/{key}/translations/{lang}` removes a translation, and the CLI has `translations status` and `translations prune`. Database storage keeps one value per language. This release also adds the `admin.flex-object` and `api.flex-object` permission groups for collections without permissions of their own. See [Multilingual Collections](/2/advanced/flex/multilingual).

## Upgrading

Existing blueprints keep working. The [Upgrading to Flex Objects 2](/2/advanced/flex/upgrading) page lists what changed, what to check and how to move a blueprint to the short form.
