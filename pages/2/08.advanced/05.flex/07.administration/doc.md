---
title: Managing Flex in Admin2
taxonomy:
    category: docs
process:
    twig: false
---

# Managing Flex in Admin2

The **[Flex Objects](/2/advanced/flex)** plugin gives every Flex directory a full management UI inside **Admin2**, which talks to the **[API Plugin](/2/api)**. You get a Collections overview, a sidebar entry with a live count, a list with search, filters, sorting, bulk actions and export, and an editor built from the blueprint, with pickers for relations and panels showing what points at each object. None of it requires you to write UI code: you write a blueprint, enable it, and Admin2 builds the screens.

Everything on this page needs Flex Objects 2.0.0 and Admin2 2.2.32 or later.

> [!NOTE]
> The classic Vue admin for Flex was removed in flex-objects **1.4.2**. Flex Objects is Admin2 only now, so if you are coming from an older Grav install some of the screens described here will look different from what you remember.

## The Collections page

**Collections** in the sidebar opens an overview of every directory you can use: its icon, title and description, how many objects it holds and when one last changed. Click a card to open the directory.

![The Admin2 Collections page: a card for each enabled directory with its icon, description, number of items and last update, and an Available section with an Enable button for the Contacts blueprint](collections-overview.png)

Below the cards, **Available** lists the blueprints that are installed but not switched on yet: your own files in `user/blueprints/flex-objects/`, and those shipped by plugins and themes. **Enable** adds the blueprint to the `directories` list in `user/config/plugins/flex-objects.yaml`, which activates it everywhere: Admin2, the REST API, the `[flex-objects]` shortcode and frontend pages.

Collections is shown to anyone who may list at least one directory or save the plugin's settings. Only people allowed to save the plugin settings see **Available**.

> [!NOTE]
> **New collection** and **Edit fields** open the Collection Builder, for super admins who may change the plugin settings. See [Collection Builder](/2/advanced/flex/collection-builder).

You can still enable directories the older way too: **Plugins** > **Flex Objects** has a **Directories** field listing every directory Grav has detected.

![The Flex Objects plugin settings, with Contacts toggled on in the Directories field](enable-directory.png)

## The sidebar entry

Each enabled directory gets its own entry in the Admin2 sidebar, with a **count badge** that updates as objects are added and deleted. Clicking it opens the directory's list.

A short-form blueprint gets its entry from the top-level `title` and `icon`. To change the order or the title, add a `menu.list` block; anything you leave out is filled in:

[codesh=yaml]
config:
  admin:
    menu:
      list:
        title: Contacts
        icon: fa-address-book
        priority: 5
[/codesh]

- **title** and **icon** name the sidebar entry.
- **priority** orders the entry against the other sidebar items. Higher priority floats it up.

> [!WARNING]
> Adding a `config.admin` block to a short-form blueprint turns off its generated `flex.<type>` permission group. Add a `permissions` block in the same place, or keep `config.admin` out and stick to field hints. See [Permissions](/2/advanced/flex/custom-types/blueprint-reference#permissions).

### Hiding a directory from the sidebar

Sometimes a plugin already registers its own Admin2 sidebar item for a directory and does not want the generic one next to it. Set `hidden_in_admin_next` on the menu entry:

[codesh=yaml]
config:
  admin:
    menu:
      list:
        title: Contacts
        hidden_in_admin_next: true
[/codesh]

The directory stays fully enabled (the API, shortcode, and frontend all keep working), it just no longer adds its own row to the sidebar. A directory is also left out of the sidebar for anyone who lacks `list` permission for it, or when `config.admin.disabled` is set.

### Directories with dedicated pages

Three built in types are Flex directories under the hood but do **not** use the generic Flex UI, because they have their own Admin2 screens:

- **Pages**
- **User Accounts**
- **User Groups**

## The list

Clicking a directory opens its list: a paginated table of its objects. The columns come from the fields' `list` hints (or `config.admin.list.fields` in a full blueprint).

![The Team list in Admin2, filtered by Department and Office with the filters shown as chips above the table, and sorted by name](team-list-filtered.png)

- **Search** looks in the directory's search fields as you type.
- **Filters**: the filter bar offers every field the blueprint allows, with a control that fits the field: yes or no for toggles, a list of choices for selects, a from and to range for dates and numbers, "contains" for text, and a picker for relations. Each active filter shows as a chip you can remove.
- **Sort**: click a column heading to sort by it, and again to reverse the order.
- **The URL keeps it all**. Search, filters, sort and page are part of the address, so a filtered list can be bookmarked, shared or linked to: `/admin/flex-objects/team?filters[department][in]=engineering,design&sort=name`.
- **Columns**: the column chooser shows, hides and reorders columns. Your choice is remembered for you and that directory, and **Reset** goes back to the blueprint's columns.
- **Toggles** in a row, such as Published, can be switched straight from the list.
- **Add** opens the editor with an empty form.

### Bulk actions

Tick rows (or the heading checkbox for the whole page) and a bar appears with:

- **Set**: give every selected object the same value for a yes/no or single-choice field, such as publishing them all or moving them to another department.
- **Delete**: delete them all, with the same relation checks as a single delete. On a directory with a [trash](/2/advanced/flex/trash), they all go to it.

Bulk actions go through the API's batch endpoint, which handles up to 500 objects at a time and reports any it couldn't change.

### Export

When the blueprint has `export: true` (or a `config.admin.export` block), the list has an **Export** button offering **CSV**, **JSON** and **YAML**. It exports exactly what the list shows: the current search, filters and sort, across all pages. With rows ticked, it exports just those. Password and 2FA fields, and fields hidden with `security@`, are never exported.

### Image columns

A column for an image field shows a thumbnail instead of the stored file data. This works for any field of type `file`, `avatar`, `pagemedia`, `filepicker` or `pagemediaselect`, with no extra setting: add the field to `list.fields` like any other column.

![A Photos list view: each row shows a small thumbnail in the Photo column, a title, a photographer, and a Gallery column with its first image followed by a +1 or +2 count, while a row with a PDF attachment shows the file name and a row without a photo leaves the cell empty](photos-list.png)

[codesh=yaml]
config:
  admin:
    list:
      fields:
        photo:
          width: 8
        title:
          link: edit
        gallery:
        attachment:
[/codesh]

Each cell shows the field's first image. When the field holds more than one file, a `+N` count follows the thumbnail, so a gallery of three shows one image and `+2`. A field with no images in it, such as a PDF attachment, shows the name of its first file, and an empty field leaves the cell blank.

Thumbnails are small copies made by the API plugin, so a list of large photos stays quick to load. The column works the same whichever `destination` the field uses: the object's own folder (`self@`) or a shared one such as `user://data/photo-docs`.

> [!NOTE]
> SVG files kept under `user/data` show their file name rather than a thumbnail. The web server doesn't serve SVGs from `user/data`, because an SVG can carry scripts.

Image columns need Admin2 2.2.28 and Flex Objects 1.4.21 or later.

### Nested detail rows

If a directory defines `config.admin.list.detail`, each row can expand to reveal related objects from another directory inline, a lightweight master detail view. This is handy when one object owns a set of children (say a company and its contacts) and you want to see them without leaving the list.

[codesh=yaml]
config:
  admin:
    list:
      detail:
        enabled: true
        label: Contacts
        icon: fa-address-book
        relation:
          type: contacts
          local_key: id
          foreign_key: company_id
        actions: true
[/codesh]

The `relation` block ties the parent object to the related directory by key. When `actions` is enabled, the nested rows can offer Edit and Delete too, but only if the current user has `update` / `delete` permission on the related directory and that directory has an Admin2 edit route. The nested columns default to the related directory's own list fields; you can override them under `detail.fields`.

## The object editor

Selecting a row (or clicking **Add**) opens the **object editor**. The form is built from the blueprint's `form` section, and the heading comes from its `label` template.

![The Team editor in Admin2, with the person's name as the heading and fields for Published, Name, Role, Department, Email, Office, Start date, Pronouns and Short bio](/2/advanced/flex/examples/team-directory/team-edit.png)

- **Tabs and sections** in the blueprint become tabs and sections in the form.
- **Fields**: every standard Grav [form field](/2/forms/blueprints/fields-available) is available.
- **Media uploads**: directories that store each object in its own folder (**FolderStorage**) support per object media, so file and image fields upload straight into the object's folder. Files added while creating a new object wait in a private draft and move into the object's folder when it is first saved. Directories kept in one file (**SimpleStorage**) have no per object media.

**Save** writes the object; **Delete** removes it after a confirmation. If the directory has a [trash](/2/advanced/flex/trash), the object goes there instead, the confirmation says so, and an **Undo** button appears for a few seconds. The list's **Trash** button opens the page for restoring it later.

> [!NOTE]
> Every edit here goes through the REST API. If you want to script the same create, update, and delete operations, the endpoints are documented at **[Flex Objects API](/2/api/endpoints/flex-objects)**.

## Relations in Admin2

For directories with [relation fields](/2/advanced/flex/relations), Admin2 adds:

- a searchable **picker** for each relation field, with reorderable chips for `multiple` relations;
- **names instead of keys** in list columns and filter chips;
- a **panel** under the edit form for each relation pointing at this directory, listing those objects with an **Add** button that starts a new one already linked;
- **delete dialogs** that say, before anything happens, what would block the delete, what would be cleared and what else would be deleted.

![An Admin2 dialog titled Can't delete Ursula K. Le Guin, explaining that other items point to it and listing Books: 3 items](/2/advanced/flex/relations/author-delete-blocked.png)

## Problems with a blueprint

Super admins see the [doctor's](/2/advanced/flex/troubleshooting) findings for a directory at the top of its list: a list column naming a field that doesn't exist, a relation to a directory that isn't enabled, a reverse name clash. Run `bin/plugin flex-objects doctor <type>` for the same report on the command line.

## Where caching settings live

In older Flex, each directory had its own **Configuration** view inside the admin for editing directory wide settings like index, object, and render caching. That per directory Configuration screen has been **removed** from Admin2.

Those settings now live on the **settings page of the plugin that owns the directory**. For directories bundled with the Flex Objects plugin, that means **Plugins** > **Flex Objects**. For a directory shipped by another plugin, open that plugin's own settings page. Caching behavior for a directory is still defined the same way in the blueprint (`config.data.*` and the caching options), you just adjust the exposed settings from the owning plugin rather than from a Configuration tab on the directory itself.

If a rendered template produces dynamic content that should never be render cached, you can still disable render caching from within the Twig template on a per block basis.

## Where to go next

- **[Creating a Custom Type](/2/advanced/flex/custom-types)**: write a blueprint, short form first.
- **[Relations](/2/advanced/flex/relations)**: pickers, panels and delete rules.
- **[Trash](/2/advanced/flex/trash)**: restore deleted objects.
- **[Collection Builder](/2/advanced/flex/collection-builder)**: create and edit collections without YAML.
- **[Flex Permissions](/2/advanced/flex/custom-types/blueprint-reference#permissions)**: grant editors access to a directory.
- **[Flex Objects API](/2/api/endpoints/flex-objects)**: manage objects over REST.
