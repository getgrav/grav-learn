---
title: Library
taxonomy:
    category: docs
process:
    twig: false
---

# Library

**[Download flex-demo-library.zip](flex-demo-library.zip)**

A small library with four linked directories: 9 authors, 16 books, 7 genres and 12 reviews. It is the example to download if you want to understand [relations](/2/advanced/flex/relations): it uses all three `on_delete` rules, two relations from one directory to the same other directory, a `multiple` relation, index fields, and the Twig and API features that follow relations.

![The library page on the site: genre links with book counts at the top, then a grid of book cards showing title, author, year, genres, average reader rating and whether the book is on the shelf](library-site.png)

## What's in the zip

[codesh]
flex-demo-library/
  README.md
  user/blueprints/flex-objects/authors.yaml     authors, one JSON file, each with a photo
  user/blueprints/flex-objects/books.yaml       books, one folder per book, title and summary translatable
  user/blueprints/flex-objects/genres.yaml      genres, one JSON file
  user/blueprints/flex-objects/reviews.yaml     reviews, one JSON file
  user/data/flex-objects/                       the sample data, the authors' photos, and French titles and summaries for two books
  user/pages/library/flex-objects.md            /library (books)
  user/pages/library/authors/flex-objects.md    /library/authors
  user/templates/flex/books/                    book list, book card, book page
  user/templates/flex/authors/                  author list, author page
[/codesh]

Install it as described in [Worked Examples](/2/advanced/flex/examples#installing-an-example), enabling all four directories together (a relation can only point at an enabled directory). It adds the `authors`, `books`, `genres` and `reviews` directories and the `/library` pages. The example needs **Grav 2.2.47**, **Flex Objects 2.1.0** and, for the Admin2 screens, **Admin2 2.2.37**, because the books can be translated.

## How the directories link

[div class="table-keycol"]

| Field | Points at | `on_delete` | Reverse name | Deleting the target... |
| :--- | :--- | :--- | :--- | :--- |
| `books.author` | authors | `restrict` | `books` | is refused while the author has books. |
| `books.translator` | authors | `nullify` | `translations` | clears the Translator field of those books. |
| `books.genres` (multiple) | genres | `nullify` | `books` | removes the genre from every book. |
| `reviews.book` | books | `cascade` | `reviews` | deletes the book's reviews too. |

[/div]

The book fields, from `books.yaml`:

[codesh=yaml]
    author:
      type: relation
      to: authors
      label: Author
      # restrict (the default): an author can't be deleted while a book points at them.
      on_delete: restrict
      # Two fields point at authors, so each one names its reverse relation.
      inverse: books
      validate:
        required: true
      list: true

    translator:
      type: relation
      to: authors
      label: Translator
      # nullify: deleting the translator clears this field and keeps the book.
      on_delete: nullify
      inverse: translations

    genres:
      type: relation
      to: genres
      multiple: true
      label: Genres
      # nullify on a multiple relation: deleting a genre removes it from every book.
      on_delete: nullify
      list: true

    year:
      type: number
      label: First published
      index: true
      list: true
[/codesh]

And the review's link to its book, from `reviews.yaml`:

[codesh=yaml]
    book:
      type: relation
      to: books
      label: Book
      # cascade: deleting a book deletes its reviews too.
      on_delete: cascade
      validate:
        required: true
      list: true
[/codesh]

`year` on books, `born` on authors and `rating` on reviews have `index: true`. Together with the relation fields, they are kept in the directory index, so sorting books by year or filtering them by author never loads every book.

Books use one folder per book (`user/data/flex-objects/books/<key>/item.json`), so each can have its own cover image. That needs a short `config` block; the rest of the blueprint is still short form:

[codesh=yaml]
config:
  data:
    storage:
      class: 'Grav\Framework\Flex\Storage\FolderStorage'
      options:
        folder: 'user-data://flex-objects/books'
[/codesh]

## In Admin2

![The Books list in Admin2 filtered to two genres, with author and genre names shown as chips in their columns and the list sorted by year](books-list.png)

- **Authors**: the first column shows each author's photo as a thumbnail. `photo` is a `type: file` field with `list:`, and its `destination` is one shared folder, `user/data/flex-objects/author-photos`, because all the authors are stored in one JSON file.

![The Authors list in Admin2: a small photo thumbnail in the first column of each row, then name, year of birth and country](authors-list.png)

- **Books**: the Author and Genres columns show names. Filter by Genres and pick two; sort by First published.
- **Edit Kalpa Imperial**: Author and Translator are pickers searching the authors, Genres is a row of chips you can reorder.

![The Kalpa Imperial book in the Admin2 editor, with Author set to Angélica Gorodischer, Translator set to Ursula K. Le Guin, and Fantasy and Literary Fiction chosen as genres](book-edit.png)

- **Edit Ursula K. Le Guin**: under the form are two panels, the books she wrote and the one she translated. Each has an **Add** button that starts a new book already pointing at her.

![Ursula K. Le Guin's edit screen in Admin2, with her photo and details at the top and two panels below listing the books she wrote and the book she translated](author-panels.png)

Then try deleting things:

- **Delete Ursula K. Le Guin**: refused, because three books name her as their author. Nothing is deleted, not even the translator link.
- **Delete the genre Humour**: the confirmation says which books lose it. After the delete, Small Gods and Guards! Guards! are still there, now with Fantasy only.
- **Delete The Hobbit**: the confirmation says it also deletes 2 reviews.

The [Relations](/2/advanced/flex/relations#deletes) page has screenshots of these dialogs. Re-install the sample data afterwards to put everything back.

## On the site

`/library` lists the books, `/library/authors` the authors, and each book and author has its own page at `.../id:<key>`.

The book list in `flex/books/collection/default.html.twig` filters by genre when the address has `?genre=...`, then preloads the authors and genres of every listed book in one go:

[codesh=twig]
{% set flex = grav.get('flex') %}
{% set books_url = grav.page.url %}
{% set authors_url = grav.pages.find('/library/authors').url ?? books_url %}
{% set genre = grav.uri.query('genre') %}

{# `genres` is a multiple relation: filterBy() matches every book whose list holds the key.
   Relation fields are kept in the books index, so this runs without loading a single book. #}
{% set books = genre ? collection.filterBy({ genres: genre }) : collection %}

{# Load the author and genres of every listed book in one batch per directory, instead of
   one read per book. related() on each book then reads from memory. #}
{% set books = books.sort({ title: 'ASC' }).preloadRelated('author', 'genres') %}

<div class="library-genres">
  <a href="{{ books_url }}" class="{{ genre ? '' : 'active' }}">All books</a>
  {% for g in flex.collection('genres').sort({ title: 'ASC' }) %}
    {# Backlinks are counted from the books index too. #}
    {% set count = g.referencedBy('books')|length %}
    {% if count %}
      <a href="{{ books_url }}?genre={{ g.key|e('url') }}" class="{{ g.key == genre ? 'active' }}">{{ g.title|e }} ({{ count }})</a>
    {% endif %}
  {% endfor %}
</div>

<div class="library-books">
  {% for book in books %}
    {% render book layout: 'card' with { books_url: books_url, authors_url: authors_url } %}
  {% else %}
    <p>No books in this genre yet.</p>
  {% endfor %}
</div>
[/codesh]

A book's page, `flex/books/object/default.html.twig`, follows its relations forwards with `related()` and finds its reviews with `referencedBy()`:

[codesh=twig]
{% set author = object.related('author') %}
{% set translator = object.related('translator') %}
{% set reviews = object.referencedBy('reviews').sort({ reviewed: 'DESC' }) %}

<h2>{{ object.title|e }}</h2>
<p>
  {%- if author %}by <a href="{{ authors_url }}/id:{{ author.key|e('url') }}">{{ author.name|e }}</a>{% endif -%}
  {%- if translator %}, translated by <a href="{{ authors_url }}/id:{{ translator.key|e('url') }}">{{ translator.name|e }}</a>{% endif %}
  ({{ object.year }})
</p>

<p>
  {% for genre in object.related('genres') %}
    <a href="{{ books_url }}?genre={{ genre.key|e('url') }}">{{ genre.title|e }}</a>{{ not loop.last ? ', ' }}
  {% endfor %}
</p>

<h3>Reviews ({{ reviews|length }})</h3>
{% for review in reviews %}
  <blockquote>
    <p><strong>{{ review.title|e }}</strong> ({{ review.rating }} / 5)</p>
    <p>{{ review.body|e }}</p>
    <footer>{{ review.reviewer|e }}, {{ review.reviewed|date('j F Y') }}</footer>
  </blockquote>
{% else %}
  <p>Nobody has reviewed this book yet.</p>
{% endfor %}
[/codesh]

An author's page uses both reverse names, because books point at authors twice:

[codesh=twig]
{% set books = object.referencedBy('books').sort({ year: 'ASC' }) %}
{% set translations = object.referencedBy('translations').sort({ year: 'ASC' }) %}
[/codesh]

The author list and page show the author's photo. The field stores its file by path, so the template takes the first entry, looks it up by name in the field's media, and makes a square copy with `cropZoom()`:

[codesh=twig]
{%- set file = object.photo ? object.photo|first : null -%}
{%- set photo = file ? object.getMediaField('photo')[file.name] : null -%}
{% if photo %}<img src="{{ photo.cropZoom(320, 320).url|e }}" alt="{{ object.name|e }}" width="160" height="160">{% endif %}
[/codesh]

The photos are CC0 avatars from DiceBear's lorelei style, by Lisa Wischofsky.

## Through the API

[codesh=bash]
# A book with its author, translator and genres included
curl -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/books/kalpa-imperial?include=author,translator,genres"

# Le Guin's books (the reverse of books.author), as the books list
curl -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/authors/ursula-k-le-guin/related/books"

# The books she translated
curl -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/authors/ursula-k-le-guin/related/translations"

# Books by either of two authors, newest first
curl -g -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/books?filters[author][in]=terry-pratchett,agatha-christie&sort=year&order=desc"

# What deleting a genre would change, without deleting it
curl -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/genres/humour/references"
[/codesh]

Asking for a relation that doesn't exist answers `404` and lists the ones that do:

[codesh=json]
{"status": 404, "title": "Not Found", "detail": "'authors' has no relation 'novels'. Relations: books, translations."}
[/codesh]

## Try the trash

All four blueprints have `trash: true`, so a deleted object stays restorable for 30 days. See [Trash](/2/advanced/flex/trash).

- Delete **The Hobbit** in Admin2. The dialog says its reviews move to the trash with it, and an **Undo** button appears afterwards.
- Open **Books** and choose **Trash**. Restore the book: its reviews come back with it.
- Delete a genre, then restore it from the **Genres** trash. It is put back on the books that lost it.
- From the command line, `bin/plugin flex-objects trash list books` lists what is in the books trash.

## Try the translations

The book `title` and `summary` have `translate: true`, and `books.yaml` names English as the language the books are written in:

[codesh=yaml]
translate:
  source: en
[/codesh]

Two books, The Hobbit and Small Gods, come with a French translation of both fields: Le Hobbit and Les Petits Dieux. The other books have none yet. The author, year, genres and the other fields are shared by every language. See [Multilingual Collections](/2/advanced/flex/multilingual) for how it works.

Translations only show up on a site with more than one language, so add French to `user/config/system.yaml` first and clear the cache:

[codesh=yaml]
languages:
  supported:
    - en
    - fr
[/codesh]

- **On the site**, `/library` is unchanged, and `/fr/library` shows Le Hobbit and Les Petits Dieux in the list, sorted among the other titles by their French text. The other books show their English titles, because they have no French yet. `/fr/library/id:the-hobbit` shows the French summary, and the page head links the English and French versions to each other with `hreflang`.
- **In Admin2**, the Books list has a language switcher, a **Languages** column that shows a green FR badge for the two translated books and a grey one for the rest, and an **Untranslated in** filter. Open a book, switch to Français and the shared fields lock, with the English summary shown under the translatable ones. Type a French title and save, and `/fr/library` shows it.
- **From the command line**, `bin/plugin flex-objects translations status books` counts the books by language, and `translations prune books --dry-run` shows what could be removed.
- **Through the API**, `lang=fr` returns the French values, and `untranslated=fr` lists the books that still need work:

[codesh=bash]
curl -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/books/the-hobbit?lang=fr"

curl -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/books?untranslated=fr"
[/codesh]

## Try database storage

The books can live in a SQLite database instead of one folder per book, and nothing else on the site changes. The first command creates the database and its tables. The second checks what a move would do and writes nothing:

[codesh=bash]
bin/plugin flex-objects db migrate
bin/plugin flex-objects migrate-storage books --to=database --dry-run
[/codesh]

Then move the books. The command freezes the directory for a moment, copies the 16 books with their media, compares every book on both sides and only then switches:

[codesh=bash]
bin/plugin flex-objects migrate-storage books --to=database --switch
bin/plugin flex-objects db status
[/codesh]

It writes `user/config/flex/books.yaml` with `data.storage: database`. That line wins over the storage in the `books.yaml` blueprint, which is left as it was. `/library` and Admin2 look the same, and the old folders in `user/data/flex-objects/books/` are still there. To go back:

[codesh=bash]
bin/plugin flex-objects migrate-storage books --to=files --switch
[/codesh]

If you move to the database a second time, the rows from the first time are still in it, and the command asks for `--prune` to replace them. [Database Storage](/2/advanced/flex/database-storage#moving-data) explains each step.

## Make it your own

- Add a `series` directory and a `series` relation on books with `on_delete: nullify`.
- Give genres a `parent` relation to genres, for sub-genres.
- Change `reviews.book` to `restrict` and see how deleting a reviewed book changes.
- Upload a cover to a book in Admin2. It lands in that book's folder, `user/data/flex-objects/books/<key>/`.
