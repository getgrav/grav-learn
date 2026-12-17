---
title: Troubleshooting & FAQ
taxonomy:
    category: docs
process:
    twig: false
---

When a Flex directory misbehaves, the cause is almost always one of a handful of usual suspects: a directory that was never enabled, a permission nobody was granted, a relation that points somewhere it can't, a storage strategy that cannot hold media, or a cache that needs clearing. This page is a symptom-cause-fix reference. Run the doctor first, then find the heading that matches what you are seeing and work through the checks in order.

> [!TIP]
> Most Flex problems clear up after a `bin/grav clear`. If something looks wrong right after you edit a blueprint or config, run the cache clear first, then re-check before you go any deeper.

### Run the doctor first

The flex-objects plugin ships a doctor that checks every directory for the mistakes that otherwise fail silently or with a vague error. Give it a type to check only that directory:

[codesh=bash]
bin/plugin flex-objects doctor
bin/plugin flex-objects doctor books
[/codesh]

Each finding is an **error** (the directory can't work as written), a **warning** (it works, but probably not as you meant), or an **info** note (normal on many sites, and not counted). The command exits with status `1` when it finds an error, or when the type you name is not enabled and not listed in the plugin's directories, so you can run it in a deploy script. Here is a books blueprint with two mistakes in it:

[codesh=bash]
$ bin/plugin flex-objects doctor books

Flex Objects Doctor
===================

● books
     error  Relation field `publisher` points at `publishers`, which is not an enabled directory.
            Fix `to:`, or enable the `publishers` directory in the Flex Objects settings.
     error  Relation fields `author`, `translator` all point at `authors` and would share the reverse name `books`.
            Give each one its own `inverse:` name, or `inverse: false` to hide one.
       info No user group is granted `flex.books`, so only super admins can use this directory.
            Grant `flex.books.list` (and the other actions you need) to a group in Admin2.

 [ERROR] 1 directories, 2 errors, 0 warnings
[/codesh]

The info note in that output is the one you see most: no user group has been granted any of the directory's permission prefixes, so only super admins can use it. On a site with a single super admin that is fine. It is not shown for pages, accounts and groups, which have their own Admin2 screens.

The doctor checks:

- **Blueprint files.** A blueprint listed in the plugin's directories that is missing, can't be read, has a YAML error, or is empty or not a YAML map. A directory whose blueprint fails to load, with the error.
- **Storage.** A storage class that doesn't exist or isn't a Flex storage class, storage that can't be opened, and a storage folder the web server can't write to.
- **Database storage.** For directories on [database storage](/2/advanced/flex/database-storage#the-doctor): a storage type that isn't registered (the directory then falls back to the default file storage), wrong `database` settings, a missing PDO driver, a connection that fails, pending schema steps that `auto_migrate` won't apply, query values still being rebuilt, a `data.ordering` field that isn't an index field, and an info note for a directory with its own object class or more than 5,000 objects still on files.
- **Trash.** `trash` set on accounts, groups or pages (an error), and an info note with the number of entries and the age of the oldest.
- **Translations.** A [translatable](/2/advanced/flex/multilingual#the-doctor) field that can't be (an error), a `translate.source` that isn't one of the site's languages (a warning), and info notes for a site with one language, for object classes that can't be translated, for translated values nothing reads any more (with the `translations prune` command to remove them), and for two types whose label keys collide.
- **Moves.** A warning while writes are frozen by a [storage move](/2/advanced/flex/database-storage#moving-data) that hasn't finished, and an info note about the old data left behind after one that has.
- **Reserved names.** A directory type named like a word the API and Admin2 use in their own routes (`blueprints`, `builder`, `config`, `drafts`, `new`, `trash`), whose endpoints and screens can't all be reached. Rename the blueprint file, for example to `my-trash`.
- **Names.** A list column (`admin.list.fields`) or search field (`data.search.fields`) that isn't a field of the blueprint, for directories using the generic object class. The old `admin.views.list` spelling.
- **Permissions.** Permission prefixes that no user group is granted (the info note above).
- **Relation fields.** A relation inside a `list` or `array` field, a relation to `pages`, and a relation whose `to:` names a directory that is not enabled.
- **Reverse names.** Two or more relation fields of one directory pointing at the same target without their own `inverse:`, two relations claiming the same reverse name, and a reverse name that is also a relation field of the target.
- **Sorting by a relation.** A default order or an `admin.list.detail` sort that names a relation holding several keys, so the list keeps its storage order.
- **Deletes.** `on_delete: cascade` on a relation of user accounts (it would delete accounts), `nullify` on a required single relation (it would leave objects that don't validate), a cascade that loops back to the directory through others, and two directories that `restrict` each other's deletes.
- **Index fields.** An index field named like a key every index entry already has (`key`, `storage_key`, `storage_timestamp`, `flex_key`), `index: true` on a field type that can't be indexed well (lists, files, editors, text areas, passwords), and storage that can't keep index fields or sets `indexed: false`.
- **Missing objects.** Keys stored in relation fields whose objects no longer exist (the first five are listed).
- **Notes.** An account `groups` field that a site blueprint redefines without the relation, and an `admin.list.detail` that lists the same objects a relation panel already shows.

Super admins see the same findings in Admin2: the Collections overview shows a badge with the error or warning count on each directory, and a directory's list page shows the findings in a box above the list.

### My directory does not appear in the Admin2 sidebar

A directory that is registered but invisible is usually one of these:

1. **The Flex Objects plugin is disabled.** Check Admin2 under Plugins that Flex Objects is enabled. Nothing renders without it.
2. **The directory is not toggled on.** A blueprint file sitting in `user/blueprints/flex-objects/` is not active until you enable it. Open **Collections** in Admin2 and click **Enable** on it under **Available**, or add it to the directories field under Plugins > Flex Objects (or create it with `bin/plugin flex-objects new <type> --enable`). This appends the blueprint path to the plugin config; without it the type is never registered.
3. **The current user lacks list permission.** The auto sidebar only lists directories the logged-in account is allowed to list. A non-super account needs `list` under the directory's permission prefix, for example `flex.contacts.list` for a short-form blueprint (see the permissions symptom below). If you are testing as an editor and the entry is missing for them but present for a super admin, this is the cause.
4. **The directory opted out of the sidebar.** A blueprint can set `admin.menu.list.hidden_in_admin_next: true` to keep itself out of the auto sidebar (for example, when a plugin provides its own custom navigation). If that flag is set, the directory is intentionally hidden.
5. **The cache is stale.** After enabling a directory or editing its blueprint, run `bin/grav clear` so the registered types are rebuilt.

### The REST API returns 403 for my custom directory

Every non-super-admin API caller needs `api.access`, and then the action (`list`, `read`, `create`, `update` or `delete`) on the directory. Which permission that is depends on the blueprint:

[div class="table-keycol"]

| Blueprint | Permission checked |
| :--- | :--- |
| A short-form blueprint (no `config.admin` and no `config.data.storage` block) | `flex.<type>.<action>`, from a `flex.<type>` group generated for the directory (`crudpl`: create, read, update, delete, publish and list). It is listed under **Flex Directories** in the Admin2 group and user permission editors. The generic `admin.flex-object.<action>` and `api.flex-object.<action>` grants also work, unless `flex.<type>.<action>` is explicitly denied. |
| A full blueprint (a `config.admin` or `config.data.storage` block) without `permissions` | The generic `admin.flex-object.<action>` or `api.flex-object.<action>`, shared by every directory like this. They are listed in the permission editors as **Flex Objects** and **Flex Objects API**. The old `admin.flex-objects` and `api.flex-objects` groups no longer exist. |
| `config.admin.permissions` declared | `<prefix>.<action>` for each declared prefix. Holding the action under any one of them is enough. |

[/div]

So the fix is to grant the right permission to the editor's group, usually in Admin2 under **Accounts > Groups**. For a short-form `contacts` directory, read-only access looks like this:

[codesh=yaml]
# user/config/groups.yaml
editors:
  access:
    api:
      access: true
    flex:
      contacts:
        list: true
        read: true
[/codesh]

Add `create`, `update`, and `delete` as the role requires. If the blueprint declares its own permissions (the contacts sample declares `admin.contacts` and `api.contacts`), grant those prefixes instead, for example `api.contacts.list`. If it has a `config.admin` block but no permissions, either grant `admin.flex-object.<action>` (which then reaches every directory like it), add a `permissions` block, or remove `config.admin` and let the short form generate a `flex.<type>` group. The doctor's info note tells you when no group holds any of a directory's prefixes.

> [!NOTE]
> Super admins always pass. Admin2 sessions carry `api.super` and classic accounts carry `admin.super`; either one grants full access to every directory. If a request works as a super admin but 403s for an editor, the missing piece is a per-directory grant, not a bug. Since flex-objects 1.4.3 (security fix GHSA-23vq-365v-qcmh) no directory is open to every API user by default; flex-objects 2.0 adds the generated `flex.<type>` group so short-form directories get permissions of their own.

See the [Blueprint Reference permissions section](/2/advanced/flex/custom-types/blueprint-reference#permissions) for the full permission block structure, and the [Flex Objects API docs](/2/api/endpoints/flex-objects) for how tokens and grants are checked per endpoint.

### Media upload fails, or my objects have no media

Not every storage strategy supports per-object media. The storage strategy is set in `config.data.storage`:

[div class="table-keycol"]

| Strategy | Per-object media? |
| :--- | :--- |
| `SimpleStorage` | No. All objects live in one file, with no per-object folder to hold uploads. |
| `FileStorage` | No dedicated media folder per object. One file per object in a shared folder. |
| `FolderStorage` | Yes. One folder per object, which is where uploaded media is stored. |

[/div]

If a media or file field will not accept uploads, or your objects never seem to have any media, you are almost certainly on `SimpleStorage`. Switch the directory to `FolderStorage` so each object gets its own folder:

[codesh=yaml]
config:
  data:
    storage:
      class: 'Grav\Framework\Flex\Storage\FolderStorage'
      options:
        folder: 'user-data://contacts'
[/codesh]

> [!CAUTION]
> Changing storage strategy does not migrate existing records for you. If you already have objects under `SimpleStorage`, plan a data conversion (see `bin/plugin flex-objects convert-data`) before switching, or you will end up with records the new strategy cannot read.

### My data is stale, or edits do not show up

Flex uses an index for fast listing and lookup, and that index is cached. When what you see lags behind the underlying files, run:

[codesh=bash]
bin/grav clear
[/codesh]

Two things to know:

- **Index caching.** The collection index is built once and cached. If you edit object files directly on disk (rather than through Admin2 or the API), the index will not notice until the cache is cleared or the source files change on disk.
- **The same-second-save caveat.** Flex detects changes partly by file modification time, which has one-second resolution. Two saves to the same object within the same second can look identical to the index, so the second change may not register until the next save or a cache clear. If you are scripting rapid successive writes to one object, space them out or clear the cache between them.

### Objects disappeared, or will not save, after I edited the blueprint

Editing a blueprint changes how objects are read and written, but it does not rewrite the files you already have. Two rules keep you out of trouble:

- **Keep old objects loadable and savable.** If you rename or remove fields, remember that existing files still contain the old keys. As long as the object can still be loaded and saved, those values are preserved on save even when they are no longer shown in the form. Avoid changes that make previously valid data unreadable.
- **Corrupt files get skipped.** When Flex builds its index, a file it cannot parse (invalid YAML/JSON/Markdown, a truncated write, a wrong extension for the configured formatter) is skipped rather than aborting the whole collection. That is why a single bad file makes one object "disappear" from the list while the rest load fine. Check the file that vanished for a syntax error, and confirm its format matches the directory's configured formatter (`Json`, `Yaml`, `Markdown`, `Serialize`, `Ini`, or `Csv`).

> [!TIP]
> If an object vanished right after a hand-edit, open its file and validate it. A stray tab, an unquoted colon, or a half-written save is the usual culprit, and fixing the file brings the object straight back after a cache clear.

### List columns are empty

The Admin2 list view renders the columns named in `config.admin.list.fields`. Empty columns almost always mean a name mismatch:

- **Every listed field must exist in `form.fields`.** A key under `admin.list.fields` that is not defined in the form has no value to render, so its column comes up blank. Check for typos and for fields you removed from the form but left in the list config.
- **Nested values need a dot path.** If the value lives inside a nested field (for example, an address group), reference it with its full dot path, such as `address.city`, not just `city`.

[codesh=yaml]
config:
  admin:
    list:
      fields:
        name:
          link: edit
        email: true
        address.city: true
[/codesh]

### Blueprint changes are not taking effect

If edits to a blueprint seem ignored, check these two things:

1. **Clear the cache.** Blueprints are compiled and cached. Run `bin/grav clear` after any blueprint edit.
2. **Confirm the file location.** A user-defined directory blueprint lives at `user/blueprints/flex-objects/<type>.yaml`. If the type is shipped by a plugin or theme, its blueprint lives inside that package, and a copy you placed elsewhere is not the one being loaded. Make sure you are editing the file that is actually registered in the plugin's directories config.

### Deleting an object fails with 409 `flex_restricted`

The message reads `<label> can't be deleted while other items point to it.` Another object points at this one through a relation field with `on_delete: restrict`, which is the default. Deleting an author who still has books is the classic case.

The 409 response lists each blocking relation in `blockers`: the directory and field pointing here, how many objects, and, when you may browse that directory, up to 10 of them by key and label. Admin2 checks this before it asks you to confirm, and shows the same list in a "Can't delete" dialog. Nothing has been written.

To delete it anyway, either point those objects somewhere else (or clear the field) first, or change the relation's `on_delete` in the source blueprint: `nullify` removes the key from the objects pointing here, and `cascade` deletes them along with this one. In PHP, the same refusal is a `FlexRestrictException` with the reason `restricted` (see [Extending Flex in PHP](/2/advanced/flex/php-and-events#deleting-objects-that-others-point-at)).

### Deleting fails with 409 `flex_delete_too_large`

One delete may update or delete at most 500 other objects through `nullify` and `cascade`. A delete that would change more is refused before anything is written, with `writes` giving the count it reached. A batch delete has the same limit for all of its keys together: the key that would go past 500, and every key after it, is refused with this code, while the keys before it are handled as usual.

Break the job into smaller steps: delete or reassign some of the objects that point here first, then delete this one. If a `cascade` chain is larger than you expected, check the relations pointing at the directory with `bin/plugin flex-objects doctor`.

### Deleting fails with 403 `flex_delete_forbidden`

The message reads `Deleting <label> also changes items you don't have permission to change.` You may delete this object, but the delete would also change objects in other directories, and you lack the permission for that: `update` on each directory where a key would be cleared (`nullify`), and `delete` on each directory it would cascade into. The response lists those directories under `directories`, with the action that is missing.

Two more cases end here: a delete that would change user accounts needs a super admin, and a relation field you can't see (one hidden by `security@`) is never cleared on your behalf. Grant the missing permissions, or have a super admin run the delete.

### Saving fails with 422 `Invalid input in "<Label>"`

A relation field holds a key that doesn't exist in the directory it points at. Every key of a relation field must be the key of an object in its `to:` directory (for a field with `multiple: true`, every key in the list). The label in quotes is the field's label, such as `Invalid input in "Author"`. The message never says which keys exist.

Pick the object with the Admin2 picker instead of typing the key, check for typos and case in keys set from code or imports, and check that the target object was not deleted or renamed. `bin/plugin flex-objects doctor` lists stored keys that already point at missing objects.

A related refusal is a 403 with `Changing '<field>' needs permission to list '<directory>'.`: changing a relation field over the API also needs `list` on the directory the field points at.

### The doctor says two relation fields would share a reverse name

Every relation can be followed backwards from its target under a reverse name, which defaults to the type of the directory holding the field: an author's `books` are the books whose `author` is that author. When two relation fields of one directory point at the same target (a book's `author` and `translator` both point at authors), both would be called `books`. The doctor reports an error, and until you fix it the two are named `books.author` and `books.translator`.

Give each field its own `inverse:` name, or `inverse: false` to hide one:

[codesh=yaml]
form:
  fields:
    author:
      type: relation
      to: authors
      inverse: books
    translator:
      type: relation
      to: authors
      on_delete: nullify
      inverse: translations
[/codesh]

The reverse names are what `referencedBy()` takes in Twig and PHP (`author.referencedBy('translations')`), and what the API's `/flex-objects/<type>/<key>/related/<name>` route takes to list the objects pointing at one.

### A relation points at a directory that is not enabled

The doctor reports `Relation field <field> points at <type>, which is not an enabled directory.` The `to:` value has a typo, or that directory's blueprint has not been enabled. Until it is fixed, any key is accepted on save (there is nothing to check it against), and `related()` returns nothing while the target directory is not registered. Fix `to:`, or enable the target directory under Plugins > Flex Objects, then run `bin/grav clear`.

The same goes the other way: only relations of enabled directories count. While a source directory is disabled, its relations don't block or clear anything when you delete an object in the target.

## Migrating a 1.7 Flex type to 2.0

If you are bringing a Flex directory across from Grav 1.7, most of the blueprint carries over unchanged. The work is in removing config that targeted the old classic (Vue) admin and making sure the right accounts can reach the directory. [Upgrading to Flex Objects 2](/2/advanced/flex/upgrading) covers the whole move; this is the short checklist:

- [ ] **Remove classic-only admin config.** The classic Vue admin was removed in flex-objects 1.4.2. Delete any config that only made sense there: custom `router` and `redirects` blocks tied to the old admin, VueTable list hints, and any custom `preview` view. Admin2 drives the list and edit UI from `config.admin` (`list.fields`, `list.options`, `edit`, `export`) instead.
- [ ] **Check how the directory is permissioned.** A blueprint that declares `config.admin.permissions` keeps working: a grant under any declared prefix authorizes the action, so accounts holding `admin.contacts.list` from 1.7 still pass. You can add an `api.<type>` prefix next to it for new grants. A blueprint with `config.admin` but no `permissions` is checked against the generic `admin.flex-object.<action>`. Or move the admin settings into field hints and drop `config.admin` altogether (the short form): the directory then gets its own `flex.<type>` group, and existing `admin.flex-object.<action>` grants keep working for it.
- [ ] **Verify the storage path.** Confirm `config.data.storage` still points at the right location, and that the strategy matches what you need (use `FolderStorage` if the type has media). Streams like `user-data://` should resolve to where your records actually live.
- [ ] **Run the doctor.** `bin/plugin flex-objects doctor <type>` catches missing files, unknown list or search fields, unwritable storage and permission prefixes nobody holds.
- [ ] **Retest media.** If the type has media or file fields, upload and remove a file through Admin2 after migration to confirm the storage folder is writable and per-object media works end to end.
- [ ] **Clear the cache and re-check both faces.** Run `bin/grav clear`, then confirm the directory appears in the Admin2 sidebar, lists its objects, and answers the REST API for both a super admin and a normal editor account.

> [!TIP]
> When in doubt about which permission actions to grant or how a specific endpoint checks them, cross-reference the [Blueprint Reference permissions section](/2/advanced/flex/custom-types/blueprint-reference#permissions) and the [Flex Objects API docs](/2/api/endpoints/flex-objects). Granting the directory's own permission prefix (or `flex.<type>` for a short-form blueprint) to the editor's group resolves the large majority of post-migration 403s.
