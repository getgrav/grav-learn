---
title: Extending Flex in PHP
taxonomy:
    category: docs
process:
    twig: false
---

Blueprints get you a very long way, but every Flex Type eventually meets a job that YAML alone cannot express: a computed property, a directory that ships from a plugin, a custom frontend route, or a side effect that should fire whenever an object is saved. That is where PHP comes in.

This page walks through the extension points you are most likely to reach for:

1. Subclassing the object, collection, and index classes and wiring them into your blueprint.
2. Registering a directory type from a plugin with the `FlexRegisterEvent`.
3. Hooking the frontend routing event, `flex.router.{name}`.
4. Reading relations in PHP: `related()`, `referencedBy()` and `preloadRelated()`.
5. The event contract for saves and deletes.
6. How a delete is planned when other objects point at it: `FlexDeletePlan`, the `onFlexDeletePlan` event and `FlexRestrictException`.
7. The plugin's CLI commands.

Everything below is part of the core framework (`Grav\Framework\Flex` and `Grav\Common\Flex`) or the flex-objects plugin, so it is available to any plugin or theme.

## Custom object, collection, and index classes

Every Flex Type is backed by three classes:

[div class="table-keycol"]

| Class          | Role                                                                                     |
| :------------- | :--------------------------------------------------------------------------------------- |
| **Object**     | A single item. This is where per-item logic and computed properties live.                |
| **Collection** | A set of loaded objects. This is where list-wide helpers (filtering, grouping) live.     |
| **Index**      | A lightweight, cached lookup of every key in the directory, used before objects are loaded. |

[/div]

If you do not name your own, Flex uses the generic defaults: `Grav\Common\Flex\Types\Generic\GenericObject`, `GenericCollection`, and `GenericIndex`. They work fine for plain data, but the moment you want a method of your own, you subclass the one you need and point your blueprint at it.

### Writing the class

A minimal object subclass adds a method and nothing else. Because a Flex object is a normal PHP object, any public method you add is immediately callable from Twig.

[codesh=php]
<?php
namespace Grav\Plugin\MyPlugin\Flex\Types\Product;

use Grav\Common\Flex\Types\Generic\GenericObject;

class ProductObject extends GenericObject
{
    /**
     * Price with tax applied, ready for display.
     */
    public function getPriceWithTax(float $rate = 0.2): float
    {
        $price = (float) $this->getProperty('price');

        return round($price * (1 + $rate), 2);
    }
}
[/codesh]

`getProperty()` reads a value from the object's stored data, and you return whatever you like. You can override framework methods too (`getFormValue()`, `prepareStorage()`, `save()`), but start with plain helper methods, they cover most cases.

> [!TIP]
> Put your classes somewhere autoloadable. In a plugin, add a PSR-4 entry to the plugin's `composer.json` (then run `composer dump-autoload`), or register the namespace from the plugin's `autoload()` method. The class file above lives at `user/plugins/my-plugin/classes/Flex/Types/Product/ProductObject.php`.

### Wiring it into the blueprint

Point your blueprint's `config.data` at the classes you wrote. Any key you leave out falls back to the generic default, so it is fine to override only the object class.

[codesh=yaml]
title: Products
type: flex-objects

config:
    data:
        object: 'Grav\Plugin\MyPlugin\Flex\Types\Product\ProductObject'
        collection: 'Grav\Common\Flex\Types\Generic\GenericCollection'
        index: 'Grav\Common\Flex\Types\Generic\GenericIndex'
        storage:
            class: 'Grav\Framework\Flex\Storage\FolderStorage'
            options:
                folder: 'user-data://products'
                formatter:
                    class: 'Grav\Framework\File\Formatter\MarkdownFormatter'
[/codesh]

### Calling your method from Twig

Once the class is wired in, every object in the directory is an instance of `ProductObject`, so your method is available wherever you loop over a collection.

[codesh=twig]
{% set products = grav.get('flex').collection('products') %}
{% for product in products %}
    <li>{{ product.title }} ({{ product.getPriceWithTax|number_format(2) }})</li>
{% endfor %}
[/codesh]

> [!IMPORTANT]
> A custom class only takes effect after the directory's cache is rebuilt. Run `bin/grav clear` after adding or changing `config.data` classes so Flex picks up the new object type.

## Registering a directory type from a plugin

Most directories are activated in Admin2 by enabling a blueprint file, which appends its path to the plugin config. A plugin can register a directory itself instead, so the type exists as soon as the plugin is active, with no manual step for the site owner.

The framework fires `Grav\Events\FlexRegisterEvent` the first time `$grav['flex']` is accessed. The event carries the `Flex` instance on its `flex` property. Subscribe to it, then call `addDirectoryType()` with a type name and a blueprint path.

[codesh=php]
<?php
namespace Grav\Plugin;

use Grav\Common\Plugin;
use Grav\Events\FlexRegisterEvent;

class MyPluginPlugin extends Plugin
{
    public static function getSubscribedEvents(): array
    {
        return [
            FlexRegisterEvent::class => [
                ['onRegisterFlex', 0],
            ],
        ];
    }

    public function onRegisterFlex(FlexRegisterEvent $event): void
    {
        $flex = $event->flex;

        $flex->addDirectoryType(
            'products',
            'plugin://my-plugin/blueprints/flex-objects/products.yaml'
        );
    }
}
[/codesh]

The first argument is the type name (the key you pass to `grav.get('flex').collection('products')` and use in REST routes). The second is a stream path to the blueprint. `addDirectoryType()` also accepts an optional third `array $config` argument that is merged over the blueprint's own config, useful for overriding storage paths per environment.

This is exactly how the plugin registers user-enabled directories: in `flex-objects.php`, `onRegisterFlex()` reads the configured directory list and hands each blueprint to `registerDirectories()`, which calls `addDirectoryType()` for every type that is not already enabled.

> [!IMPORTANT]
> `FlexRegisterEvent` fires only once, on first access to Flex. Register your type there rather than in `onPluginsInitialized`, otherwise the directory may already be built by the time your code runs.

## Frontend routing with `flex.router.{name}`

The flex-objects page type lets a page act as a front controller for a directory (see [Frontend Display](/2/advanced/flex/frontend)). The mechanism behind it is a dynamically named event.

When a page whose header contains a `flex` block with a `router` value is resolved, the plugin's `onPagesInitialized` handler builds a routing event and fires `flex.router.{router}`, where `{router}` is the string from the header. This lets any plugin own a named router without patching the core.

[codesh=yaml]
# In a page's frontmatter
flex:
    directory: products
    router: default
[/codesh]

The event passed to `flex.router.default` carries everything a router needs: `flex`, the `directory`, the owning `page` (also as `parent`), the `base` route, the remaining `path`, the `route` object, the parsed `options`, the incoming `request`, and a by-reference `response`.

[codesh=php]
<?php
namespace Grav\Plugin;

use Grav\Common\Plugin;
use RocketTheme\Toolbox\Event\Event;

class MyRouterPlugin extends Plugin
{
    public static function getSubscribedEvents(): array
    {
        return [
            'flex.router.default' => [
                ['onFlexRouterDefault', 0],
            ],
        ];
    }

    public function onFlexRouterDefault(Event $event): Event
    {
        $directory = $event['directory'];
        $path      = $event['path']; // remaining URL segments after the base page

        // Look up an object by the path and render it directly.
        $object = $path ? $directory->getObject($path) : null;
        if ($object) {
            // $object->render($layout) returns the object's rendered HTML.
            $html = (string) $object->render('default');
            $event['response'] = new \Grav\Framework\Psr7\Response(200, [], $html);
        }

        return $event;
    }
}
[/codesh]

Two things the plugin does with what you return: if you set the by-reference `response` to a PSR-7 response, Grav sends it immediately and stops. Otherwise, if you set `page` on the event, Grav swaps that page in as the active page and stops further routing. Set neither and the normal not-found handling continues.

> [!NOTE]
> The plugin ships a `default` router for the flex-objects page type, so most sites never write one. Reach for a custom `flex.router.{name}` only when you need routing behavior the built-in router does not provide.

## Relations in PHP

A `type: relation` field stores the key of an object in another directory, or a list of keys with `multiple: true` (see [Relations](/2/advanced/flex/relations) for the blueprint side). Three methods read them from PHP, and they are the same methods Twig calls. The examples use the library demo: books with an `author` and a `translator` (both pointing at authors, with the reverse names `books` and `translations`), books with `genres`, and reviews with a `book`.

[codesh=php]
<?php
use Grav\Common\Grav;
use Grav\Framework\Flex\Flex;

/** @var Flex $flex */
$flex = Grav::instance()->get('flex');

// Forward: the objects a relation field of this book points at.
$book = $flex->getObject('kalpa-imperial', 'books');
$author = $book->related('author');         // one object, or null
$translator = $book->related('translator'); // null when the field is empty
$genres = $book->related('genres');         // a collection, in stored order

// Reverse: the books pointing at this author, read from the books index.
$ursula = $flex->getObject('ursula-k-le-guin', 'authors');
$written = $ursula->referencedBy('books');
$translated = $ursula->referencedBy('translations');
$count = count($written); // 3

// A whole list: load every author and genre once, before the loop.
$books = $flex->getDirectory('books')->getCollection()->preloadRelated('author', 'genres');
foreach ($books as $book) {
    $name = $book->related('author')?->getProperty('name');
}
[/codesh]

- **`related($name)`** takes the relation name (the field name, dotted when the field is nested). A single relation returns the object or `null`; a multiple relation returns a collection in the order the keys were stored. All keys load in one batch, and keys of objects that no longer exist are skipped.
- **`referencedBy($inverse)`** takes the reverse name: the field's `inverse:` value, or by default the type of the directory that holds the field. It returns an index of the source objects, found in the source directory's index, so no object loads until you read one. An unknown name throws an `InvalidArgumentException` that lists the valid names.
- **`preloadRelated(...$names)`** loads the targets of those relation fields for every member, one batch per target directory, so `related()` inside the loop reads from memory. It returns the same collection, not a copy. Unknown names are ignored.

None of these check permissions, the same as `$directory->getObject()`: PHP and Twig are trusted code. Outside admin requests (frontend pages and the CLI), the target directory's `site.filter` rules apply to `related()` and the source directory's to `referencedBy()`, as they do for `getCollection()`. Admin2 and authenticated REST API requests count as admin requests, so the filters are skipped there. The [Twig & PHP Reference](/2/advanced/flex/reference#related) has the full signatures.

## The save and delete event contract

There are two families of write events, and knowing which is which saves a lot of confusion.

### Core object events (always fire)

`Grav\Framework\Flex\FlexObject::save()` calls `triggerEvent('onBeforeSave')` before writing and `triggerEvent('onAfterSave')` after. `delete()` does the same with `onBeforeDelete` and `onAfterDelete`. These are mapped to the public Grav event names:

[div class="table-keycol"]

| Internal trigger  | Grav event                  | Fires                        |
| :---------------- | :-------------------------- | :--------------------------- |
| `onBeforeSave`    | `onFlexObjectBeforeSave`    | before the object is written |
| `onAfterSave`     | `onFlexObjectAfterSave`     | after the object is written  |
| `onBeforeDelete`  | `onFlexObjectBeforeDelete`  | before the object is removed |
| `onAfterDelete`   | `onFlexObjectAfterDelete`   | after the object is removed  |

[/div]

These fire on every save and delete regardless of where the write came from (admin, REST API, or your own PHP), which makes `onFlexObjectAfterSave` the right place for side effects like clearing a cache or sending a notification.

[codesh=php]
<?php
public function onFlexObjectAfterSave(Event $event): void
{
    // Only react to one directory.
    $object = $event['object'];
    if ($object->getFlexType() !== 'products') {
        return;
    }

    // ... reindex, notify, invalidate a cache, etc.
}
[/codesh]

### Admin compatibility events (opt-out)

For backward compatibility with plugins written against the classic data flow, the Pages and Users Flex types also fire the generic `onAdminSave` and `onAdminAfterSave` events on save. Each carries an event with `type` set to `flex`, the `directory`, and the `object`. These fire only on the admin site, and only when the directory's `object.compat.events` config is left at its default of `true`.

If a directory does not need that legacy bridge (or an old plugin is misbehaving on your Flex objects), turn it off in the blueprint:

[codesh=yaml]
config:
    object:
        compat:
            events: false
[/codesh]

> [!WARNING]
> During `onAdminSave` you must not replace the object with a different instance. The core throws a `RuntimeException` if the object is switched out, because downstream save logic still holds the original. Modify the object in place instead.

## Deleting objects that others point at

Every relation field has an `on_delete` rule that decides what deleting its target does to the objects pointing at it: `restrict` (the default) blocks the delete, `nullify` removes the key from them, and `cascade` deletes them too. `FlexObject::delete()` applies these rules for you, through a delete plan that is worked out before anything is written.

### How a delete runs

When you call `$object->delete()` (directly, or through Admin2 or the REST API), core goes through these steps:

1. **Plan.** `FlexDeletePlan::create($object)` reads the indexes of every directory with a relation pointing at the object's type, hidden ones (`inverse: false`) included, and only relations of enabled directories. Each object reached through `cascade` is planned the same way in turn, with its own `restrict`, `nullify` and `cascade` relations. A visited set stops data loops and self relations. Nothing is written in this step.
2. **Check.** If any `restrict` relation still points at the object (or at an object the cascade would delete), or the delete would change more than 500 other objects, a `FlexRestrictException` is thrown. No event has fired yet and nothing has been written.
3. **`onFlexDeletePlan`** fires once, with the plan and the object.
4. **Nullify.** Each object that loses a key is saved, which fires its own `onFlexObjectBeforeSave` and `onFlexObjectAfterSave`. A multiple relation loses only the deleted key; a single relation is cleared.
5. **Cascade.** Each cascaded object is deleted after every object pointing at it, which fires its own `onFlexObjectBeforeDelete` and `onFlexObjectAfterDelete`. Cascaded deletes do not plan again, so `onFlexDeletePlan` does not fire for them.
6. **The object itself.** `onFlexObjectBeforeDelete`, the storage delete, then `onFlexObjectAfterDelete`.

So for an object that other objects point at, `onFlexDeletePlan` and the save and delete events of those other objects all fire **before** the object's own `onFlexObjectBeforeDelete`. A delete with nothing pointing at it still fires `onFlexDeletePlan`, just before `onFlexObjectBeforeDelete`.

File storage has no transactions. If a step in 4 or 5 fails, the run stops, the error is logged, and a `RuntimeException` (code 500) names the steps that were done and the one that failed. The object itself is never deleted after a failed step, so no key is left pointing at a deleted object, and deleting it again finishes the job.

### Checking a delete before you run it

`FlexDeletePlan::create()` only reads, so you can use it to find out what a delete would do and to word a confirmation. The REST API does exactly this before it deletes anything.

[codesh=php]
<?php
use Grav\Common\Grav;
use Grav\Framework\Flex\FlexDeletePlan;
use Grav\Framework\Flex\FlexRestrictException;

$author = Grav::instance()->get('flex')->getObject('ursula-k-le-guin', 'authors');

// Work out what the delete would do. Nothing is written.
$plan = FlexDeletePlan::create($author);
foreach ($plan->getBlockers() as $blocker) {
    $relation = $blocker['relation'];
    echo "{$blocker['count']} {$relation->sourceType} point here through {$relation->field}: " . implode(', ', $blocker['keys']) . "\n";
}
// 3 books point here through author: a-wizard-of-earthsea, the-dispossessed, the-left-hand-of-darkness

// Or delete, and handle the refusal.
try {
    $author->delete();
} catch (FlexRestrictException $e) {
    echo $e->getMessage(); // Ursula K. Le Guin can't be deleted while other items point to it.
    echo $e->getReason();  // restricted
    echo $e->getCode();    // 409
}
[/codesh]

[div class="table-keycol"]

| Method | Returns |
| :--- | :--- |
| `isBlocked()` | `true` when a `restrict` relation blocks the delete. |
| `isTooLarge()` | `true` when the delete would change more than `FlexDeletePlan::MAX_WRITES` (500) other objects. |
| `getWriteCount()` | How many other objects the delete updates or deletes. |
| `getBlockers()`, `getNullified()`, `getCascaded()` | One entry per relation: `['relation' => FlexRelation, 'keys' => [...], 'count' => int]`, where `keys` are the source objects. |
| `getDeletes()` | Every object the delete removes: `['type', 'key', 'depth']`, the object itself first at depth 0, then cascaded objects with their depth in the cascade. |
| `getNullifies()` | Every object the delete updates: `['type', 'key', 'changes' => [relation name => removed keys]]`. |
| `check()` | Throws the same `FlexRestrictException` the delete would, without writing anything. |
| `execute()` | Runs steps 2 to 5 above. `FlexObject::delete()` calls it for you, so you rarely need it. |

[/div]

The `relation` in each entry is a `Grav\Framework\Flex\FlexRelation` with public `name`, `sourceType`, `field`, `targetType`, `multiple`, `onDelete` and `inverse` properties.

> [!NOTE]
> Core delete plans never check permissions. The REST API does that on top: it needs `update` on every directory the delete clears a key in and `delete` on every directory it cascades into, a super admin when the delete changes user accounts, and it never clears a relation field the caller can't see. Otherwise it answers 403 `flex_delete_forbidden` before anything is written. PHP code that calls `delete()` is trusted and skips these checks.

### `FlexRestrictException`

`Grav\Framework\Flex\FlexRestrictException` extends `RuntimeException`, always has code `409`, and is thrown before anything is written, in two cases:

[div class="table-keycol"]

| `getReason()` | When | Message |
| :--- | :--- | :--- |
| `restricted` (`FlexRestrictException::RESTRICTED`) | A `restrict` relation points at the object, or at an object the delete would cascade to. | `<label> can't be deleted while other items point to it.` |
| `too_large` (`FlexRestrictException::TOO_LARGE`) | The delete would update or delete more than 500 other objects. | `<label> can't be deleted: it would change more than 500 other items.` |

[/div]

`<label>` is the object's display name from `$directory->getObjectLabel()`. `getBlockers()` returns every blocking relation in the same format as the plan's `getBlockers()` (empty for `too_large`), and `getWrites()` returns how many other objects the delete would have changed. A delete that is blocked and too large at the same time is reported as `restricted`.

Over the REST API these become 409 problem responses with the code `flex_restricted` or `flex_delete_too_large` (see the [Flex Objects API docs](/2/api/endpoints/flex-objects)).

### The `onFlexDeletePlan` event

`onFlexDeletePlan` fires once per top-level delete, after the plan has been checked and before anything is written (step 3 above). The event carries:

[div class="table-keycol"]

| Key | Value |
| :--- | :--- |
| `plan` | The `FlexDeletePlan`. Read the whole delete from `getDeletes()` and `getNullifies()`. |
| `object` | The object being deleted. |

[/div]

The plan can't be changed. What a listener can do is look at the whole delete in one place (to log or archive everything it removes, for example) or stop it: an exception thrown from the listener leaves `delete()` with nothing written.

[codesh=php]
<?php
namespace Grav\Plugin;

use Grav\Common\Plugin;
use Grav\Framework\Flex\FlexDeletePlan;
use RocketTheme\Toolbox\Event\Event;

class LibraryAuditPlugin extends Plugin
{
    public static function getSubscribedEvents(): array
    {
        return [
            'onFlexDeletePlan' => ['onFlexDeletePlan', 0],
        ];
    }

    public function onFlexDeletePlan(Event $event): void
    {
        /** @var FlexDeletePlan $plan */
        $plan = $event['plan'];
        $object = $event['object'];

        if ($object->getFlexType() !== 'books') {
            return;
        }

        foreach ($plan->getDeletes() as $delete) {
            // ['type' => 'books', 'key' => 'the-hobbit', 'depth' => 0], then
            // ['type' => 'reviews', 'key' => 'the-hobbit-marta', 'depth' => 1], ...
            $this->grav['log']->info("Deleting {$delete['type']}/{$delete['key']}");
        }

        foreach ($plan->getNullifies() as $update) {
            // ['type' => 'books', 'key' => 'kalpa-imperial', 'changes' => ['translator' => ['ursula-k-le-guin']]]
        }
    }
}
[/codesh]

> [!TIP]
> To react to each object a delete removes or updates, you don't need `onFlexDeletePlan`: the cascaded deletes and nullify saves fire the usual `onFlexObjectAfterDelete` and `onFlexObjectAfterSave` events. Use `onFlexDeletePlan` when you need the whole delete at once, before any of it happens.

## CLI commands

The plugin ships a few commands that help while you build and maintain a Flex Type.

[codesh=bash]
# Write a starter short-form blueprint to user/blueprints/flex-objects/books.yaml
bin/plugin flex-objects new books --title="Books" --storage=folder --enable

# Check every directory (or one) for blueprint, storage, permission and relation problems
bin/plugin flex-objects doctor
bin/plugin flex-objects doctor books

# Database storage: status, schema steps and reindexing
bin/plugin flex-objects db status
bin/plugin flex-objects db migrate
bin/plugin flex-objects db reindex books

# Move a directory between files and a database
bin/plugin flex-objects migrate-storage books --to=database --dry-run
bin/plugin flex-objects migrate-storage books --to=database --switch

# List, restore and purge the trash of a directory
bin/plugin flex-objects trash list books
bin/plugin flex-objects trash restore books <id>
bin/plugin flex-objects trash purge books --all

# Translated content: how complete each language is, and removing values nothing reads
bin/plugin flex-objects translations status books
bin/plugin flex-objects translations prune books --dry-run
[/codesh]

`new <type>` never overwrites an existing file. `--storage` is `json` (the default, one JSON file), `yaml` (one YAML file) or `folder` (a folder per object, which can hold media), and `--enable` adds the blueprint to the plugin's directory list. The [Quick Start](/2/advanced/flex/quickstart) walks through it. `doctor` is covered in [Troubleshooting](/2/advanced/flex/troubleshooting).

`db` and `migrate-storage` are explained on [Database Storage](/2/advanced/flex/database-storage), `trash` on [Trash](/2/advanced/flex/trash), and `translations` on [Multilingual Collections](/2/advanced/flex/multilingual#from-the-command-line). The trash is built on the same `onFlexDeletePlan` event described above: it reads the finished plan to record what a delete removed and cleared.

### Converting stored data

`convert-data` rewrites a data file from one format to another (JSON and YAML).

[codesh=bash]
bin/plugin flex-objects convert-data --in user/data/products.json --out yaml
[/codesh]

The `--in` (`-i`) option is the path to the source file, and `--out` (`-o`) is the target format. It is handy when you change a directory's storage formatter and need to migrate an existing SimpleStorage file to match.

## Where to go next

- [Storage & Configuration](/2/advanced/flex/custom-types/blueprint-reference#config-data) for the `config.data` block these classes plug into.
- [Permissions](/2/advanced/flex/custom-types/blueprint-reference#permissions) before you expose a plugin-registered directory over the REST API.
- [Relations](/2/advanced/flex/relations) for `type: relation` fields, `on_delete` and reverse names in the blueprint.
- [Frontend Display](/2/advanced/flex/frontend) for the page type that the routing event powers.
