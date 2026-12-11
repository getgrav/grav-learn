---
title: Relations
taxonomy:
    category: docs
process:
    twig: false
---

# Relations

A relation is a field that points at an object in another directory. A book points at its author, a review at the book it reviews, an event at its venue and its speakers. Flex Objects 2 understands these links everywhere: Admin2 edits them with a picker and shows both sides, deletes follow a rule you choose, Twig can walk them in either direction, and the REST API can include related objects in a response.

Relations need Grav 2.2.43 and Flex Objects 2.0.0 or later. The examples on this page come from the [library example](/2/advanced/flex/examples/library), which you can download and install.

## A first relation

Two directories: authors and books. The authors blueprint needs nothing special:

[codesh=yaml]
title: Authors
type: flex-objects
icon: feather
label: '{{ object.name }}'

form:
  fields:
    name:
      type: text
      label: Name
      validate:
        required: true
      list: link
      search: true
[/codesh]

The books blueprint gets a `relation` field pointing at `authors`:

[codesh=yaml]
title: Books
type: flex-objects
icon: book
label: '{{ object.title }}'

form:
  fields:
    title:
      type: text
      label: Title
      validate:
        required: true
      list: link
      search: true
    author:
      type: relation
      to: authors
      label: Author
      on_delete: restrict
      validate:
        required: true
      list: true
[/codesh]

Enable both directories. A book now stores the key of its author:

[codesh=json]
{
  "the-hobbit": {
    "title": "The Hobbit",
    "author": "j-r-r-tolkien"
  }
}
[/codesh]

In Admin2 the Author field is a searchable picker, the Author column of the books list shows the author's name, and editing an author shows a **Books** panel under the form listing every book that points at them.

> [!IMPORTANT]
> A relation can only point at an enabled directory. Enable both sides together, and run `bin/plugin flex-objects doctor` afterwards.

## Relation field options

[div class="table-keycol"]

| Option | Default | What it does |
| :--- | :--- | :--- |
| `type` | | Always `relation`. |
| `to` | | The type of the directory it points at, such as `authors`. Required. |
| `multiple` | `false` | `true` stores a list of keys instead of one key, such as the genres of a book. |
| `on_delete` | `restrict` | What happens to this object when the object it points at is deleted: `restrict`, `nullify` or `cascade`. See [Deletes](#deletes). |
| `inverse` | the type of this directory | The name the other side uses to find these objects, such as `books` on an author. `false` hides the reverse side. See [Reverse names](#reverse-names). |
| `label`, `placeholder`, `validate.required` | | As on any field. |
| `list`, `search`, `filter` | | The usual [field hints](/2/advanced/flex/custom-types#field-hints). A relation column shows the names of the related objects. |

[/div]

The name shown for a related object comes from the other directory's top-level `label` template (`label: '{{ object.name }}'`), then its list title column, then its key.

A relation with `multiple: true`:

[codesh=yaml]
genres:
  type: relation
  to: genres
  multiple: true
  label: Genres
  on_delete: nullify
  list: true
[/codesh]

It stores a list, in the order the editor arranged it:

[codesh=json]
"genres": ["fantasy", "literary-fiction"]
[/codesh]

![The Admin2 book editor with the Genres picker open: chosen genres show as chips, and a dropdown lists the other genres to search and pick from](book-picker.png)

Saving a key that doesn't exist in the target directory is refused with a validation error naming the field (`Invalid input in "Author"`). Changing a relation field also needs permission to list the directory it points at.

## Reverse names

Every relation can be followed backwards. The reverse side has a name, which is what you pass to `referencedBy()` in Twig, to `/related/{name}` in the API, and what labels the panel Admin2 shows on the other side.

By default the reverse name is the type of the directory that holds the field. The `author` field of books has the reverse name `books`, so an author's books are `author.referencedBy('books')`.

When one directory has two relation fields pointing at the same directory, they can't both be called `books`. Give each its own name with `inverse`:

[codesh=yaml]
author:
  type: relation
  to: authors
  label: Author
  on_delete: restrict
  inverse: books
translator:
  type: relation
  to: authors
  label: Translator
  on_delete: nullify
  inverse: translations
[/codesh]

An author now has `books` (the ones they wrote) and `translations` (the ones they translated). Without the `inverse` names the doctor reports an error:

[codesh]
● testimonials
     error  Relation fields `person`, `reviewer` all point at `team` and would share the reverse name `testimonials`.
            Give each one its own `inverse:` name, or `inverse: false` to hide one.
[/codesh]

Use `inverse: false` for a relation you never need to follow backwards. Admin2 then shows no panel for it on the other side.

## Deletes

Each relation field says what happens to its objects when the object they point at is deleted:

[div class="table-keycol"]

| `on_delete` | Deleting the target... | Example |
| :--- | :--- | :--- |
| `restrict` (default) | is refused while anything still points at it. | An author can't be deleted while books name them as the author. |
| `nullify` | clears the field (or removes the key from a `multiple` list) and keeps the object. | Deleting a genre removes it from every book. Deleting a translator empties the Translator field. |
| `cascade` | deletes the objects that point at it too, and follows their own relations in turn. | Deleting a book deletes its reviews. |

[/div]

Grav works out the whole delete before it writes anything: what is blocked, what gets cleared, and what else gets deleted, across as many directories as the cascade reaches. If any part is blocked, nothing is deleted. A delete that would change more than 500 objects is refused, and so is one that would change objects the person deleting can't change.

On a directory with a [trash](/2/advanced/flex/trash), the whole delete goes to the trash as one batch, with the cleared links recorded, so a restore brings back the deleted objects and puts the links back.

Admin2 shows the outcome before you confirm. A blocked delete explains what still points at the object:

![An Admin2 dialog titled Can't delete Ursula K. Le Guin, explaining that other items point to it and listing Books: 3 items](author-delete-blocked.png)

A cascade or nullify lists what else will change:

![An Admin2 delete confirmation for a book that says it also deletes 2 items in Reviews](book-delete-confirm.png)

> [!TIP]
> `nullify` can't work on a single relation with `validate.required: true`, since clearing it would leave the object invalid. Use `restrict` or `cascade` for required relations. The doctor reports this as an error, and also a `cascade` on a relation field of user accounts, which would delete accounts. It warns about delete loops, where deleting an object would cascade back to its own directory.

## Index fields

Relation fields are always copied into the directory index, so listing the books of one author, or filtering books by genre, reads the index instead of loading every book. Any other field can join them with `index: true`:

[codesh=yaml]
year:
  type: number
  label: First published
  index: true
  list: true
[/codesh]

Use it on the fields you filter or sort by most: dates, statuses, ratings. For directories stored as one file or folder per object, the indexed values are kept in `user/data/flex/indexes/<type>.json`, which Grav rebuilds when objects change.

## In Admin2

- **Edit screen**: a picker that searches the other directory. For `multiple`, the chosen objects show as chips you can reorder. A key whose object no longer exists (purged from the trash, or deleted by hand) shows as **Deleted item**, with the key in its tooltip, so you can clear it. The account editor's Groups field uses the same picker.
- **List**: relation columns show names, and the filter bar offers a picker for each relation field, so you can list the books of two authors at once.
- **Reverse panels**: editing an author shows a panel for each relation pointing at authors, listing those objects with an **Add** button that starts a new book already pointing at this author.
- **Deletes**: the dialogs above.

![An author's edit screen in Admin2, with the author fields at the top and two panels below listing the books they wrote and the book they translated](/2/advanced/flex/examples/library/author-panels.png)

> [!NOTE]
> Each panel is titled with the name of the directory the objects come from. When two relations from the same directory point here (author and translator), both panels are titled **Books**.

## In Twig

Three methods cover almost everything.

**`object.related(name)`** follows a relation field of the object. A single relation gives the related object (or `null`); a `multiple` one gives a collection in the stored order:

[codesh=twig]
{% set author = object.related('author') %}
{% if author %}by {{ author.name|e }}{% endif %}

{{ object.related('genres')|map(g => g.title)|join(', ') }}
[/codesh]

**`object.referencedBy(inverse)`** goes the other way: every object whose relation field points at this one, found through the index. It returns a collection you can sort, filter and count:

[codesh=twig]
{% set books = object.referencedBy('books').sort({ year: 'ASC' }) %}
{% set translations = object.referencedBy('translations') %}

<h3>Books ({{ books|length }})</h3>
<ul>
  {% for book in books %}
    <li>{{ book.title|e }} ({{ book.year }})</li>
  {% endfor %}
</ul>
[/codesh]

A name that isn't a reverse name of this directory throws an error listing the valid ones.

**`collection.preloadRelated(names...)`** loads the related objects of a whole collection in one batch per directory. Call it before a loop that uses `related()` on every object, so a list of 50 books doesn't read 50 authors one at a time:

[codesh=twig]
{% set books = collection.sort({ title: 'ASC' }).preloadRelated('author', 'genres') %}
{% for book in books %}
  {{ book.title|e }} by {{ book.related('author').name|e }}
{% endfor %}
[/codesh]

`filterBy()` works on relation fields too. On a `multiple` relation it matches objects whose list holds the key:

[codesh=twig]
{% set fantasy = collection.filterBy({ genres: 'fantasy' }) %}
{% set tolkien_books = collection.filterBy({ author: 'j-r-r-tolkien' }) %}
[/codesh]

On the site (outside Admin2), `related()` and `referencedBy()` apply the other directory's `site.filter` settings, the same ones its collections use. They don't hide unpublished objects on their own, so filter them yourself when it matters: `object.referencedBy('events').filterBy({ published: true })`.

The [Twig & PHP Reference](/2/advanced/flex/reference) has the full signatures.

## In the REST API

Every object in a response carries `__label` (its name) and `__related` (the key and name of each related object). Add `include=` to bring the related objects themselves:

[codesh=bash]
curl -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/books/kalpa-imperial?include=author,genres"
[/codesh]

[codesh=json]
{
  "data": {
    "key": "kalpa-imperial",
    "title": "Kalpa Imperial",
    "author": "angelica-gorodischer",
    "translator": "ursula-k-le-guin",
    "genres": ["fantasy", "literary-fiction"],
    "year": 1983,
    "__label": "Kalpa Imperial",
    "__related": {
      "author": {
        "key": "angelica-gorodischer",
        "label": "Angélica Gorodischer",
        "object": { "key": "angelica-gorodischer", "name": "Angélica Gorodischer", "born": 1928, "country": "Argentina" }
      },
      "translator": { "key": "ursula-k-le-guin", "label": "Ursula K. Le Guin" },
      "genres": [
        { "key": "fantasy", "label": "Fantasy", "object": { "key": "fantasy", "title": "Fantasy" } },
        { "key": "literary-fiction", "label": "Literary Fiction", "object": { "key": "literary-fiction", "title": "Literary Fiction" } }
      ]
    }
  }
}
[/codesh]

(Shortened: included objects carry all their fields and their `__meta`.)

The other relation routes:

[div class="table-keycol"]

| Request | What it returns |
| :--- | :--- |
| `GET /flex-objects/authors/ursula-k-le-guin/related/books` | The books whose `author` is Le Guin, as the books list (paged, filterable, sortable). |
| `GET /flex-objects/books/kalpa-imperial/related/genres` | The genres of one book, in the stored order. |
| `GET /flex-objects/books?filters[author][in]=terry-pratchett,agatha-christie` | Books by either author. |
| `GET /flex-objects/books?filters[genres]=humour` | Books whose genres include humour. |
| `GET /flex-objects/authors/ursula-k-le-guin/references` | What deleting Le Guin would block, clear or also delete, without deleting anything. |

[/div]

A delete that a `restrict` relation blocks answers `409`:

[codesh=json]
{
  "status": 409,
  "title": "Conflict",
  "code": "flex_restricted",
  "detail": "J. R. R. Tolkien can't be deleted while other items point to it.",
  "blockers": [
    {
      "relation": "books",
      "type": "books",
      "field": "author",
      "title": "Books",
      "count": 2,
      "items": [
        { "key": "the-fellowship-of-the-ring", "label": "The Fellowship of the Ring" },
        { "key": "the-hobbit", "label": "The Hobbit" }
      ]
    }
  ]
}
[/codesh]

A delete that would change more than 500 objects answers `409` with `flex_delete_too_large`, and one that would change objects the caller may not change answers `403` with `flex_delete_forbidden`. The [Flex Objects endpoints](/2/api/endpoints/flex-objects) document each route in full.

## Limits

- Relation fields belong at the top level of `form.fields` (inside tabs and sections is fine). A relation inside a `list` field isn't supported, and the doctor reports it.
- Sorting a list by a `multiple` relation is ignored; the list keeps its default order.
- A delete that would change user accounts (clearing a relation field on them, for example) needs a super admin.
- Keys of objects that no longer exist (deleted by hand, for example) are skipped by `related()` and reported by the doctor.
