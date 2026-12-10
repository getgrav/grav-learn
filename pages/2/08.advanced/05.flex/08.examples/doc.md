---
title: Worked Examples
taxonomy:
    category: docs
process:
    twig: false
---

# Worked Examples

Three complete examples, each a zip you can download, install on a test site and take apart. They go from a single directory to several linked ones, and each includes blueprints, realistic sample data, Twig templates, pages and a `README.md` saying what to look at.

[div class="table-keycol"]

| Example | What it shows | Download |
| :--- | :--- | :--- |
| [Team directory](/2/advanced/flex/examples/team-directory) | One short-form blueprint with field hints, a label, an icon and export; Admin2 filters; a frontend list grouped by department with a page per person. | [flex-demo-team.zip](/2/advanced/flex/examples/team-directory/flex-demo-team.zip) |
| [Library](/2/advanced/flex/examples/library) | Authors, books, genres and reviews, linked by relations with each `on_delete` rule; index fields; `related()`, `referencedBy()` and `preloadRelated()` in Twig; `include=` and `/related` in the API; the trash, and moving the books to database storage. | [flex-demo-library.zip](/2/advanced/flex/examples/library/flex-demo-library.zip) |
| [Events](/2/advanced/flex/examples/events) | Events with a venue and speakers: date and choice filters, a page template that splits upcoming and past events, and pages for venues and speakers listing their events. | [flex-demo-events.zip](/2/advanced/flex/examples/events/flex-demo-events.zip) |

[/div]

All three need **Grav 2.2.43**, **Flex Objects 2.0.0** and **Admin2 2.2.32** or later. The frontend templates were written against the Quark2 theme but use their own small styles, so they work with most themes.

## Installing an example

Every zip has the same layout:

[codesh]
flex-demo-team/
  README.md
  user/
    blueprints/flex-objects/   the directories
    data/flex-objects/         sample data
    pages/                     the pages that show it
    templates/                 Twig templates
[/codesh]

1. Unzip it and copy the inner `user` folder over your site's `user` folder. It only adds files, but check first that your site doesn't already have directories or pages with the same names (each example's page lists them).
2. Open **Collections** in Admin2 and click **Enable** on each of the example's directories under **Available**.
3. Add `extra_site_twig_path: 'user://templates'` to `user/config/plugins/flex-objects.yaml`, so Flex finds the templates in `user/templates`.
4. Run `bin/grav clear`, then `bin/plugin flex-objects doctor` to check the result.

> [!TIP]
> Use a test site. The examples are meant to be explored, edited and deleted from, and the library one is most instructive when you try deleting things.

To remove an example, delete the files it added, take its directories out of the `directories` list in `user/config/plugins/flex-objects.yaml`, and run `bin/grav clear`.
