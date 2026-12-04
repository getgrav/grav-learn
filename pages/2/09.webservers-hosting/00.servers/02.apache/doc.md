---
title: Apache
taxonomy:
    category: docs
description: How to run Grav on Apache, the AllowOverride requirement that makes the bundled .htaccess work, the RewriteBase setting for subfolder installs, and the security rules Grav ships.
---
# Apache

*Apache* is the most widely deployed HTTP server and the default on the majority of shared hosts. Grav is designed to run on Apache out of the box: every release ships an `.htaccess` file in the site root that handles URL rewriting and blocks direct access to private folders, so in most cases there is nothing to configure beyond making sure Apache is allowed to read that file.

## Requirements

To run Grav on Apache you need:

* `apache2` with the `mod_rewrite` module enabled (`sudo a2enmod rewrite`)
* PHP 8.3 or newer (Grav 2's minimum) available to Apache, either through `mod_php`, or (recommended) `php-fpm` via `mod_proxy_fcgi` (`sudo a2enmod proxy_fcgi setenvif && sudo a2enconf php8.3-fpm` on Debian and Ubuntu)
* `mod_headers` (`sudo a2enmod headers`) for the cache header on content-hashed bundles; without it Apache skips that block and everything else still works

## Enable .htaccess overrides

Apache only reads the bundled `.htaccess` when `AllowOverride` is set to `All` for your document root. This is the single most common reason Grav's rewrite and security rules do not take effect. In your virtual host (or the relevant `<Directory>` block), set:

[codesh=apache]
<Directory /var/www/grav>
    AllowOverride All
    Require all granted
</Directory>
[/codesh]

Then reload Apache:

[codesh=bash]
sudo systemctl reload apache2   # or: sudo apachectl graceful
[/codesh]

If you cannot enable `AllowOverride` (for example on a locked-down host), copy the contents of the shipped `.htaccess` into your virtual host configuration instead, inside the matching `<Directory>` block.

## Subfolder installs and RewriteBase

If Grav lives at the root of your domain, the default rules work as-is. If you installed Grav into a subfolder and you get 500 or 404 errors on subpages, uncomment the `RewriteBase` line near the top of `.htaccess` and set it to your subfolder:

[codesh=apache]
RewriteBase /your_sub_folder
[/codesh]

## Behind a load balancer or proxy

In hosted or load-balanced environments where SSL is terminated upstream, uncomment the `X-Forwarded-Proto` block in `.htaccess` so Grav recognises the connection as secure:

[codesh=apache]
RewriteCond %{HTTP:X-Forwarded-Proto} https
RewriteRule .* - [E=HTTPS:on]
[/codesh]

## The shipped security rules

The bundled `.htaccess` is the canonical source of these rules, so you should not need to maintain your own copy. For reference, the Security block blocks direct access to Grav's private folders and to script files inside its system and user folders, while still allowing public media uploaded under `user/data` (for example images added through Flex Objects) to be served directly. The `config`, `accounts` and `data` rules also apply under an optional `env/<name>/` prefix, so a [multisite](/2/advanced/multisite-setup) subsite's own `config`, `accounts` and `data` folders are protected while its themes, plugins and assets stay public. Sites on Grav 2.2.4 and later get these rules when upgrading:

[codesh=apache line-numbers="true"]
## Begin - Security
# Block all direct access for these folders
RewriteRule ^(\.git|cache|bin|logs|backup|tmp|webserver-configs|tests)/(.*) error [F,NC]
# Block all direct access to these sensitive user folders, whatever the file type
RewriteRule ^(user)/(env/[^/]+/)?config/(.*) error [F,NC]
# Block user/accounts too, but allow avatar images to be served directly,
# whether stored at user/accounts/avatars/<file> (flatfile accounts) or
# user/accounts/<username>/<file> (Flex folder storage). Account data
# (.yaml password hashes) stays blocked; SVG is excluded as a stored-XSS vector.
RewriteCond %{REQUEST_URI} !/user/(env/[^/]+/)?accounts/[^/]+/[^/]+\.(jpe?g|png|gif|webp|avif|bmp|ico)$ [NC]
RewriteRule ^(user)/(env/[^/]+/)?accounts/(.*) error [F,NC]
# Block user/data too, but allow public asset uploads (e.g. Flex Object images)
# to be served directly. SVG stays blocked as a stored-XSS vector; .css/.js are
# served per project policy despite the same risk on this user-writable folder.
RewriteCond %{REQUEST_URI} !\.(jpe?g|png|gif|webp|avif|bmp|ico|mp4|webm|ogg|ogv|mov|mp3|wav|m4a|flac|pdf|woff2|woff|ttf|otf|eot|css|js)$ [NC]
RewriteRule ^(user)/(env/[^/]+/)?data/(.*) error [F,NC]
# Serve page media only through the page route, so plugins can apply the page's
# `access` rules to it (the Login plugin's "Protect a login-protected page media"
# setting, for one). Page media is normally linked by its path on disk, which the
# web server answers without ever starting Grav.
# DO NOT enable this without first setting `pages.media_route_urls: true` in
# user/config/system.yaml, or every media URL on the site becomes a 403.
# RewriteRule ^(user)/pages/(.*) error [F,NC]
# Block running scripts in the public cache folders (image derivatives and combined assets)
RewriteRule ^(images|assets)/(.*)\.(php|php2|php3|php4|php5|php7|php8|phar|phtml|pht|phtm|phps|pl|py|cgi|sh|bat)$ error [F,NC]
# Block access to specific file types for these system folders
RewriteRule ^(system|vendor)/(.*)\.(txt|xml|md|html|htm|shtml|shtm|json|yaml|yml|php|php2|php3|php4|php5|phar|phtml|pl|py|cgi|twig|sh|bat)$ error [F,NC]
# Block access to specific file types for these user folders
RewriteRule ^(user)/(.*)\.(txt|md|json|yaml|yml|php|php2|php3|php4|php5|phar|phtml|pl|py|cgi|twig|sh|bat)$ error [F,NC]
# A script followed by a path (`file.php/x`) still runs as `file.php`, so refuse any
# request in these folders that maps to a file with a path after it
RewriteCond %{REQUEST_FILENAME} -f
RewriteCond %{PATH_INFO} ^/
RewriteRule ^(images|assets|system|vendor|user)/ error [F,NC]
# Block all direct access to .md files (a page route ending in .md is not a file, so Grav's Markdown output still works):
RewriteCond %{REQUEST_FILENAME} -f
RewriteRule \.md$ error [F,NC]
# Block all direct access to files and folders beginning with a dot
RewriteRule (^|/)\.(?!well-known(?:/|$)) - [F]
# Block access to specific files in the root folder
RewriteRule ^(LICENSE\.txt|composer\.lock|composer\.json|\.htaccess)$ error [F,NC]
## End - Security
[/codesh]

The bundled `.htaccess` also turns off Apache's type-map handler for uploaded files. Debian and Ubuntu ship Apache with `AddHandler type-map var`, which applies to any file with `.var` among its extensions (`photo.var.jpg`, for example), so Grav removes the handler and serves such a file as a plain file. Like the rewrite rules, this only needs `AllowOverride FileInfo`. Grav 2.2.35 and 1.7.53.12 ship the block, and upgrading adds it to an existing site's root `.htaccess`:

[codesh=apache line-numbers="true"]
# Begin - Apache type maps
# Debian and Ubuntu ship `AddHandler type-map var`, which applies wherever `.var`
# appears among a file's extensions and lets the file set its own Content-Type.
# Grav serves no type maps, so the handler is removed. Like the rewrite rules
# above, this needs nothing more from AllowOverride than FileInfo.
<IfModule mod_mime.c>
    RemoveHandler .var
</IfModule>
# End - Apache type maps
[/codesh]

> [!NOTE]
> If you replaced or heavily edited the shipped `.htaccess`, compare it against the current one in the [Grav repository](https://github.com/getgrav/grav/blob/develop/.htaccess) and make sure the Security block is present and up to date. The [User Folder Exposure](/2/security/user-folder-exposure) page explains the admin warning that fires when these rules are not being applied.

## Caching content-hashed bundles

The Admin panel and other SvelteKit-based plugins and themes ship their JavaScript and CSS under an `_app/immutable/` folder, with a hash of each file's contents in its name. A new build produces new names, so these files never change once written, and the bundled `.htaccess` tells browsers to cache them for a year:

[codesh=apache line-numbers="true"]
# Begin - Cache hashed bundles
# Files under a `_app/immutable/` folder (the Admin panel and other SvelteKit-based
# plugins) carry a content hash in their name, so the name changes whenever the
# file does and browsers can keep them for a year without asking again. Guarded,
# so a host without mod_headers skips it, and it needs nothing more from
# AllowOverride than the rewrite rules above (FileInfo). A missing file is
# rewritten to index.php first, so Grav's 404 never gets the long lifetime.
<IfModule mod_headers.c>
    Header set Cache-Control "public, max-age=31536000, immutable" "expr=%{REQUEST_URI} =~ m#/_app/immutable/#"
</IfModule>
# End - Cache hashed bundles
[/codesh]

## Confirming it works

A request for a private file such as `https://www.example.com/user/config/system.yaml` should return **403 Forbidden**, not the file's contents. A request for a media file you uploaded under `user/data` (for example a `.jpg`) should still load normally.

> [!TIP]
> LiteSpeed reads `.htaccess` and is fully compatible with Grav's Apache rules, so the same configuration applies. Just make sure rewrite rules are enabled for the virtual host.
