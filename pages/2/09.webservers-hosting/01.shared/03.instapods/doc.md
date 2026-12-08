---
title: InstaPods
menu: InstaPods
visible: true
taxonomy:
    category: docs
---
# InstaPods

[InstaPods](https://instapods.com/apps/grav/) is an app hosting platform. Each site runs in its own Linux container (a "pod") with HTTPS, SSH access, a web terminal and daily backups. Grav 2 is available as a 1-Click app, preinstalled on PHP 8.3 and nginx, and runs on the smallest plan (Launch: $3/month, 1 shared vCPU, 512MB RAM, 10GB storage).

[![Deploy on InstaPods](https://instapods.com/deploy-button.svg)](https://app.instapods.com/dashboard/pods/create?app=grav)

## Install Grav

1. Select **Deploy on InstaPods** above, or choose **Grav** in the app list when you create a pod, and deploy it. The pod is ready in under a minute.
2. Your pod's administrator account is created before the site goes online, so nobody can claim the admin setup page before you. The username and password are shown in the InstaPods dashboard and sent in your welcome email. They are also saved on the pod and you can read them with `sudo cat /opt/grav/.tokens`.
3. Open `/admin` on your pod's address and sign in. Change the password, and replace the account email (it starts as `admin@example.com`) from your profile.

The nginx site configuration is based on Grav's own `webserver-configs/nginx.conf`, with its security rules unchanged, so clean URLs work and the files under `user`, `system`, `cache` and `logs` are not served.

## Files and SSH

Grav is installed in `/opt/grav/site`. Your pages are in `/opt/grav/site/user/pages` and your configuration is in `/opt/grav/site/user/config`. You can edit them in the admin, over SSH or in the web terminal. `bin/gpm` and `bin/grav` only run from the site root, so `cd /opt/grav/site` first.

## Custom domain

Add your domain to the pod in the InstaPods dashboard, and the pod serves it with HTTPS. Grav builds its links from the address it is visited on, so there is nothing to change for the site itself. Password-reset emails link to the pod's original address. To change that, go to **Plugins > Login > Security** in the admin and set **Site Host** to your domain.

Grav sends no email until you configure the Email plugin with an SMTP server.

## Updates and backups

When a new Grav release is out, the **Update** button on the pod installs it along with the bundled plugins. If the site does not come back up afterwards, the update rolls back to the previous version. You can also update from the admin through Grav's package manager.

Everything under `/opt/grav/site/user` (pages, media, configuration, accounts, themes and plugins) is included in the pod's daily backups.
