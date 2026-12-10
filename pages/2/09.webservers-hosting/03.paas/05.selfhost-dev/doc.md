---
title: Selfhost.dev
menu: Selfhost.dev
visible: true
taxonomy:
    category: docs
---
# Selfhost.dev

[Selfhost.dev](https://selfhost.dev) runs open source apps on a dedicated server it provisions and manages, with HTTPS. It has a one-click template for Grav 2 with the admin panel.

[![Deploy on Selfhost.dev](https://selfhost.dev/logos/deploy-on-selfhost.svg)](https://selfhost.dev/deploy/grav/?utm_source=grav&utm_medium=docs&utm_campaign=oss_partnerships)

To deploy Grav:

1. Open the [Grav template](https://selfhost.dev/deploy/grav/?utm_source=grav&utm_medium=docs&utm_campaign=oss_partnerships) and press Launch Grav
2. Keep the username `admin` or choose another, and set a password of 12 or more characters with a digit, a lowercase and an uppercase letter
3. When the console reads Running, open `https://<your address>/admin` and sign in with that login
4. Set your real email in your profile; the account starts with a placeholder

The template runs linuxserver's Grav image pinned to an exact release, which contains Grav and the admin panel. The admin account is created with Grav's CLI before nginx starts, so the first-admin page is never open to a visitor, and registration stays off. Pages, accounts, configuration, themes and plugins live on one persistent volume and are kept across restarts. The email plugin is not configured, so password resets do not send until you add mail settings.
