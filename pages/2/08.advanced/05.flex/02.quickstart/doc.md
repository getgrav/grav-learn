---
title: Quickstart
taxonomy:
    category: docs
process:
    twig: false
---

# Quickstart

This page takes you from an empty site to a working custom directory in about ten minutes. You will write a short blueprint for a list of recipes, switch it on, add a few recipes in **Admin2**, and show them on the site with a list page and a page for each recipe.

You need **Grav 2.2.43** or later, **Admin2 2.2.32** or later and **Flex Objects 2.0.0** or later.

> [!NOTE]
> New to the terms? A **directory** (also called a **type**) is one collection of records described by a blueprint. **Recipes** will be a directory, and each recipe in it is an **object**. [How Flex Works](/2/advanced/flex/concepts) explains the model in full.

## Step 1: Install Flex Objects

[codesh=bash]
bin/gpm install flex-objects
[/codesh]

Admin2 sites usually have it already. Check under **Plugins** that **Flex Objects** is enabled.

## Step 2: Write the blueprint

Let the plugin write a starter blueprint:

[codesh=bash]
bin/plugin flex-objects new recipes
[/codesh]

This creates `user/blueprints/flex-objects/recipes.yaml` with a published toggle, a name and a description. Open it, give it the `utensils` icon, turn on `export`, and add a course and a cooking time, so it reads:

[codesh=yaml]
title: Recipes
description: ''
type: flex-objects
icon: utensils
label: '{{ object.name }}'
export: true
trash: true
form:
  validation: loose
  fields:
    published:
      type: toggle
      label: Published
      default: 1
      options:
        1: PLUGIN_ADMIN.YES
        0: PLUGIN_ADMIN.NO
      validate:
        type: bool
      list: true
    name:
      type: text
      label: Name
      validate:
        required: true
      list: link
      search: true
    course:
      type: select
      label: Course
      options:
        starter: Starter
        main: Main
        dessert: Dessert
      list: true
    minutes:
      type: number
      label: Time (minutes)
      list: true
    description:
      type: textarea
      label: Description
      search: true
[/codesh]

That is the whole directory. There is no storage, menu or permissions block, because Grav fills those in:

- The recipes are stored in one JSON file, `user/data/flex-objects/recipes.json`.
- `list:` makes a field a column in the Admin2 list. `list: link` makes the name open the editor.
- `search: true` makes the list's search box look in that field.
- `icon` and `title` become the sidebar entry, and `label` is the heading of the edit screen.
- `export: true` adds CSV, JSON and YAML downloads.
- `trash: true` (already in the starter file) keeps a deleted recipe for 30 days so it can be restored. See [Trash](/2/advanced/flex/trash).
- A `flex.recipes` permission group appears in the group and user editors, so you can give editors access.

[Creating a Custom Type](/2/advanced/flex/custom-types) lists every hint and what Grav does when you leave it out.

> [!TIP]
> `bin/plugin flex-objects new` also takes `--title="Family Recipes"`, `--storage=yaml` (one YAML file) or `--storage=folder` (a folder per recipe, which lets each one keep its own images), and `--enable` to switch the directory on in the same step.

## Step 3: Switch it on and check it

Open **Collections** in the Admin2 sidebar. Your blueprint is listed under **Available**. Click **Enable**.

![The Admin2 Collections page, with a card for each enabled directory and an Available section listing a blueprint that is not switched on yet, with an Enable button](/2/advanced/flex/administration/collections-overview.png)

Enabling adds the blueprint to `user/config/plugins/flex-objects.yaml`. You can do the same by hand:

[codesh=yaml]
directories:
  - 'blueprints://flex-objects/pages.yaml'
  - 'blueprints://flex-objects/user-accounts.yaml'
  - 'blueprints://flex-objects/user-groups.yaml'
  - 'blueprints://flex-objects/recipes.yaml'
[/codesh]

Then ask the doctor whether the blueprint is sound:

[codesh=bash]
bin/plugin flex-objects doctor recipes
[/codesh]

It should end with `0 errors`. An info note telling you to grant `flex.recipes.list` to a group is normal: until you do, only super admins can see the directory.

## Step 4: Add some recipes

**Recipes** now has its own entry in the Admin2 sidebar. Click it, then **Add**. The form has the four fields from the blueprint, with Name required. Save two or three recipes and go back to the list.

The list has columns for Published, Name, Course and Time, a search box that looks in the name and description, filters for each field (Course is a choice, Time a number range, Published yes or no), and an **Export** button.

> [!NOTE]
> Objects created in Admin2 or through the API get a random 32-character key, such as `5b0c6f2e…`. If you import data yourself you can use readable keys like `carrot-soup`, which make nicer URLs.

## Step 5: Show them on the site

A directory needs two small Twig templates to appear on the site: one for the list and one for a single object. Keep them in `user/templates`, where updates never touch them, and tell Flex to look there by adding this line to `user/config/plugins/flex-objects.yaml`:

[codesh=yaml]
extra_site_twig_path: 'user://templates'
[/codesh]

The list, in `user/templates/flex/recipes/collection/default.html.twig`:

[codesh=twig]
{% set base = grav.page.url %}
<ul class="recipes">
  {% for recipe in collection.filterBy({ published: true }).sort({ name: 'ASC' }) %}
    <li>
      <a href="{{ base }}/id:{{ recipe.key }}">{{ recipe.name }}</a>
      ({{ recipe.minutes }} minutes)
    </li>
  {% endfor %}
</ul>
[/codesh]

One recipe, in `user/templates/flex/recipes/object/default.html.twig`:

[codesh=twig]
<article class="recipe">
  <h2>{{ object.name }}</h2>
  <p>{{ object.minutes }} minutes</p>
  <p>{{ object.description|nl2br }}</p>
</article>
[/codesh]

Now create the page that shows them, `user/pages/recipes/flex-objects.md`:

[codesh=yaml]
---
title: Recipes
flex:
  directory: recipes
---
[/codesh]

Clear the cache:

[codesh=bash]
bin/grav clear
[/codesh]

Visit `/recipes` for the list of published recipes. Each name links to `/recipes/id:<key>`, which the same page renders with the object template.

> [!IMPORTANT]
> Inside a Flex template, use `grav.page.url` for the address of the current page. The plain `page` variable isn't available there, so `page.url` comes out empty.

> [!TIP]
> To drop a list into the content of an ordinary page instead, use the shortcode: `[flex-objects collection="recipes" /]`. It renders the same collection template. See [Displaying Flex Content](/2/advanced/flex/frontend).

## The bundled Contacts sample

The plugin ships a **Contacts** blueprint with 500 sample contacts, if you'd like something with more data to click around. Enable **Contacts** under **Collections > Available**, then copy the sample data into place:

[codesh=bash]
cp user/plugins/flex-objects/data/flex-objects/contacts.json user/data/flex-objects/contacts.json
bin/grav clear
[/codesh]

## Next steps

- **[Worked examples](/2/advanced/flex/examples)**: download a team directory, a library with authors, books, genres and reviews, or an events site, and take them apart.
- **[Relations](/2/advanced/flex/relations)**: link one directory to another.
- **[Creating a Custom Type](/2/advanced/flex/custom-types)**: every field hint, and the full blueprint format for when you need more control.
- **[Displaying Flex Content](/2/advanced/flex/frontend)**: templates, layouts, the shortcode and the flex-objects page type.
