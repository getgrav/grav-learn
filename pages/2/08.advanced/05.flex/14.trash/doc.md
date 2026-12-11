---
title: Trash
taxonomy:
    category: docs
process:
    twig: false
---

# Trash

With the trash on, deleting an object doesn't remove it for good. Flex keeps a copy of the object and its media for a while, and you can bring it back from the trash in Admin2, over the REST API or from the command line. A delete that also deletes other objects through a [relation](/2/advanced/flex/relations#deletes) is kept as one unit, so a book comes back with its reviews and a genre comes back on the books that lost it.

The trash needs **Flex Objects 2.0.0** or later and, for the Admin2 screens, **Admin2 2.2.32** or later. It is opt-in for each directory. A directory without `trash` deletes for good, as before.

## Turning it on

Set `trash` at the top of the blueprint, or in `user/config/flex/<type>.yaml` to change a directory whose blueprint you don't own:

[codesh=yaml]
trash: true          # keep deleted objects for 30 days
trash: { days: 90 }  # keep them for 90 days
trash: { days: 0 }   # keep them until the trash is emptied by hand
[/codesh]

`trash: false`, or no `trash` at all, leaves it off. A site setting wins over the blueprint, so `trash: false` in `user/config/flex/<type>.yaml` turns it off for a directory whose blueprint says `trash: true`.

[codesh=yaml]
# user/blueprints/flex-objects/books.yaml
title: Books
label: '{{ object.title }}'
trash: true
form:
  fields:
    title:
      type: text
      list: link
      search: true
[/codesh]

Existing blueprints stay as they are, because turning the trash on silently would keep data people expect to be gone. Collections created in the [Collection Builder](/2/advanced/flex/collection-builder) or with `bin/plugin flex-objects new` start with `trash: true` in the YAML, where you can see it and remove it. Accounts, groups and pages never have a trash, and the doctor reports an error if you set one on them.

If you turn the trash off later, entries already in it stay until you purge them. The doctor notes how many there are.

## What a delete keeps

Before an object is deleted, Flex copies its stored data, and a copy of its media folder, to `user/data/flex-objects/.trash/<type>/<id>/`. This is the same for every storage type, so a directory on [database storage](/2/advanced/flex/database-storage) has a trash too, and moving a directory between files and a database doesn't touch it. If the trash copy can't be written, the delete doesn't happen.

A delete that [cascades](/2/advanced/flex/relations#deletes) is one batch. The batch keeps:

- **The object you deleted**, the batch root, and every object deleted with it through `on_delete: cascade`, each as its own entry.
- **The references the delete cleared.** With `on_delete: nullify`, deleting a genre removes it from the books that list it. The batch remembers which books lost which key.
- **A list of objects it couldn't keep.** A cascade can reach a directory that has no trash. Those objects are deleted for good, and the batch records them as lost, so a restore can say what it can't bring back.

The Library example turns the trash on in all four directories, so deleting a book keeps the book and its reviews, and deleting a genre keeps the genre and the books that lost it:

![The Admin2 delete dialog for The Hobbit: Move The Hobbit to the trash, with the note that it can be restored for 30 days, a line saying it also moves 2 items in Reviews to the trash, and buttons Move to trash, Cancel and Delete permanently](trash-delete-dialog.png)

## In Admin2

The list of a directory with a trash has a **Trash** button in its toolbar, with the number of entries, for anyone allowed to delete there. The delete dialogs say **Move to trash**, show what else moves with the object, and offer **Delete permanently** as a separate choice that skips the trash. After a delete, the message offers **Undo**, which restores that batch.

The trash page lists the entries, newest first, with a search box. Each row shows the item, when it was deleted, by whom, and how many other items were deleted with it.

![The Admin2 trash page of Books: three entries with their key, when they were deleted, who deleted them and how many other items went with them, and an open row menu offering View details, Restore all 3 and Delete permanently](trash-list.png)

Open a row to see what restoring would do:

![The side sheet of a trashed book: who deleted it and until when it is kept, the three items a restore brings back (the book and two reviews), the stored data, and buttons to delete permanently, restore only this item or restore all 3](trash-item.png)

- **Restoring brings back N items** lists the batch: the item itself and everything deleted with it.
- **References put back** lists the references the delete cleared that a restore will set again, such as "Genres gets back Humour" on the books that lost it.
- **Can't be brought back** lists objects that were deleted for good with it, because their directory has no trash.
- **Data** shows the stored values, with the fields you may see.

The sheet's buttons are **Restore** (or **Restore all 3** for a batch), **Restore only this item**, and **Delete permanently**. **Empty trash** in the page header deletes every entry of the directory for good. Deleting permanently and emptying ask for confirmation first.

After a restore, a dialog lists what came back:

![The dialog shown after restoring the genre Humour: 1 item restored, and 2 references put back, Guards! Guards! and Small Gods, each with their Genres field in Books](trash-restored.png)

## Restoring

Restoring writes each object back exactly as it was stored, through a normal save, so hooks and search indexes see it. It runs no validation, so an object comes back even if its blueprint has changed since. Its media is copied back.

- **The whole batch, or one item.** By default a restore brings back the whole batch, parents before the objects deleted with them: the root first, then the cascaded objects, then the re-links. Restoring **only this item** brings back one entry. That is refused when the entry belongs to an object that isn't there, for example a review whose book is still in the trash, so restore the whole batch instead.
- **Cleared references are put back where it is safe.** A single relation that is empty gets its key back. A multiple relation gets the keys it lost added again. A field that holds another value now is left alone, and so is a referring object that has been deleted since. Both are reported.
- **The restored object's own relations are kept as stored.** If one points at an object that no longer exists, the object still comes back and the relation is reported as dangling. The doctor also reports keys of objects that no longer exist.
- **It refuses when something is in the way.** If an object with the same key exists again, nothing is restored. Delete or rename the live one first.
- **A restore that stops partway reports what it brought back** and leaves the rest in the trash. Restoring again finishes the job. An entry only leaves the trash once its object, its media and the references it puts back are all written, so a media copy or a re-link that failed is listed and its entry stays.

## Purging and retention

**Delete permanently** removes an entry's whole batch for good, and **Empty trash** removes every entry of the directory. Entries of other directories that share a batch with them stay.

Entries older than the directory's `days` are purged automatically, a whole batch at a time once its newest entry is old enough. The sweep runs when the trash is listed or written to, at most once an hour for each directory, and daily by the `flex-objects-trash` job of the Grav scheduler. If you rely on the job, make sure the scheduler's cron entry is installed.

## From the command line

For sites without Admin2 and for scripts:

[codesh=bash]
$ bin/plugin flex-objects trash list books
$ bin/plugin flex-objects trash restore books <id>
$ bin/plugin flex-objects trash restore books <id> --scope=entry
$ bin/plugin flex-objects trash purge books <id>
$ bin/plugin flex-objects trash purge books --all
[/codesh]

The commands run with full permissions, as a super admin. `list` shows each entry's id, key, label, when it was deleted, by whom and its batch. `restore` prints what it restored, re-linked and skipped:

[codesh=bash]
$ bin/plugin flex-objects trash restore books 79d46ddd-223d-4ab6-8cd8-6ab226e3c1f4
  restored: books/kindred
  restored: reviews/kindred-marta
  restored: reviews/kindred-priya

 [OK] Restored 3 item(s).
[/codesh]

## Over the REST API

All routes are under `/api/v1/flex-objects/{type}/trash` and need the `delete` permission on the directory (reading one entry also needs `read`). API keys scoped to some permissions are limited by their scope as on every Flex route.

[div class="table-keycol"]

| Request | What it does |
| :--- | :--- |
| `GET /flex-objects/{type}/trash` | The entries, newest first, with `page`, `per_page` and a `search` over label and key. `meta.trash` has the retention in `days` and the number of entries in `count`. |
| `GET /flex-objects/{type}/trash/{id}` | One entry, with the stored object as `show` would give it to you, the other entries of its batch, the references the delete cleared (`nullified`) and the objects it couldn't keep (`lost`). |
| `POST /flex-objects/{type}/trash/{id}/restore` | Restore. Send `{"scope": "batch"}` (the default) or `{"scope": "entry"}`. |
| `DELETE /flex-objects/{type}/trash/{id}` | Delete the entry's whole batch for good. Answers `{"data": {"purged": 3}}`. |
| `DELETE /flex-objects/{type}/trash` | Empty the trash of the type. |

[/div]

A delete that put the object in the trash still answers `204`, with the id of the entry that restores it in the `X-Flex-Trash-Entry` header. In a [batch delete](/2/api/endpoints/flex-objects) each key that went to the trash has a `trash` value. A delete in a directory without a trash gives none, even when its cascade put objects of other directories in theirs. Add `?permanent=1` to a delete, or `"permanent": true` to a batch delete, to skip the trash for that request.

[codesh=bash]
curl -i -X DELETE -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/books/small-gods"
# HTTP/1.1 204 No Content
# X-Flex-Trash-Entry: 2701a017-5e28-4a0c-b657-c1760b70d7b1

curl -X POST -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/genres/trash/0e0c2c69-b344-4d96-ba10-492364ebb0e1/restore"
[/codesh]

[codesh=json]
{
  "data": {
    "restored": [{ "type": "genres", "key": "humour" }],
    "relinked": [
      { "type": "books", "key": "guards-guards", "relation": "genres" },
      { "type": "books", "key": "small-gods", "relation": "genres" }
    ],
    "skipped": [],
    "dangling": [],
    "lost": [],
    "failed": []
  }
}
[/codesh]

[div class="table-keycol"]

| Part | Meaning |
| :--- | :--- |
| `restored` | The objects that came back. |
| `relinked` | References that were put back, by referring object and relation field. |
| `skipped` | References left as they are, each with a `reason`: `changed` (the field holds another value now), `missing` (the object is gone) or `forbidden` (you may not change objects there). |
| `dangling` | Relations of restored objects that point at objects that no longer exist, with their `keys`. |
| `lost` | Objects the delete removed for good, because their directory has no trash. |
| `failed` | Media or re-links that couldn't be written. Their entry stays in the trash. Restore again to finish. |

[/div]

Refusals are problem responses with a `code`:

[div class="table-keycol"]

| Status and code | When |
| :--- | :--- |
| `409` `flex_trash_conflict` | An object with the same key exists again. The response lists them under `conflicts`, and nothing is restored. |
| `409` `flex_trash_dangling` | You restored one entry on its own, but the object it hangs from isn't there. The response lists it under `missing`. |
| `409` `flex_trash_unavailable` | The batch has objects of a directory that isn't enabled now. |
| `403` `flex_trash_forbidden` | You lack permission for a directory the restore or purge writes to. `types` lists them. |
| `500` `flex_trash_restore_failed` | The restore stopped partway. `restored` lists what is back. Restoring again finishes it. |
| `503` `flex_storage_migrating` | The directory is being [moved between storages](/2/advanced/flex/database-storage#moving-data). Try again in a minute. |

[/div]

## Permissions

- **Seeing the trash and its Trash button** needs `delete` on the directory, and reading one entry also needs `read`.
- **Restoring** needs `create` on every directory the restore writes to, which can be more than one when a batch crosses directories. Re-links need `update` on the directory of the referring object and permission to see the field. Without them that re-link is skipped as `forbidden`, and the rest goes ahead.
- **Deleting permanently** needs `delete` on every directory in the batch. **Emptying** needs `delete` on the directory.
- Entry details, labels and results only show what you may see: objects of directories you can't list, and fields you can't read, are left out or shown by key.
- **Super admins** may do everything. See [Permissions](/2/advanced/flex/troubleshooting#the-rest-api-returns-403-for-my-custom-directory) for how a directory's `delete` and `create` permissions are named.

## MCP tools

The plugin's MCP manifest has two trash tools. An MCP server such as [grav-mcp](https://github.com/getgrav/grav-mcp) turns them into `flex_list_trash` and `flex_restore_trash`. The first lists a directory's trash entries and the second restores one, with the same `scope` option and result. `flex_get_directory` reports whether a directory has a trash and for how many days, and `flex_delete_object` moves objects to the trash when the directory has one.

There is no tool to purge or empty the trash, and none to skip it: `flex_delete_object` can't delete permanently. Those are left to people.

## Checking it

`bin/plugin flex-objects doctor` shows the trash as an info note, with the number of entries and when the oldest was deleted, and reports an error for `trash` set on accounts, groups or pages. See [Troubleshooting](/2/advanced/flex/troubleshooting).
