---
title: turbopress
visible: true
taxonomy:
    category: docs
---
# turbopress

[turbopress](https://turbopress.io/en/web-hosting/) is a hosting company in Dresden, Germany. Its web hosting runs Plesk on LiteSpeed, with PHP 8.3 to 8.6 to choose from, so every version on offer runs Grav 2. Grav's own `.htaccess` needs no changes: clean URLs work, and requests for configuration, account, log and backup files get a 403.

## Install Grav

1. In Plesk, open **Websites & Domains**, select your domain and click **SSL/TLS Certificates** on the **Dashboard** tab. If there is no certificate yet, install the free one from Let's Encrypt. HTTP requests are redirected to HTTPS.
2. Download **Grav core + Admin plugin** from [getgrav.org/downloads](https://getgrav.org/downloads).
3. Open **Files** and go to the document root of your domain (`httpdocs` for the main one). Click **+ > Upload File** and choose the ZIP. Then open the menu at the end of its row and click **Extract Files**.
4. Open the extracted `grav-admin` folder, tick the box in the table header to select everything and click **Move**. Hidden files such as `.htaccess` are shown and selected too. Pick the document root in the dialog, because the home directory is preselected, and confirm with **OK**.
5. Go back to the document root and remove the ZIP, the empty `grav-admin` folder and the placeholder `index.html`.
6. Open your domain. Until an administrator account exists, every page leads to the setup form and anyone can fill it in, so create your account straight away. If you still see the placeholder page, reload without the browser cache.

## Choose the PHP version

New domains start with PHP 8.5, so you can skip this step. To change the version, open **Websites & Domains**, select the domain and click **PHP** under **Dev Tools** on the **Dashboard** tab.

You can do this before or after uploading Grav. Plesk keeps the version outside `.htaccess`, so Grav's file does not overwrite it.

## Install over SSH

SSH access depends on the plan; the web hosting plans include it. Log in with your SSH client or open **Dev Tools > SSH Terminal** in Plesk, then run this in the document root of a new domain:

[codesh=bash]
cd ~/httpdocs
curl -L -o grav-admin.zip https://getgrav.org/download/core/grav-admin/latest
unzip -q grav-admin.zip
mv grav-admin/* grav-admin/.[!.]* .
rm -r grav-admin grav-admin.zip index.html
[/codesh]

Open your domain and create the administrator account, as in step 6 above. In an SSH session, `php` is the version you chose in Plesk for the folder you are in.

## Update Grav

In the admin, the **Updates** box on the **Dashboard** has **Upgrade Grav** for the core and **Update All** for plugins and themes. Reload the page afterwards and check the version at the bottom of the sidebar. Over SSH, run `bin/gpm selfupgrade` and `bin/gpm update` in the folder of your Grav site.
