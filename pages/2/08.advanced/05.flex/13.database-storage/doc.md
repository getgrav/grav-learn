---
title: Database Storage
taxonomy:
    category: docs
process:
    twig: false
---

# Database Storage

> [!NOTE]
> **Coming in this release.** Database storage is part of Flex Objects 2 and is still being finished. This page will be filled in when it lands.

Flex Objects 2 adds a database storage for directories that outgrow files: SQLite by default, or MySQL, MariaDB or PostgreSQL, with a command to move a directory between files and a database in either direction. Until then, a directory's objects live in files as described in [How Flex Works](/2/advanced/flex/concepts#flex-storage), and [index fields](/2/advanced/flex/relations#index-fields) keep filtering and sorting quick on larger directories.
