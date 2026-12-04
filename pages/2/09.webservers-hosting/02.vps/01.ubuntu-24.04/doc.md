---
title: Ubuntu 24.04 VPS
taxonomy:
    category: docs
description: Set up Grav 2 on any VPS running Ubuntu 24.04 LTS, with Nginx, PHP 8.3 and a dedicated PHP-FPM pool.
---
# Ubuntu 24.04 VPS

A VPS (virtual private server) gives you a whole Linux server for a few dollars a month, with full control over the web server and PHP. This guide covers installing Grav 2 on a fresh Ubuntu 24.04 LTS (Noble Numbat) VPS with Nginx and PHP 8.3, the PHP version Ubuntu 24.04 ships and Grav 2's minimum.

## Create the server

Any provider that offers Ubuntu 24.04 LTS works, and the steps below are the same once you can log in. Popular choices include [DigitalOcean](https://www.digitalocean.com/) (servers are called **Droplets**), [Akamai Cloud](https://www.linode.com/), formerly Linode (**Linodes**), and [Vultr](https://www.vultr.com/) (**Cloud Compute** instances). In your provider's control panel:

1. Create a new server and pick **Ubuntu 24.04 LTS** as the image.
2. Choose a size. Grav has no database and runs comfortably on the smallest plans; 1 CPU and 1 GB of memory is plenty for most sites.
3. Choose a region close to your visitors, or close to you for a development server.
4. Add your SSH public key so you can log in without a password. If you don't have one yet, run `ssh-keygen -t ed25519` on your own computer and paste the contents of `~/.ssh/id_ed25519.pub`.
5. Create the server and note its public IP address.

Then connect as **root**, replacing `YOUR_SERVER_IP` with that address:

[codesh=bash]
ssh root@YOUR_SERVER_IP
[/codesh]

> [!TIP]
> Point a domain at the server now (an `A` record for the IP address), so DNS has time to update before you enable HTTPS at the end of this guide.

## Update System Packages

After connecting as **root**, update all installed packages:

[codesh=bash]
apt update && apt upgrade -y
[/codesh]

Turn on the firewall, allowing only SSH and web traffic:

[codesh=bash]
ufw allow OpenSSH
ufw allow 80,443/tcp
ufw enable
[/codesh]

## Install Required Packages

Install Nginx, PHP 8.3, and essential extensions for Grav:

[codesh=bash]
apt install -y vim zip unzip nginx git \
    php8.3-fpm php8.3-cli php8.3-gd php8.3-curl \
    php8.3-mbstring php8.3-xml php8.3-zip php8.3-intl php8.3-apcu \
    php8.3-sqlite3
[/codesh]

This installs:
- **Nginx** - High-performance web server
- **PHP 8.3-FPM** - FastCGI Process Manager for PHP
- **PHP Extensions** - Required by Grav for image processing, caching, etc. `php8.3-sqlite3` is optional and lets Grav use its faster SQLite page index on large sites.

## Configure PHP-FPM

Edit the PHP configuration for better security:

[codesh=bash]
vim /etc/php/8.3/fpm/php.ini
[/codesh]

Find `cgi.fix_pathinfo` (use `/cgi.fix_pathinfo` in vim to search), uncomment it and set to `0`:

[codesh=ini]
cgi.fix_pathinfo=0
[/codesh]

> [!WARNING]
> This setting prevents PHP from executing the closest matching file when the requested file isn't found - a significant security risk if left enabled.

## Create a Dedicated User

Create a `grav` user to run the site (don't run web apps as root):

[codesh=bash]
adduser grav
[/codesh]

Provide a strong password when prompted.

## Configure PHP-FPM Pool

Create a dedicated PHP-FPM pool for the grav user:

[codesh=bash]
cd /etc/php/8.3/fpm/pool.d
mv www.conf www.conf.bak
vim grav.conf
[/codesh]

Add the following configuration:

[codesh=ini line-numbers="true" title="grav.conf"]
[grav]
user = grav
group = grav

listen = /run/php/php8.3-fpm-grav.sock

listen.owner = www-data
listen.group = www-data

pm = dynamic
pm.max_children = 10
pm.start_servers = 3
pm.min_spare_servers = 2
pm.max_spare_servers = 5

chdir = /
[/codesh]

## Create Web Directory

Switch to the grav user and create the web directory:

[codesh=bash]
su - grav
mkdir -p ~/www/html
[/codesh]

Create a test file to verify the setup:

[codesh=bash]
echo '<?php phpinfo();' > ~/www/html/info.php
exit
[/codesh]

## Configure Nginx

Create the Nginx server block:

[codesh=bash]
vim /etc/nginx/sites-available/grav
[/codesh]

Add the following configuration. It is the `webserver-configs/nginx.conf` file shipped with every Grav release, with the server info and PHP socket filled in for this guide; when you upgrade Grav later, compare it with the shipped file and copy any changed rules across, since Nginx does not read Grav's `.htaccess`:

[codesh=nginx line-numbers="true" title="grav"]
server {
    listen 80;
    index index.html index.php;

    ## Begin - Server Info
    root /home/grav/www/html;
    server_name _;  # or your domain, e.g. example.com
    ## End - Server Info

    ## Begin - Index
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }
    ## End - Index

    ## Begin - Security
    # deny hidden files and directories at any depth, except ACME challenges
    location ~ (^|/)\.(?!well-known(?:/|$)) { return 403; }
    # deny all direct access for these folders
    location ~* ^/(\.git|cache|bin|logs|backup|tmp|webserver-configs|tests)/.*$ { return 403; }
    # deny all direct access to these sensitive user folders, whatever the file type
    location ~* ^/user/(env/[^/]+/)?config/.*$ { return 403; }
    # allow avatar images under user/accounts to be served directly, whether stored
    # at user/accounts/avatars/<file> (flatfile accounts) or user/accounts/<username>/
    # <file> (Flex folder storage); this must come before the user/accounts deny so it
    # wins the first-match. SVG is intentionally excluded as a stored-XSS vector.
    location ~* ^/user/(env/[^/]+/)?accounts/[^/]+/[^/]+\.(jpe?g|png|gif|webp|avif|bmp|ico)$ { try_files $uri =404; }
    # deny everything else under user/accounts, whatever the file type
    location ~* ^/user/(env/[^/]+/)?accounts/.*$ { return 403; }
    # allow public media uploads under user/data (e.g. Flex Object images) to be
    # served directly; this must come before the user/data deny so it wins the
    # first-match. SVG is intentionally excluded as a stored-XSS vector.
    location ~* ^/user/(env/[^/]+/)?data/.*\.(jpe?g|png|gif|webp|avif|bmp|ico|mp4|webm|ogg|ogv|mov|mp3|wav|m4a|flac|pdf)$ { try_files $uri =404; }
    # deny everything else under user/data, whatever the file type
    location ~* ^/user/(env/[^/]+/)?data/.*$ { return 403; }
    # Serve page media only through the page route, so plugins can apply the
    # page's `access` rules to it. DO NOT uncomment without first setting
    # `pages.media_route_urls: true` in user/config/system.yaml, or every media
    # URL on the site becomes a 403.
    # location ~* ^/user/pages/.*$ { return 403; }
    # deny running scripts in the public cache folders (image derivatives and combined assets)
    location ~* ^/(images|assets)/.*\.(php|php2|php3|php4|php5|php7|php8|phar|phtml|pht|phtm|phps|pl|py|cgi|sh|bat)$ { return 403; }
    # deny running scripts inside core system folders
    location ~* ^/(system|vendor)/.*\.(txt|xml|md|html|htm|shtml|shtm|json|yaml|yml|php|php2|php3|php4|php5|phar|phtml|pl|py|cgi|twig|sh|bat)$ { return 403; }
    # deny running scripts inside user folder
    location ~* ^/user/.*\.(txt|md|json|yaml|yml|php|php2|php3|php4|php5|phar|phtml|pl|py|cgi|twig|sh|bat)$ { return 403; }
    # deny access to specific files in the root folder
    location ~* ^/(LICENSE\.txt|composer\.lock|composer\.json|nginx\.conf|web\.config|htaccess\.txt|\.htaccess) { return 403; }
    # deny access to .env environment files (expression purposefully not anchored)
    location ~ /\.env(\.|$) { return 403; }
    # deny Markdown source files such as README.md and CHANGELOG.md; a page route
    # ending in .md is not a file, so it still reaches Grav's Markdown output
    location ~* \.md$ {
        if (-f $request_filename) { return 403; }
        try_files $uri /index.php?$query_string;
    }
    ## End - Security

    ## Begin - Static asset caching
    # MUST stay below the security block. nginx picks the FIRST matching regex
    # location, so a caching rule placed above would answer for paths the denies
    # above are meant to refuse. For the same reason these use regex (`~*`) and
    # never `^~`: a `^~` prefix match wins over every regex location regardless
    # of order, which would bypass the user/accounts and user/data rules.

    # Content-hashed bundles shipped by SvelteKit-based plugins and themes (the
    # Admin panel among them). The filename changes whenever the contents do, so
    # these can be cached permanently. `=404` keeps a missing chunk from booting
    # PHP just to render a 404 — and, on any host that serves an SPA from a
    # static index.html fallback, stops a deleted chunk being answered with the
    # HTML shell at 200, which a browser cannot parse as a module.
    location ~* /_app/immutable/.*\.(js|css|woff2?)$ {
        try_files $uri =404;
        access_log off;
        add_header Cache-Control "public, max-age=31536000, immutable" always;
    }

    # Everything else static gets a moderate TTL and still revalidates via the
    # ETag/Last-Modified nginx already sends. Deliberately NOT `immutable`:
    # these filenames are stable across edits, so a long hard cache would pin
    # stale media until the name changed.
    # The try_files fallback is load-bearing, not boilerplate: Grav serves some
    # media through index.php (cached image derivatives, plugin media proxies),
    # so a bare static handler would hard-404 assets that PHP would have
    # produced on demand. Adding caching must not change WHAT is served.
    location ~* \.(jpe?g|png|gif|webp|avif|bmp|ico|svg|mp4|webm|ogg|ogv|mov|mp3|wav|m4a|flac|css|js|woff2?|ttf|otf|eot)$ {
        try_files $uri $uri/ /index.php?$query_string;
        expires 30d;
        access_log off;
    }
    ## End - Static asset caching

    ## Begin - PHP
    location ~ \.php$ {
        fastcgi_pass unix:/run/php/php8.3-fpm-grav.sock;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root/$fastcgi_script_name;
    }
    ## End - PHP
}
[/codesh]

Enable the site and remove the default:

[codesh=bash]
ln -s /etc/nginx/sites-available/grav /etc/nginx/sites-enabled/
rm /etc/nginx/sites-enabled/default
[/codesh]

Test the configuration:

[codesh=bash]
nginx -t
[/codesh]

You should see:

[codesh=txt]
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
[/codesh]

## Start Services

Restart Nginx and PHP-FPM:

[codesh=bash]
systemctl restart nginx
systemctl restart php8.3-fpm
[/codesh]

Verify PHP is working by visiting `http://YOUR_SERVER_IP/info.php`. You should see the PHP info page with PHP 8.3 and APCu listed.

> [!CAUTION]
> Remove the info.php file after testing: `rm /home/grav/www/html/info.php`

## Install Grav

Switch to the grav user and download Grav:

[codesh=bash]
su - grav
cd ~/www
wget -O grav.zip https://getgrav.org/download/core/grav/latest
unzip grav.zip
rm -rf html
mv grav html
[/codesh]

## Verify Installation

Visit `http://YOUR_SERVER_IP` and you should see the **Say Hello to Grav 2.0!** page.

## Test CLI Tools

Since you're running as the `grav` user, CLI tools work out of the box:

[codesh=bash]
cd ~/www/html
bin/grav clear
[/codesh]

Output:

[codesh=txt]
Clearing cache

Cleared:  cache/twig/*
Cleared:  cache/compiled/*

Touched: /home/grav/www/html/user/config/system.yaml
[/codesh]

GPM commands also work:

[codesh=bash]
bin/gpm index
[/codesh]

## Optional: Install the Admin

To install Admin Next, the Grav 2 admin panel:

[codesh=bash]
bin/gpm install admin2
[/codesh]

GPM installs the API plugin and the rest of its dependencies along with it. Then visit `http://YOUR_SERVER_IP/admin` to create your admin account.

> [!WARNING]
> Do **not** run `bin/gpm install admin`. That is the classic Grav 1.x admin and it does not work on Grav 2. If you would rather skip this step, download the **Grav + Admin** package (`https://getgrav.org/download/core/grav-admin/latest`) in the install step above instead.

## Optional: Enable HTTPS with Let's Encrypt

For production sites, enable HTTPS using Certbot. Your domain must already point at the server, and the `server_name` line in `/etc/nginx/sites-available/grav` must be your domain instead of `_` (reload Nginx after changing it):

[codesh=bash]
apt install -y certbot python3-certbot-nginx
certbot --nginx -d example.com
[/codesh]

Certbot will automatically configure Nginx for SSL and set up auto-renewal.

## Next Steps

- [Configure your site](/2/basics/grav-configuration)
- [Install themes](/2/themes)
- [Add plugins](/2/plugins)
- [Create content](/2/content)
