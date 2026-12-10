---
title: Flex Objects
template: api-collection
taxonomy:
    category: docs
content:
    items: '@self.modules'
---

Endpoints for managing Flex Object directories and their records: the directories overview and per-directory metadata, listing with search, typed filters, sorting and column selection, full CRUD, batch update and delete, export as CSV, JSON or YAML, object counts, the relations between directories (related lists and what a delete would change), and per-object media, including files added while an object is still being created. Every route needs `api.access` plus the directory's own permission (`flex.<type>.<action>`, or the groups its blueprint declares). Where a page describes behavior that is new in Flex Objects 2.0.0, it says so; that version needs Grav 2.2.43 or later and Admin2 2.2.32 or later.
