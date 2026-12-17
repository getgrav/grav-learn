---
title: Flex Objects
template: api-collection
taxonomy:
    category: docs
content:
    items: '@self.modules'
---

Endpoints for managing Flex Object directories and their records: the directories overview and per-directory metadata, listing with search, typed filters, sorting and column selection, full CRUD, batch update and delete, export as CSV, JSON or YAML, object counts, the relations between directories (related lists and what a delete would change), the trash of deleted objects (list, show, restore, purge and empty), translations of multilingual collections (the `lang` and `untranslated` parameters, and removing one translation), per-object media, including files added while an object is still being created, and the collection builder that super admins use to create and edit collections. Every route needs `api.access` plus the directory's own permission (`flex.<type>.<action>`, or the groups its blueprint declares). The trash routes need `delete` on the directory (restoring needs `create` instead), and the builder routes need a super admin who may also save the plugin configuration. Where a page describes behavior that is new in Flex Objects 2.0.0, it says so; that version needs Grav 2.2.43 or later and Admin2 2.2.32 or later. The translation parts need Flex Objects 2.1.0, Grav 2.2.47 and API 1.1.42, and say so. Collections that have no permissions of their own use the generic `api.flex-object.<action>` permissions.
