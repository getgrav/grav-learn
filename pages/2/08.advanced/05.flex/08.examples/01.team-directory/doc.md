---
title: Team Directory
taxonomy:
    category: docs
process:
    twig: false
---

# Team Directory

**[Download flex-demo-team.zip](flex-demo-team.zip)**

A staff directory for Larkspur, a made-up company of fourteen people. It is a single directory built from a short-form blueprint, with no `config` block at all, and it shows how much Grav fills in from a few hints on the fields.

![The Team page on the site: people grouped under Engineering, Design and other department headings, each shown as a card with their photo, name, role, office and pronouns](team-site.png)

## What's in the zip

[codesh]
flex-demo-team/
  README.md
  user/blueprints/flex-objects/team.yaml                    the directory
  user/data/flex-objects/team.json                          14 people
  user/data/flex-objects/team-photos/                       their photos
  user/pages/team/flex-objects.md                           the /team page
  user/templates/flex/team/collection/default.html.twig     the list, grouped by department
  user/templates/flex/team/object/card.html.twig            one person in the list
  user/templates/flex/team/object/default.html.twig         one person's page
[/codesh]

Install it as described in [Worked Examples](/2/advanced/flex/examples#installing-an-example). It adds a `team` directory and a `/team` page.

## The blueprint

The top of `team.yaml`:

[codesh=yaml]
title: Team
description: The people behind the company, with their role, department and office.
type: flex-objects

icon: users
label: '{{ object.name }}'
export: true
[/codesh]

`icon` gives the sidebar entry its icon, `label` is the heading of the edit screen, and `export: true` adds CSV, JSON and YAML downloads. The fields carry the rest:

[codesh=yaml]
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
      list: { width: 8, label: Live }

    photo:
      type: file
      label: Photo
      destination: 'user://data/flex-objects/team-photos'
      multiple: false
      accept:
        - 'image/*'
      list: { width: 8, label: '' }

    name:
      type: text
      label: Name
      validate:
        required: true
      list: link
      search: true

    role:
      type: text
      label: Role
      list: true
      search: true

    department:
      type: select
      label: Department
      options:
        engineering: Engineering
        design: Design
        support: Customer Support
        sales: Sales
        operations: Operations
      validate:
        required: true
      list: true

    email:
      type: email
      label: Email
      list: true
      search: true

    office:
      type: select
      label: Office
      options:
        denver: Denver
        lisbon: Lisbon
        remote: Remote
      list: true

    started:
      type: date
      label: Start date

    pronouns:
      type: text
      label: Pronouns
      filter: false

    bio:
      type: textarea
      label: Short bio
      rows: 4
[/codesh]

What each hint does here:

- `list: { width: 8, label: Live }` makes Published a narrow column headed **Live**.
- `list: { width: 8, label: '' }` on photo makes a narrow column with no heading. A column for a file field shows a thumbnail of the image, see [Image columns](/2/advanced/flex/administration#image-columns).
- `destination` on photo puts every photo in one shared folder. The whole team is stored in one JSON file, so there is no folder per person to keep them in.
- `list: link` makes Name the column that opens the editor.
- `list: true` on role, department, email and office gives four more columns.
- `search: true` on name, role and email is what the search box looks in.
- `filter: false` on pronouns keeps it out of the filter bar. Start date and Short bio aren't columns, but they still get filters: a date range and a "contains" match.

From this, Grav also writes the storage (`user/data/flex-objects/team.json`), the sidebar entry at `/admin/flex-objects/team`, and a `flex.team` permission group.

## In Admin2

![The Team list in Admin2, filtered by Department and Office with the filters shown as chips, and sorted by name](team-list-filtered.png)

Things to try:

- Filter by **Department** (pick two) and **Office**. The address bar now holds the filter, for example `/admin/flex-objects/team?filters[department][in]=engineering,design&filters[office]=remote`, so you can bookmark it.
- Filter **Start date** from 2020 onwards and sort by Name.
- Click a **Live** toggle in a row to unpublish someone straight from the list.
- Tick a few rows and use **Set** to move them all to another office.
- **Export** as CSV with a filter applied: only the filtered people are exported.
- Open the column chooser and add **Start date** as a column.

![The Team editor in Admin2, with the person's name as the heading and fields for Published, Photo, Name, Role, Department, Email, Office, Start date, Pronouns and Short bio](team-edit.png)

## On the site

The page `user/pages/team/flex-objects.md` uses the flex-objects page type:

[codesh=yaml]
---
title: Our Team
flex:
  directory: team
---
[/codesh]

`/team` renders the collection template, `flex/team/collection/default.html.twig`. It keeps published people, sorts them by name, and groups them under each department. The department names are read from the blueprint, so they are written down only once:

[codesh=twig]
{% set base = grav.page.url %}
{% set people = collection.filterBy({ published: true }).sort({ name: 'ASC' }) %}

{# The department and office names come from the blueprint, so the template never repeats them. #}
{% set fields = collection.getFlexDirectory().getBlueprint().get('form/fields') %}
{% set departments = fields.department.options %}

<div class="team-directory">
  {% for value, label in departments %}
    {% set members = people.filterBy({ department: value }) %}
    {% if members|length %}
      <section>
        <h2>{{ label|e }} <small>{{ members|length }}</small></h2>
        <div class="team-grid">
          {% for person in members %}
            {% render person layout: 'card' with { base: base, offices: fields.office.options } %}
          {% endfor %}
        </div>
      </section>
    {% endif %}
  {% endfor %}
</div>
[/codesh]

Each person is rendered with the `card` layout, `flex/team/object/card.html.twig`, which gets the page URL and the office names passed in:

[codesh=twig]
{%- set file = object.photo ? object.photo|first : null -%}
{%- set photo = file ? object.getMediaField('photo')[file.name] : null -%}
<div class="team-card">
  {% if photo %}<img class="team-photo" src="{{ photo.cropZoom(160, 160).url|e }}" alt="" width="80" height="80">{% endif %}
  <h3><a href="{{ base }}/id:{{ object.key|e('url') }}">{{ object.name|e }}</a></h3>
  <p>{{ object.role|e }}</p>
  <p class="team-meta">
    {{ offices[object.office] ?? object.office|e }}
    {% if object.pronouns %} &middot; {{ object.pronouns|e }}{% endif %}
  </p>
</div>
[/codesh]

The `photo` field stores its file by path, so the card takes the first (and only) entry and looks the image up by name in the field's media, `getMediaField('photo')`, which reads the field's `destination` folder. `cropZoom(160, 160)` makes a square copy in Grav's image cache, sized for a sharp 80-pixel circle on high-density screens. The photos are CC0 avatars from DiceBear's notionists style, by Zoish.

A name links to `/team/id:<key>`, which the same page renders with the `default` object layout. That template checks `object.published` itself, so an unpublished person's page says they aren't listed instead of showing their details.

> [!NOTE]
> The sample data uses readable keys (`maya-okafor`), which make tidy URLs. People added through Admin2 get a random 32-character key instead.

## Through the API

With an API token (see the [API docs](/2/api)):

[codesh=bash]
# Engineers and designers in the Denver office, name and role only
curl -g -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/team?filters[department][in]=engineering,design&filters[office]=denver&fields=name,role"

# Everyone who started in 2020 or later, oldest first
curl -g -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/team?filters[started][from]=2020-01-01&sort=started&order=asc"

# The filtered list as CSV
curl -g -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/team/export?format=csv&filters[department]=support" -o support.csv
[/codesh]

## Make it your own

- Add a `photo` field. A single JSON file can't hold per-person media, so switch the directory to one folder per person (see [Choosing the storage](/2/advanced/flex/custom-types#choosing-the-storage)).
- Add a `manager` field with `type: relation` and `to: team`, so people can point at each other. See [Relations](/2/advanced/flex/relations).
- Grant a group `flex.team.list`, `flex.team.read` and `flex.team.update` so office managers can keep it current without being super admins.
