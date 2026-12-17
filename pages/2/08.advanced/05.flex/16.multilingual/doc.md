---
title: Multilingual Collections
taxonomy:
    category: docs
process:
    twig: false
---

# Multilingual Collections

A Flex collection can speak more than one language in two separate ways. Its **labels** (the collection's title, its field labels, help texts and option names) translate through ordinary language files and the Translations section of Admin2, with no change to the blueprint. Its **content** (the values of selected fields, such as a book's title and summary) can be stored once per language, so `/fr/library` shows the French title and `/library` the English one.

You can use either one without the other. Both need a site with more than one language in `system.languages.supported`, and the content part needs the fields marked in the blueprint.

This page needs **Grav 2.2.47** or later and **Flex Objects 2.1.0** or later. For the Admin2 screens it needs **Admin2 2.2.37** or later, and for the REST parts **API 1.1.42** or later. A site with one language works as before.

## Translating labels

Every label a blueprint holds has a language key that Flex derives from the type and the field name. You don't write the keys and the blueprint doesn't change. If a language file has a string for the key, that string is used. If not, the text in the blueprint is used, as always.

The keys start with `FLEX_` and the type in capitals. Characters that aren't letters or digits become `_`, so `user-accounts` becomes `FLEX_USER_ACCOUNTS`. A dot in a field name becomes `__`.

[div class="table-keycol"]

| Key | Translates |
| :--- | :--- |
| `FLEX_BOOKS.TITLE` | The `title` of the blueprint, as shown in the sidebar and headings. |
| `FLEX_BOOKS.DESCRIPTION` | The `description` of the blueprint. |
| `FLEX_BOOKS.FIELDS.TITLE.LABEL` | The `label` of the field `title`. |
| `FLEX_BOOKS.FIELDS.TITLE.HELP` | Its `help` text. |
| `FLEX_BOOKS.FIELDS.TITLE.PLACEHOLDER` | Its `placeholder`. |
| `FLEX_BOOKS.FIELDS.TITLE.COLUMN` | The column header of the field in the list, when the field's `list` hint sets a `label`. |
| `FLEX_BOOKS.FIELDS.STATUS.OPTIONS.IN_PRINT` | The option `in-print` of a `select`, `radio` or `checkboxes` field. |
| `FLEX_BOOKS.FIELDS.DETAILS.TITLE` | The title of a `section`, `tab` or `fieldset` named `details`. A container with a `label` uses `.LABEL`. |

[/div]

Option names are made of the option's value in capitals, with every run of other characters turned into one `_`: `in-print` and `In print` both give `IN_PRINT`. Fields with no label of their own use their name in a readable form, as before, and `hidden` fields have no keys. A label that is already a language key, such as `PLUGIN_ADMIN.TITLE`, is left alone, so hand-written keys keep working.

Put the translations in a language file of your own plugin or theme, or in `user/languages/<lang>.yaml`:

[codesh=yaml]
# user/languages/fr.yaml
FLEX_BOOKS:
  TITLE: Livres
  DESCRIPTION: Les livres de la bibliothèque
  FIELDS:
    TITLE:
      LABEL: Titre
      HELP: Le titre tel qu'il apparaît sur la fiche
    STATUS:
      OPTIONS:
        IN_PRINT: Disponible
[/codesh]

### In Admin2

You don't have to write these files by hand. The **Translations** section of Admin2 lists the strings of every collection under **Flex Objects**, one entry for each collection (`FLEX_BOOKS`, `FLEX_AUTHORS` and so on) next to the plugin's own strings. Each entry shows the strings in the language the collection is written in, with the count of strings, and you translate them as you would any other string. What you save is stored in `user/languages/<lang>.yaml`, and the strings Flex contributes never enter the public dictionary. If the AI Translate plugin is installed, **Translate missing** fills in a language for you.

![The Admin2 Translations section filtered to Flex Objects and searched for FLEX_BOOKS, listing one entry per collection with its number of strings](label-keys.png)

The translated labels show in Admin2 in the language of the person's admin profile: the sidebar, the list columns and filters, the editor, the relation panels, the permissions and the Collection Builder. On the frontend, `directory.title` and `directory.description` give the text for the active language, and your templates need no change.

The doctor reports two label problems as information: two types that give the same `FLEX_<TYPE>` prefix (`a-b` and `a_b`), and options that give no key or the same key.

## Translating content

Mark a field with `translate: true` in the blueprint, and name the language the data is written in with a top-level `translate.source`:

[codesh=yaml]
# user/blueprints/flex-objects/books.yaml
title: Books
label: '{{ object.title }}'
translate:
  source: en
form:
  fields:
    title:
      type: text
      translate: true
      list: link
      search: true
    summary:
      type: textarea
      translate: true
    year:
      type: number
[/codesh]

Here `title` and `summary` hold one value per language, and `year` is shared: it has one value, and every language shows it. The source language is the one an object is first written in. Without `translate.source` it is the site's default language, and `config.data.translate.source` in `user/config/flex/<type>.yaml` wins over the blueprint when you want to change it for a directory whose blueprint you don't own.

A collection is translatable when it has at least one translatable field **and** the site has more than one language in `system.languages.supported`. Until the second language is added, the hints have no effect, and the doctor says so.

### What can't be translatable

The doctor reports an error for each of these, and the field is left shared:

- Fields of type `relation`, `password`, `2fa_secret`, `file`, `media`, `pagemedia` and `permissions`: they hold the same value in every language.
- A field with `index: true`. The index keeps one value per object. Use `search: true` or a `list` hint instead, which work on the value in the active language.
- The key field, a field named `_translations`, and fields whose names the REST API never returns or accepts (such as `password`).

Accounts, groups and pages have their own storage and are never translatable this way, and neither is a collection whose object class implements `FlexTranslateInterface`. The doctor notes that as information.

The [Collection Builder](/2/advanced/flex/collection-builder#translations) only offers the **Translatable** switch on text, textarea, markdown, email, url, tel, select, radio, date, datetime and selectize fields.

### How it is stored

The translations live in the object's own record, under `_translations`, by language and only for translatable fields:

[codesh=json]
{
    "title": "The Hobbit",
    "summary": "Bilbo Baggins is swept into a quest...",
    "year": 1937,
    "_translations": {
        "fr": {
            "title": "Le Hobbit"
        }
    }
}
[/codesh]

This works the same with every storage type. The source language is never stored in the overlay, and an empty value (`''`, `null` or `[]`) means "not translated", so the fallback applies. If you remove `translate: true` from a field, the values stay in the files but nothing reads them. The doctor counts them and the [`translations prune`](#from-the-command-line) command removes them. [Trash](/2/advanced/flex/trash) restores and [moving between storages](/2/advanced/flex/database-storage#moving-data) keep the translations.

### Fallback

A translatable field that has no value in the requested language shows the next one in the fallback chain: the language, then the languages named in `system.languages.content_fallback.<lang>` (or the site's default language when none are named), then the source language. With `system.languages.translations_fallback: false` the chain is the language and the source.

An object's translation status in a language is one of:

- **complete**: every translatable field that has a value in the source language has its own value in this one.
- **partial**: some of them do.
- **missing**: none do.

### Which language is loaded

On a frontend request, Flex loads the language the visitor is browsing in, so `/fr/library` lists the French titles and sorts, searches and filters on them. In Admin2, over the REST API and on the command line it loads the source language, unless you ask for another. Objects are cached in the source language, and the translation is applied after the cache is read.

You never need to change a template for this. A Twig loop over `directory.collection` shows the values for the active language, with the fallback for the ones that aren't translated yet.

The `flex-objects` object view also writes the alternate links for you. For an object shown on a Flex page with a route, the page head has a `<link rel="alternate" hreflang="...">` for the source language, for each language whose status is complete, and an `x-default`. The template is `flex-objects/views/alternate-links.html.twig`, so you can override it in your theme like any other.

## In Admin2

When a collection is translatable, its list and editor show a language switcher.

In the editor, the switcher in the toolbar lists the site's languages. Choose a language other than the source to edit the translation:

![The Admin2 editor for Book 1 in Français: a banner explaining that shared fields are edited in English, locked shared fields, the English text under the translatable Title field and the language switcher in the toolbar](translation-editor.png)

- A banner says which translation you are editing and that shared fields are edited in the source language, with an **Edit in English** link.
- Shared fields are locked and show a lock icon.
- Under each translatable field, the source value is shown as **In English: ...**, so you can translate from it.
- The toolbar's Delete button is replaced by a menu with **Remove Français translation**, which clears this language's values and keeps the others, and **Delete item in all languages**, which deletes the whole item.
- Creating a new item always happens in the source language. The create screen says so, and you translate the item after saving it.

The list has the same switcher, a **Languages** column with one badge for each language other than the source, and an **Untranslated in** filter that finds the items whose translation into a language is missing or unfinished. A green badge is a complete translation, a grey one a missing one. Bulk **Set** in a translation only offers the translatable fields.

![The Admin2 list of Books with the Languages column showing FR and DE badges, green for the translated item and grey for the others](languages-column.png)

Saving a translation and removing one need the `update` permission on the collection, as editing does.

## From PHP and Twig

Every Flex object of a translatable directory has these methods. `$languageCode` is a language code such as `fr`, and `null` means the language of the current frontend request.

[div class="table-keycol"]

| Method | What it does |
| :--- | :--- |
| `hasTranslation(?string $languageCode = null, ?bool $fallback = null): bool` | Whether the object has values of its own in the language. |
| `getTranslation(?string $languageCode = null, ?bool $fallback = null)` | The object as it reads in the language. With `$fallback = false` you get `null` when it has no values of its own in the language. For the source language you get the base object. |
| `withLanguage(string $languageCode)` | The object as a translated instance of the language, always. |
| `getLanguages(bool $includeDefault = false): array` | The source language, then each supported language that has values of its own. Empty when the directory isn't translatable. `$includeDefault` has no effect. |
| `getLanguage(): string` | The language this instance shows: the source language for a base object, and an empty string when the directory isn't translatable. |
| `getTranslationStatus(?array $fields = null): array` | The status of each supported language other than the source, as `complete`, `partial` or `missing`. Pass field names to count only those fields. |
| `isTranslation(): bool` | Whether the instance is a translation and not the base object. |
| `getTranslationBase()` | The source-language object behind a translated instance. |
| `getTranslationOverlay(?string $lang = null): array` | The values stored for a language. |
| `getTranslatedValues(string $lang, ?bool $fallback = null): array` | The translatable values of a language, with fallback unless you turn it off. |
| `setTranslatedValues(array $values)` | Sets translatable values by path on a translated instance, stored even when they equal the fallback. Throws on a base object. Call `save()` after it. |
| `removeTranslation(string $lang): bool` | Removes every value stored for the language and saves the object. Returns `false` when there was nothing to remove. Throws `InvalidArgumentException` for the source language. |

[/div]

Saving a translated instance writes only the translatable fields that changed into the overlay. Shared fields you set on it are ignored, and `delete()` on it throws, with the message to use `removeTranslation()`.

[codesh-group]
[codesh=php]
$book = $directory->getObject('the-hobbit');

$fr = $book->getTranslation('fr');
$fr->update(['title' => 'Le Hobbit']);
$fr->save();

$book->getTranslationStatus();   // ['fr' => 'partial', 'de' => 'missing']
$book->removeTranslation('de');
[/codesh]
[codesh=twig]
{% if object.hasTranslation('fr') %}
  {{ object.getTranslation('fr').title }}
{% endif %}

{{ object.language }}, {{ object.languages|join(', ') }}
{{ object.translationStatus|json_encode }}
[/codesh]
[/codesh-group]

The directory has `getTranslateConfig()`, `isTranslatable(): bool`, `getContentLanguage(): string` and `setContentLanguage(?string $lang): void`. To read a collection in a language for a moment, use `withContentLanguage(?string $lang, callable $callback)`, which sets the language, runs the callback and puts the language back. The [reference](/2/advanced/flex/reference) lists them all.

## Database storage

A directory on [database storage](/2/advanced/flex/database-storage) keeps one value per language for each translatable field it lists, searches or filters on, so sorting and searching in `/fr` use the French values. A language without a value has the fallback applied, so a French list is still complete. A synthetic field records the languages that are complete, which the **Untranslated in** filter and the REST `untranslated` parameter use.

Flex Objects 2.1.0 changes the `values` table to hold a `lang` column. The migration `0002_flex_values_lang` runs on its own, rebuilds that table and touches no object data, because the table only holds copies of the data for queries. Queries use the files until the table is filled again, which happens on the next request or with `bin/plugin flex-objects db reindex`. Changing the site's languages or the translatable fields rebuilds only the values that depend on them. On MySQL and PostgreSQL, run `bin/plugin flex-objects db migrate` yourself unless `auto_migrate` is set to `auto`.

## From the command line

Two commands in `bin/plugin flex-objects`:

[codesh=bash]
$ bin/plugin flex-objects translations status <type>
$ bin/plugin flex-objects translations prune <type> [--lang=xx] [--dry-run]
[/codesh]

`status` counts the objects by language:

[codesh=bash]
$ bin/plugin flex-objects translations status books
books: 2000 objects, source language en, translatable fields: title, notes
 ---------- ---------- --------- --------- 
  Language   Complete   Partial   Missing  
 ---------- ---------- --------- --------- 
  fr         1          0         1999     
  de         1          0         1999     
 ---------- ---------- --------- --------- 
[/codesh]

A directory with no translatable fields says `authors has no translatable fields.`, and on a one-language site the command says there is nothing to translate into yet.

`prune` removes translated values nothing reads any more: values of a field that is no longer translatable, values stored for the source language, and values of a language the site no longer supports. Run it with `--dry-run` first, and add `--lang=xx` to limit it to a language:

[codesh=bash]
$ bin/plugin flex-objects translations prune books --dry-run
  would remove small-gods [fr]: summary
  would remove the-hobbit [fr]: summary
 ! [NOTE] Would remove 2 translated values in 2 objects of books. Run again without --dry-run to remove them.

$ bin/plugin flex-objects translations prune books
  removing small-gods [fr]: summary
  removing the-hobbit [fr]: summary
 [OK] Removed 2 translated values in 2 objects of books.
[/codesh]

With nothing to remove it says `Nothing to prune in books.` An unknown collection exits with `1` and an unknown action with `2`.

### The doctor

`bin/plugin flex-objects doctor` checks translations too:

- **Errors** for fields that can't be translatable: a `relation`, an `index: true` field, a field named `_translations`, or a field with a name the REST API never returns or accepts.
- **A warning** when `translate.source` isn't one of the site's languages.
- **Information** when the site has one language ("have no effect yet"), when a collection's object class can't be translated, and when values are stored that nothing reads, with the command to prune them.

## Over the REST API

The [Flex Objects endpoints](/2/api/endpoints/flex-objects) take a `lang` query parameter, with the language code, on getting an object, listing, searching, sorting and exporting, and on update and batch update. Without `lang` you get the source language, as before. An unsupported or malformed `lang` is a `422` that lists the supported languages. A collection that isn't translatable ignores `lang`.

[div class="table-keycol"]

| Request | What changes with `lang` |
| :--- | :--- |
| `GET /flex-objects/{type}` and `/export` | Values, sorting, searching and filtering use the language, with the fallback. `untranslated=fr` lists only the objects whose translation is missing or partial. |
| `GET /flex-objects/{type}/{key}` | The object in the language, with a `Content-Language` header. |
| `PATCH /flex-objects/{type}/{key}` | Writes only the translatable fields into the language's overlay, field by field. Send `''` to remove a field's own value. Shared fields in the body are left alone and named in `ignored`. |
| `POST /flex-objects/{type}/batch` | Updates only, and as for `PATCH`. A batch update that sets only shared fields is a `400`. A batch delete removes each item in every language. |
| `DELETE /flex-objects/{type}/{key}/translations/{lang}` | Removes one language's translation. See [Delete translation](/2/api/endpoints/flex-objects#delete-translation). |

[/div]

Each object in the answer has these values in `__meta`: `language`, `source_language`, `translatable` (the fields the caller may read), and `translations` (the status of each language other than the source). `GET /flex-objects/{type}/metadata` gives `translate: {source, fields}` for a translatable collection. The ETag of an object in a language only changes when that language changes, so two people translating different languages, or one editing a shared field, don't get a `409` from each other.

[codesh=bash]
curl -X PATCH -H "X-API-Token: $TOKEN" -H "Content-Type: application/json" \
  -d '{"title": "Le Hobbit"}' \
  "https://example.com/api/v1/flex-objects/books/the-hobbit?lang=fr"
[/codesh]

Fields you can't read or write (including fields with `security@`) are blocked in every language. An object's `_translations` key is never accepted in a request body and never returned.

### MCP tools

The [MCP server](/2/advanced/mcp-server) takes the same `lang` parameter on `flex_list_objects`, `flex_get_object`, `flex_update_object` and `flex_batch_objects`, and `untranslated` on `flex_list_objects`. `flex_remove_translation` calls the delete route above.

## Permissions

Reading is as before. Writing a translation, and removing one, need the directory's `update` permission.

The generic grants `admin.flex-object.<action>` and `api.flex-object.<action>` reach every collection without permissions of its own and every collection with a generated `flex.<type>` group, and the REST API (and so Admin2) accepts either one. The permission editor offers them as **Flex Objects** and **Flex Objects API**. A collection's own explicit deny still wins, and a collection that declares its own permissions is never reached through them. The old `admin.flex-objects` and `api.flex-objects` groups, which granted nothing, are gone.

## An example

The [Library example](/2/advanced/flex/examples/library) has translatable book titles and summaries, with a French translation on two books. Add `fr` to `system.languages.supported`, install the zip and open `/fr/library`.

## Limits

- Accounts, groups and pages aren't translated this way.
- Relations, files and media aren't translatable, and neither are fields with `index: true`.
- A translation is not a separate item. Deleting an item deletes it in every language.
