---
title: Events
taxonomy:
    category: docs
process:
    twig: false
---

# Events

**[Download flex-demo-events.zip](flex-demo-events.zip)**

An events listing for a made-up web community on the Front Range: talk nights, workshops and meetups, each at a venue with one or more speakers. It is the kind of thing people build Flex directories for, and it shows date filters, an index on the start time, a page template that queries Flex itself, and venue and speaker pages that list their events.

![The events page on the site: format links at the top, then upcoming events grouped by month, each row with its date and time, title, format, venue, price and speakers](events-site.png)

## What's in the zip

[codesh]
flex-demo-events/
  README.md
  user/blueprints/flex-objects/events.yaml        events, with a venue and speakers
  user/blueprints/flex-objects/venues.yaml        venues
  user/blueprints/flex-objects/speakers.yaml      speakers
  user/data/flex-objects/                         12 events, 5 venues, 8 speakers
  user/pages/events/events.md                     /events, with its own page template
  user/pages/events/venues/flex-objects.md        /events/venues
  user/pages/events/speakers/flex-objects.md      /events/speakers
  user/templates/events.html.twig                 the events page template
  user/templates/partials/events-style.html.twig  shared styles
  user/templates/flex/events/object/              an event as a row, and an event's page
  user/templates/flex/venues/                     venue list and venue page
  user/templates/flex/speakers/                   speaker list and speaker page
[/codesh]

Install it as described in [Worked Examples](/2/advanced/flex/examples#installing-an-example), enabling all three directories. The `extra_site_twig_path` setting matters here: the events page template lives in `user/templates` too.

The sample events run from October 2026 to May 2027. Whatever is before today shows under "Past events". One event is unpublished, one is cancelled and one is sold out, so you can see how each is handled.

## The blueprint

The events fields, from `events.yaml`:

[codesh=yaml]
    starts:
      type: datetime
      label: Starts
      validate:
        required: true
      index: true
      list: true

    format:
      type: select
      label: Format
      default: talk-night
      options:
        talk-night: Talk night
        workshop: Workshop
        meetup: Meetup
        conference: Conference day
      index: true
      list: true

    status:
      type: select
      label: Status
      default: scheduled
      options:
        scheduled: Scheduled
        sold-out: Sold out
        cancelled: Cancelled
      list: true

    venue:
      type: relation
      to: venues
      label: Venue
      on_delete: restrict
      validate:
        required: true
      list: true

    speakers:
      type: relation
      to: speakers
      multiple: true
      label: Speakers
      on_delete: nullify
      list: true
[/codesh]

- `starts` and `format` have `index: true`, because the site sorts by one and filters by the other on every visit.
- A venue with events can't be deleted (`restrict`); cancel or move the events first.
- Deleting a speaker takes them off their events (`nullify`) and keeps the events.

## In Admin2

![The Events list in Admin2 with the filter panel open, offering a Starts date range and Format choices among other filters](events-list.png)

- Filter **Starts** from the first of next month to the end of it: that month's events. Add **Format** to narrow it to workshops.
- Filter by **Venue** or **Speakers** with the pickers.
- Edit **The Foundry** venue: its events are listed under the form. Try deleting it: it's refused, because events are booked there.
- Delete a speaker: the confirmation lists the events that lose them.
- **Export** the filtered list, for a printed programme or a newsletter.

## On the site

`/events` is an ordinary page with its own template, `user/templates/events.html.twig`, used because the page file is `events.md`. It loads the directory itself, so the page can mix its own content with upcoming and past events, a format filter and the event detail view:

[codesh=twig]
{% extends 'partials/base.html.twig' %}

{% block content %}
  {% set flex = grav.get('flex') %}
  {% set directory = flex.directory('events') %}
  {% set urls = {
    events: page.url,
    venues: grav.pages.find('/events/venues').url ?? page.url,
    speakers: grav.pages.find('/events/speakers').url ?? page.url
  } %}

  {% include 'partials/events-style.html.twig' %}

  {% set id = uri.param('id') %}
  {% set event = id ? directory.object(id) : null %}

  {% if event and event.published %}
    {% render event layout: 'default' with { urls: urls } %}

  {% else %}
    {{ page.content|raw }}

    {% set format = uri.query('format') %}
    {% set formats = directory.blueprint.get('form/fields/format/options') %}
    {% set now = 'now'|date('Y-m-d H:i') %}

    {# `format` is an index field, so this filter runs on the events index. #}
    {% set events = directory.collection.filterBy({ published: true }) %}
    {% if format %}
      {% set events = events.filterBy({ format: format }) %}
    {% endif %}

    {# One batch for every venue and speaker on the page, instead of one read per event. #}
    {% set events = events.sort({ starts: 'ASC' }).preloadRelated('venue', 'speakers') %}

    <div class="events-formats">
      <a href="{{ urls.events }}" class="{{ format ? '' : 'active' }}">Everything</a>
      {% for value, label in formats %}
        <a href="{{ urls.events }}?format={{ value|e('url') }}" class="{{ value == format ? 'active' }}">{{ label|e }}</a>
      {% endfor %}
    </div>

    <h2>Coming up</h2>
    {% set month = null %}
    {% for event in events|filter(e => e.starts >= now) %}
      {% if event.starts|date('F Y') != month %}
        {% set month = event.starts|date('F Y') %}
        <h3>{{ month }}</h3>
      {% endif %}
      {% render event layout: 'row' with { urls: urls, formats: formats } %}
    {% else %}
      <p>Nothing scheduled yet. Check back soon.</p>
    {% endfor %}

    {% set past = events|filter(e => e.starts < now)|reverse %}
    {% if past|length %}
      <h2>Past events</h2>
      {% for event in past %}
        {% render event layout: 'row' with { urls: urls, formats: formats } %}
      {% endfor %}
    {% endif %}
  {% endif %}
{% endblock %}
[/codesh]

A few things worth noticing:

- This is a page template, so `page` and `uri` are available. The Flex templates it renders don't get them, which is why it passes `urls` down.
- Admin2 stores a `datetime` field as text like `2027-03-11 18:30`, so comparing it with `'now'|date('Y-m-d H:i')` splits upcoming from past without any date parsing.
- The format names are read from the blueprint, so adding a format there adds it to the page.

The venues and speakers pages use the flex-objects page type, and their templates go the other way along the relations. A venue lists its upcoming events:

[codesh=twig]
{% set events = object.referencedBy('events').filterBy({ published: true }).sort({ starts: 'ASC' }) %}
[/codesh]

And the speaker list counts each speaker's published events. `speakers` on an event is a list of keys, and `referencedBy()` finds every event whose list holds this speaker:

[codesh=twig]
{% for speaker in collection.sort({ name: 'ASC' }) %}
  {% set count = speaker.referencedBy('events').filterBy({ published: true })|length %}
  <li>{{ speaker.name|e }} ({{ count }} {{ count == 1 ? 'event' : 'events' }})</li>
{% endfor %}
[/codesh]

`referencedBy()` doesn't hide unpublished events by itself, which is why both filter on `published`.

## Through the API

[codesh=bash]
# Events in March 2027, in order (a date-only "to" includes the whole day)
curl -g -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/events?filters[starts][from]=2027-03-01&filters[starts][to]=2027-03-31&sort=starts&order=asc"

# Published workshops and meetups that are still on sale
curl -g -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/events?filters[format][in]=workshop,meetup&filters[status]=scheduled&filters[published]=yes"

# Every event one speaker is part of
curl -g -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/events?filters[speakers]=sofia-delgado"

# One event with its venue and speakers included
curl -H "X-API-Token: $TOKEN" \
  "https://example.com/api/v1/flex-objects/events/flat-file-sites-workshop?include=venue,speakers"
[/codesh]

## Make it your own

- Add an `ends` datetime and show the time range on each row.
- Add a `tickets_url` field and a "Book" button that hides when `status` is `sold-out`.
- Add a `series` relation, so recurring talk nights can be listed together.
- Give a group `flex.events.*` so organisers can add events without access to venues.
