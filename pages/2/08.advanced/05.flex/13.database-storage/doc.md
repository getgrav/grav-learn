---
title: Database Storage
taxonomy:
    category: docs
process:
    twig: false
---

# Database Storage

By default a directory keeps its objects in files: one JSON file for the whole directory, or a file or folder per object. That is simple, easy to back up and fast for hundreds or a few thousand objects. When a directory grows into the tens of thousands, it can keep its objects in a database instead: SQLite with no setup, or MySQL, MariaDB or PostgreSQL. Lists, filters, search, sorting and counts are then answered by the database, and only the objects on the page you are looking at are loaded.

Everything else stays the same. The blueprint, the edit forms, permissions, the REST API, Twig templates, PHP classes, relations and the trash all work as they did on files, and each object's media stays on disk. Database storage is opt-in for each directory, and a directory that doesn't ask for it behaves exactly as before.

Database storage needs **Grav 2.2.43** or later, **Flex Objects 2.0.0** or later, **PHP 8.3** or later and the PDO driver of the engine you use: `pdo_sqlite`, `pdo_mysql` or `pdo_pgsql`. MySQL 8 or later, MariaDB 10.6 or later and PostgreSQL 14 or later are supported.

## When to use it

Stay on files while the directory is small. Move to a database when lists in Admin2 or on the site start to feel slow.

- **Size.** With file storage, Flex keeps an index of every object in memory and answers a filtered list by working through it. That is quick for a few thousand objects, and [index fields](/2/advanced/flex/relations#index-fields) keep it quick for longer. The doctor adds an info note once a directory on files holds more than 5,000 objects. On SQLite, a directory of 100,000 objects serves a filtered, searched and sorted page of a list in about 80 ms, and a count in about 7 ms.
- **Query speed.** A list in Admin2, an export, the `/related` and `/references` API routes, `referencedBy()` in Twig and the check Grav runs before a delete all ask the database for the keys they need, instead of loading the whole index first.
- **More than one web server.** A database directory keeps its index only for the length of the request, since another server may have written rows since. Use MySQL, MariaDB or PostgreSQL when several servers share the data. SQLite is a single file and suits one server.

Don't use it for small directories that you edit as files, commit to git or move between sites by copying a folder. A JSON file is easier to read and diff than rows in a database.

> [!NOTE]
> Accounts, groups and pages keep their own storage and can't use a database. A directory whose index class loads its own entries can't either. The doctor says so.

## Turning it on for a directory

One line in the blueprint switches a directory over:

[codesh=yaml]
# user/blueprints/flex-objects/books.yaml
title: Books
storage: database
form:
  fields:
    title:  { type: text, list: link, search: true }
    author: { type: relation, to: authors, list: true }
    year:   { type: number, index: true, list: true }
[/codesh]

For a directory whose blueprint you don't own, such as one from a plugin, say so in the site's settings for it instead:

[codesh=yaml]
# user/config/flex/contacts.yaml
data:
  storage: database
[/codesh]

If the storage type is misspelled, or flex-objects 2.0 isn't enabled to register `database`, the directory falls back to the default file storage (`user-data://flex-objects/<type>.json`) instead of failing, logs a warning, and the doctor reports it. The built-in accounts, groups and pages directories have no safe default, so for them an unknown type is an error.

The site settings win over the blueprint. A full blueprint that spells out its own `config.data.storage` also wins over the short `storage: database` line, so for those use the site settings or the [full form](/2/advanced/flex/custom-types/blueprint-reference#storage). The long form takes options:

[codesh=yaml]
data:
  storage:
    type: database
    options:
      media_folder: 'user-data://somewhere'   # where the media folders go
      reindex_seconds: 2                      # how long one request may rebuild new fields, 0 leaves it to the command
[/codesh]

> [!WARNING]
> Changing this line on a directory that already has objects does not move them. The directory would open its new, empty storage and its objects would look gone. Move the data with [`migrate-storage`](#moving-data), which copies it, checks the copy and switches the line for you.

A directory that has no objects yet needs nothing else.

## The connection

All database directories share one connection, set in the plugin settings. Open **Plugins** > **Flex Objects** in Admin2 and use the **Database** section, or edit `user/config/plugins/flex-objects.yaml`:

[codesh=yaml]
database:
  type: mysql             # sqlite (the default), mysql or pgsql
  prefix: shop_           # lower case letters, digits and underscores, ending in an underscore
  auto_migrate: sqlite    # sqlite, auto or manual
  mysql:
    host: localhost
    port: 3306
    dbname: shop
    username: shop
    password: 'secret'
[/codesh]

The connection is opened only when a database directory is first used, so a site without one never touches a database.

[div class="table-keycol"]

| Setting | Default | What it does |
| :--- | :--- | :--- |
| `type` | `sqlite` | The engine: `sqlite`, `mysql` (MySQL or MariaDB) or `pgsql`. |
| `sqlite.path` | `user-data://flex-objects/flex.sqlite` | Where the SQLite file lives. |
| `mysql`, `pgsql` | | `host`, `port`, `dbname`, `username` and `password` for the engine. PostgreSQL also takes `sslmode` (default `prefer`). |
| `prefix` | `flex_` | Put in front of the table names. Lower case letters, digits and underscores, starting with a letter and ending with an underscore, at most 17 characters. Two Grav sites can share one database when their prefixes differ. |
| `connection` | none | The name of a connection of the Database plugin, used instead of the `mysql` or `pgsql` block. `type` then says which engine it is. |
| `persistent` | `false` | Keep a MySQL or PostgreSQL connection open between requests. |
| `auto_migrate` | `sqlite` | When the plugin creates or upgrades its own tables on a request. `sqlite` does it on SQLite only, `auto` on any engine, `manual` never. |

[/div]

Passwords are never returned by the API's settings endpoints, and connection errors that Flex shows or logs leave out the user name and password.

Flex creates five tables, `<prefix>objects` and `<prefix>values` for the data plus `<prefix>migrations`, `<prefix>locks` and `<prefix>kv` for its own bookkeeping. On SQLite it creates them itself on the first request. On MySQL, MariaDB and PostgreSQL it waits for you:

[codesh=bash]
$ bin/plugin flex-objects db status
$ bin/plugin flex-objects db migrate
[/codesh]

`db status` shows the engine, the target without the user name or password, whether each table exists and the schema steps that are still pending. `db migrate` applies pending steps whatever `auto_migrate` says. With `auto_migrate: auto` any engine sets itself up on the first request, and `manual` leaves the schema to `db migrate` alone. Until the tables exist on a server engine, a database directory fails with "the flex-objects database tables are not installed; run bin/plugin flex-objects db migrate".

## How objects are stored

Each object is one row of `<prefix>objects`, holding its data as JSON with every value keeping its type, its created and updated times and its key. Next to it, `<prefix>values` holds one row for each value a list can use: the fields that are searched, shown as list columns, filtered, related or marked `index: true`. These rows are worked out in PHP with the same rules the file-based lists use, so a filter or a sort gives the same objects in the same order on either storage. Passwords, 2FA secrets and other credential fields are never written there.

An object's media does not go into the database. It lives in `user/data/flex-objects/.media/<type>/<key>/` unless the storage option `media_folder` says otherwise, so `file` fields work as they do on folder storage. Move that folder along with the database when you move a site to another server, and include it in your backups.

## What the database answers

[div class="table-keycol"]

| Operation | Answered by |
| :--- | :--- |
| A list in Admin2 or the API, with filters, search, sort and paging, and its total | The database, when every condition, the search and the sort can be answered exactly. |
| Export of the current view | The database, on the same terms. |
| `/related/{name}` in both directions | The database, on the same terms. |
| `/references`, the check before a delete, and `referencedBy()` in Twig and PHP | The database, always, since relation fields are query fields. |
| One object, a list of keys, `include=` and the related labels | Loaded by key. The whole index is not read. |
| The count of a directory and its last change, in the sidebar, the Collections page and `/count` | The database. |
| `collection.filterBy()`, `orderBy()` and `search()` in Twig | In memory, on the directory's index, as before. |

[/div]

When the database can't answer part of a request exactly, Flex doesn't approximate. It lets the database narrow the objects with the conditions it can answer, then finishes the rest the way file storage does. The result is the same, only slower. That happens for a case-sensitive search, a sort by a multiple relation, a sort by `created_timestamp` or `updated_timestamp`, and a filter or sort on a field whose stored values are still being filled in (see the next section).

Filters, search, sort and paging return the same objects in the same order as on files, with the same field and permission checks before anything reaches the database. A few rare values differ, such as how `ſ` (long s) matches in text search or how integers beyond 2^53 sort. The [plugin README](https://github.com/getgrav/grav-plugin-flex-objects#lists-on-database-storage) lists each known difference.

## When you change the blueprint

Adding or removing a field that is listed, searched, filtered, related or marked `index: true` changes which values the database keeps. The stored values follow. New fields are filled in by the next requests, a couple of seconds each, or all at once with:

[codesh=bash]
$ bin/plugin flex-objects db reindex          # every database directory
$ bin/plugin flex-objects db reindex books    # one directory
$ bin/plugin flex-objects db reindex books --full
[/codesh]

Until a field is complete it isn't used, so a filter or sort on it is answered the slower way and still gives the right result. `--full` rebuilds the values of every object, which you need after changing the site's time zone, since dates without a zone are read when an object is saved.

`db status` also lists each database directory with its object count, its query fields, its index fields and the fields still being rebuilt.

## Translations

A directory with [translatable fields](/2/advanced/flex/multilingual) keeps those values once per language. For each translatable field that is listed, searched, filtered or related, `<prefix>values` holds the source language's rows and one more set of rows for every other language, with the fallback already applied, so a French list is complete even where an item has no French title yet. Searching, filtering and sorting on `/fr` then run in the database on the French values. The full translations stay in the object's own JSON, under `_translations`.

Flex Objects 2.1.0 added a `lang` column to the `values` table, and the schema step `0002_flex_values_lang` rebuilds that table. It touches no object, because the table only holds copies made for queries. Until the values are written again, queries are answered the slower way and give the right result. The next requests fill them in, or you can run `bin/plugin flex-objects db reindex` to do it at once. On SQLite the step runs by itself. On MySQL, MariaDB and PostgreSQL run `bin/plugin flex-objects db migrate` first, unless `auto_migrate` is `auto`.

The values follow the site's languages. Adding a language, changing a fallback or marking another field translatable rebuilds only the values that depend on it. The `untranslated` filter of the lists and the REST API is answered from an extra value that records the languages an object is complete in.

## The doctor

`bin/plugin flex-objects doctor` checks database directories without opening a database for directories that don't use one. It never prints the user name or password.

[codesh=bash]
$ bin/plugin flex-objects doctor books

✔ books
       info The data books had before its move to database storage is still at user/data/flex-objects/books.
            It was not deleted. Remove it once the site looks right.
[/codesh]

[div class="table-keycol"]

| Level | Finding |
| :--- | :--- |
| error | A storage type was asked for that nothing registers (a typo such as `databse`, or `database` while the flex-objects plugin 2.0 isn't enabled), so the directory uses the default file storage, `user-data://flex-objects/<type>.json`. Fix the name, or enable flex-objects 2.0. |
| error | The `database` settings are wrong: an unknown `type` or `auto_migrate`, or an invalid `prefix`. |
| error | The PDO driver for the engine isn't installed (`pdo_sqlite`, `pdo_mysql` or `pdo_pgsql`). |
| error | The connection fails, or the schema has pending steps that `auto_migrate` won't apply. Run `db migrate`. |
| error | Database storage on accounts, groups or pages, or on a directory with an index class that loads its own entries, or a type longer than 64 characters. |
| warning | The query values are being rebuilt after a blueprint change. Until they finish, filters and sorts on those fields read every object. |
| warning | `data.ordering` sorts by a field that is not an index field, so every full index load reads every object. Add `index: true` to the field. |
| warning | Writes are frozen by a [move that hasn't finished](#if-a-move-stops). |
| info | A custom object class is used on database storage, so filters and sorts use the stored values, not what `getFormValue()` returns. |
| info | The data from a finished move is still in its old place. |
| info | A directory on files holds more than 5,000 objects. |

[/div]

## Moving data

`migrate-storage` moves a directory between file storage and database storage, in either direction, and checks the copy before anything changes. On SQLite the command sets the schema up itself under the default `auto_migrate: sqlite`. On MySQL or PostgreSQL, install it first with `bin/plugin flex-objects db migrate` (it does nothing when the schema is current). Then start with a dry run:

[codesh=bash]
$ bin/plugin flex-objects migrate-storage books --to=database --dry-run
[/codesh]

The dry run writes nothing. It lists the object count, the media size, whatever is already in the target, keys the target can't take (a `/`, `..` or a leading dot, or more than 191 bytes for a database) and objects that can't be read. When it finds nothing in the way, move for real:

[codesh=bash]
$ bin/plugin flex-objects migrate-storage books --to=database --switch
[/codesh]

A run goes through four steps:

1. **Freeze.** While the copy runs, the directory can't be changed. Saves and deletes are refused, and the API answers `503` with the code `flex_storage_migrating` and `Retry-After: 60`. Reading still works.
2. **Copy.** Objects are copied in sorted batches under the same keys, with their created and updated times and their media folders. `--batch=200` sets how many objects go in one step.
3. **Check.** Every object on both sides is compared by a hash of its row, its index values and its media files (`--quick` compares media by size only). Any difference stops the run with a table of the first 20, leaves the directory frozen and switches nothing.
4. **Switch**, only with `--switch` and only after a clean check. Moving to a database sets `data.storage: database` in `user/config/flex/<type>.yaml`, keeps the other keys, saves the old file as `<type>.yaml.bak` and clears the cache. Moving to files removes that key, or sets the storage you chose, the same way. When the blueprint itself names its storage as a map, the command prints the line to change by hand instead.

Without `--switch` the copy is made and checked, the freeze is lifted and the directory goes on using its old storage. Run the command again with `--switch` to finish. If objects changed in between, the target no longer matches and the command asks for `--prune`, which replaces its rows with the current ones.

### Moving back to files

[codesh=bash]
$ bin/plugin flex-objects migrate-storage books --to=files --switch
[/codesh]

The objects are written to the storage the blueprint names. Without one, they go to a folder per object in `user/data/flex-objects/<type>/` when any object has media, or else to the single file `user/data/flex-objects/<type>.json`. `--path` picks another stream or folder: a name ending in `.json` or `.yaml` makes one file for all objects, and anything else a folder per object.

### What happens to the old data

Nothing is deleted. The command ends by telling you where the old data is, and the doctor keeps an info note about it. Remove it yourself once the site looks right: the old folder or file after a move to a database, or the rows in `<prefix>objects` after a move back to files.

A target that already holds objects the source doesn't have, or objects that differ, is refused unless you pass `--prune`, which removes the first and replaces the second. That is what you meet when you move a directory back to a database after earlier moving it to files and leaving the rows behind. Check that it is the right target first.

### If a move stops

A run that stops, from a crash or Ctrl-C, leaves the directory read-only. Run the same command again: it carries on after the last key it copied, and `--restart` starts over. If you don't want to run it again, remove the lock:

[codesh=bash]
$ bin/plugin flex-objects migrate-storage books --unlock
[/codesh]

The doctor warns about a lock that is still in place and, once it is over an hour old, suggests `--unlock`.

The command exits with 0 when it is done, 1 when the check found differences or the move failed, and 2 when it refused before writing anything: bad arguments, another run holding the lock, or a target that isn't empty. The trash needs no move. It keeps its own copy of each deleted object, whatever storage the directory uses.

## Limits

- Accounts, groups and pages keep their own storage.
- A flex type can have at most 64 characters, and an object key at most 191 bytes.
- Each object is written in its own transaction. A delete that cascades to other objects is several writes, as it is on files.
- Values are read from the stored data, not from a custom object class's `getFormValue()`.

## For developers

Twig and PHP read the objects as always, for example `grav.get('flex').collection('books')`, and a custom object or collection class works on database storage as it does on files. A storage that can answer queries itself implements `Grav\Framework\Flex\Interfaces\FlexQueryableStorageInterface`, whose `query()` returns the matching keys or `null` for anything it can't answer exactly, so the caller falls back to the in-memory path. The database storage is one implementation of it. See [Extending Flex in PHP](/2/advanced/flex/php-and-events).
