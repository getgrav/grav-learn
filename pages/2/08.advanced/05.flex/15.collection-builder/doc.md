---
title: Collection Builder
taxonomy:
    category: docs
process:
    twig: false
---

# Collection Builder

The Collection Builder creates a directory and edits its fields in Admin2, without writing YAML. It writes a [short-form blueprint](/2/advanced/flex/custom-types) to `user/blueprints/flex-objects/`, the same file you would write by hand, so anything it makes can also be edited in a text editor, committed to git and moved to another site.

It needs **Flex Objects 2.0.0** or later and **Admin2 2.2.32** or later.

## Who can use it

Only super admins who may also change the plugin settings. The builder writes files that Grav loads as configuration and can enable collections, so it asks for the same permission as saving **Plugins** > **Flex Objects**. An API key that is limited to some scopes needs `admin.super` among them.

For everyone else the **New collection** and **Edit fields** buttons don't appear. On a site with an older Flex Objects they don't appear either.

## Creating a collection

Open **Collections** in the Admin2 sidebar and choose **New collection**. The page has the list of fields on the left and the collection's settings on the right.

![The Admin2 collection builder for Authors: a list of five fields with their kind, name and chips such as Required, Link, Search, Column and Index, and a settings card with the title, type, description, item label, export, trash and storage](builder-editor.png)

The settings are:

[div class="table-keycol"]

| Setting | What it does |
| :--- | :--- |
| Title and icon | The name of the collection in the sidebar and the Collections page. The icon button next to the title picks its icon. |
| Type | The collection's name in addresses and file names, such as `podcasts`. It is filled in from the title, and can't be changed after the collection is created. It must be 2 to 48 lower case letters, numbers and dashes, start with a letter, and not be used by another collection. `blueprints`, `builder`, `config`, `drafts`, `new` and `trash` are taken, since Admin2 and the API use them in addresses. |
| Description | A line shown on the Collections page. |
| Item label | How an item is named in lists, pickers and page titles, such as `{{ object.name }}`. **Insert field** adds a field's placeholder for you. |
| Export | Offers CSV, JSON and YAML downloads of the list. |
| Trash | Deleted items go to the [trash](/2/advanced/flex/trash) first. The number is how many days they stay there, and 0 keeps them until the trash is emptied. New collections start with it on. |
| Storage | Files or a [database](/2/advanced/flex/database-storage), chosen when the collection is created. |

[/div]

Choose **Add field** (or **Add the first field**), pick a kind of value, and fill in the field's side sheet. The kinds are text, long text, Markdown, email, web address, phone, number, yes or no, dropdown, choice buttons, date, date and time, color, tags and relation. A file kind is offered too when the storage keeps media for each object, which means folder or database storage.

![The side sheet for a new Yes or no field: kind of value, label, the name still_writing worked out from it, required, default value, help text, and how it shows in the list: off, column or link, with Filterable and Indexed switches](builder-field-sheet.png)

For every field you set:

- **Label** and **Name**. The name is the key each item stores its value under: lower case letters, numbers and `_`, starting with a letter or `_`, 64 characters at most, and unique in the collection. `key`, `storage_key`, `storage_timestamp`, `flex_key`, `created_timestamp`, `updated_timestamp` and `__meta` are used by every item and can't be names.
- **Required**, a **default value**, **help text** and a **placeholder**, where the kind has them.
- **Options** for dropdowns and choice buttons, as pairs of a stored value and a label, which you can reorder.
- **Show in the list**: off, a **column**, or the **link** that opens the item.
- **Searchable**, **Filterable** and **Indexed**. These are the [field hints](/2/advanced/flex/custom-types#field-hints) `search`, `filter` and `index`. Which of them a kind offers depends on the kind, for instance long text can be searched but not indexed.

A **relation** field also has the collection it points at, whether it holds several items, what a delete does (**Restrict**, **Clear the reference** or **Delete these too**, which are `restrict`, `nullify` and `cascade`) and, under **Advanced**, the reverse list name or hiding the reverse side. See [Relations](/2/advanced/flex/relations) for what those mean. A required relation can't clear its reference on delete, and the builder tells you.

Drag a field by its handle to reorder, or focus the handle and press Alt with the arrow keys. A field's name can't change once the collection is saved, because stored values stay under it. To rename, remove the field and add a new one. Removing a field leaves the values already stored in the items where they are.

## Translations

A field's sheet has a **Translatable** switch: the field holds one value per language, and fields that aren't translatable are shared by every language. The switch is offered on text, textarea, markdown, email, url, tel, select, radio, date, datetime and selectize fields, and not on number, toggle, color, relation, file and the other types.

Once a field is translatable, the collection's settings show a **Source language**, the language items are first written in. It defaults to the site's default language, and the builder writes `translate: {source: <language>}` into the blueprint, next to the field's `translate: true`. The switch only does something on a site with more than one language, and a translatable field can't also be indexed. See [Multilingual Collections](/2/advanced/flex/multilingual) for what that does.

## Editing fields

**Edit fields** in the toolbar of a collection's list, or on its card on the Collections page, opens the same page for an existing collection. Collections you didn't build can be edited too, as long as they meet the rules below. The type and the storage are shown but can't be changed here. Changing the storage of an existing collection is done with [`migrate-storage`](/2/advanced/flex/database-storage#moving-data), and the builder shows the exact command with a **Copy** button.

## What it refuses

The builder edits only short-form blueprints in `user/blueprints/flex-objects/` whose form is a flat list of fields. Anything else opens read-only, with the reason and the blueprint's YAML, and you edit the file as before:

![The builder page of the Books collection, read-only: a message that this collection can't be edited here because its blueprint uses the full form, and the blueprint file's YAML below it](builder-readonly.png)

[div class="table-keycol"]

| Why it is refused | Why |
| :--- | :--- |
| The blueprint belongs to a plugin, a theme or Grav itself | The builder writes only your own files in `user/blueprints/flex-objects/`. A file inside a plugin would be replaced by the next update. |
| It is accounts, groups or pages | They have their own screens and storage. |
| It uses the full form: a `config` block or any `@` directive such as `extends@` or `import@` | The builder can't show what those do, and rewriting them could change how the collection behaves. |
| Its form has tabs, sections, columns or other containers, or dotted field names | The builder edits a flat list of fields. |
| The file can't be read or isn't valid YAML | There is nothing safe to edit. |

[/div]

Inside an editable blueprint, nothing is thrown away:

- **Fields of a kind the builder doesn't offer** are kept as locked rows. You can move or remove them, not edit them, and they are written back exactly as read.
- **Settings the builder doesn't know**, on the blueprint or on a field, are kept as **other settings** and written back as they were.
- **Comments in the file are not kept.** The review warns about them, and the backup keeps the original.
- **`user/config/flex/<type>.yaml`** isn't touched. The builder tells you when that file exists and overrides settings.

A file the builder writes is block-style YAML with a fixed key order, and it leaves out values that are the default, such as `required: false`, `filter: true`, `index: false` and `on_delete: restrict`. So the first time you save a hand-written blueprint, its text may change a lot even if the collection doesn't. The review shows you that before anything is written.

## Review, save and backups

**Review changes** opens the YAML as it will be written, as a line diff against the file on disk. Two changes to a collection you made earlier look like this:

![The Review changes dialog for Podcasts: a line diff showing five added lines for an Episodes number field with list: true and index: true](builder-review-diff.png)

The review also lists:

- **Problems to fix** before saving. The builder runs the normal blueprint checks and the [doctor](/2/advanced/flex/troubleshooting#run-the-doctor-first) on what it is about to write. Any error blocks saving.
- **Things to check**, which don't block: a field removed while items still hold values for it, a field whose kind changed (existing values aren't converted), a change to which fields are listed, searched, filtered or indexed on a database collection (the stored query values are rebuilt, and `bin/plugin flex-objects db reindex <type>` finishes it for a large one), comments that will be dropped, and an item label that names a field the collection doesn't have.
- **Notes**, such as where the items are stored.

**Save** writes `user/blueprints/flex-objects/<type>.yaml` and clears the cache. Before it does, it keeps the file as it was in `user/data/flex-objects/.blueprint-backups/<type>/`, named by date and time, and keeps the newest 20. The new file is written to a temporary file first and renamed into place, so a failed write leaves the old one in place.

For a new collection, the review shows the whole file and offers **Enable it now**, ticked by default. That adds the collection to the `directories` list in the plugin settings and to the sidebar, so you can add items right away. Untick it to enable the collection later from the Collections page.

![The Create Podcasts dialog: the new blueprint as 19 added lines of YAML, and an Enable it now checkbox, ticked](builder-create-review.png)

## If the file changed on disk

The builder remembers a hash of the file it opened. If the file is different when you save, because someone edited it by hand or saved from another window, nothing is overwritten. Admin2 says the blueprint file changed and offers **Copy my YAML**, which puts your version on the clipboard so you lose nothing, and **Reload the file**, which discards your changes and starts again from what is on disk.

## From scripts

The same steps are available over the REST API, for super admins with the permission to write the plugin config, and only when `GET /flex-objects` lists `builder` in `meta.features`:

[div class="table-keycol"]

| Request | What it does |
| :--- | :--- |
| `GET /flex-objects/builder/palette` | The field kinds with the settings each one edits, and the collections a relation may point at. |
| `GET /flex-objects/{type}/builder` | The collection as a model, its YAML, the hash of the file, whether it can be edited and why not. |
| `POST /flex-objects/builder/preview` | Send `{ "type", "model", "new" }`. Returns the old and new YAML and the doctor's findings and warnings, and writes nothing. |
| `PUT /flex-objects/{type}/builder` | Send `{ "model", "hash" }`. Saves the collection. |
| `POST /flex-objects/builder` | Send `{ "model", "enable" }`. Creates a collection. |

[/div]

Refusals are problem responses with a `code`: `flex_builder_locked` (the blueprint can't be edited, with the `reason`), `flex_builder_changed` (the file changed since the hash was taken), `flex_builder_invalid` (the model has problems, with the doctor's findings), `flex_builder_exists` (a collection with that type exists already), `flex_builder_not_found` and `flex_builder_write` (the file couldn't be written).

There are no builder tools in the MCP manifest. Creating and changing collections is left to people.
