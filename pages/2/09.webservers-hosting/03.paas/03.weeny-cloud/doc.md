---
title: Weeny Cloud
menu: Weeny Cloud
visible: true
taxonomy:
    category: docs
---
# Weeny Cloud

Weeny Cloud deploys Grav 2.x with the official Grav Docker image on PHP 8.4. The deployment includes Admin Next and starts on a private HTTPS address.

[![Deploy Grav 2 on Weeny Cloud](https://weeny.cloud/deploy-on-weeny-cloud.svg)](https://weeny.cloud/deploy/grav)

## Set up Grav 2

1. Select **Deploy on Weeny Cloud** above and complete the deployment.
2. Open `/admin` on the private HTTPS address and follow the Admin Next setup to create your first administrator.
3. Publish a test page and open it at the site address while signed in to Weeny Cloud.
4. When the site is ready for visitors, run `weeny allow grav everyone` on your Weeny Cloud server to make its HTTPS route public.

## Storage and backups

The deployment stores the Grav installation in `/data/grav/site` on the server. The `user/` directory holds your Markdown pages, configuration, accounts, plugins, and themes. These files persist across container restarts. Back up `/data/grav/site` before upgrading Grav or its plugins.

The [Weeny Cloud Grav recipe](https://weeny.cloud/recipes/grav) also covers deployment using Docker Compose.
