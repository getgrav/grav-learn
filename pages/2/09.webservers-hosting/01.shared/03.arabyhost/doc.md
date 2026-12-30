---
title: ArabyHost
visible: true
taxonomy:
    category: docs
---
# ArabyHost

[ArabyHost](https://arabyhost.com/en/web-hosting/) is a hosting company in Cairo, Egypt, for Arabic-speaking customers. Its shared web hosting runs cPanel on LiteSpeed. Every web hosting plan has the PHP versions that Grav 2 needs, and Grav's own `.htaccess` works as it is: clean URLs are on, and direct requests for files in `user/config`, `user/accounts`, `system` and `vendor` get a 403.

## Install Grav

1. Download **Grav core + Admin plugin** from [getgrav.org/download](https://getgrav.org/download).
2. In cPanel, open **File Manager**, enter the folder of your domain (`public_html` for the main one), upload the ZIP and extract it there.
3. Turn on **Settings > Show Hidden Files (dotfiles)**, then move everything inside the extracted `grav-admin` folder up one level, `.htaccess` included. Delete the ZIP and the empty folder.
4. Choose the PHP version, as described below, and open your domain. Every page leads to the admin's setup page until an administrator account exists, so create yours straight away.

## Choose the PHP version last

Grav 2 needs PHP 8.3 or newer. In cPanel, open **MultiPHP Manager**, tick the domain and choose PHP 8.4.

Do this after the files are in place. cPanel writes the version into the `.htaccess` of the domain's folder, and Grav's own `.htaccess` replaces that file. If you chose the version first, the site goes back to the server's default and answers with `Your Composer dependencies require a PHP version ">= 8.3.0"`. Choosing the version again brings it back.

## Update Grav

SSH comes with some plans only. On the others, update Grav and its plugins from the admin.
