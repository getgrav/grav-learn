---
title: Dreamhost
visible: true
taxonomy:
    category: docs
---
# Dreamhost

> [!WARNING]
> This guide was written for Grav 1.x and has not been checked against Grav 2 yet. Grav 2 needs **PHP 8.3 or newer** and uses the `admin2` plugin (Admin Next) in place of the classic `admin` plugin, so make sure your plan offers PHP 8.3 and adapt any older PHP versions or install commands below. If you run Grav 2 on this host, corrections are welcome on [GitHub](https://github.com/getgrav/grav-learn/tree/develop/pages/2/09.webservers-hosting).

[Dreamhost](http://dreamhost.com) is a famous hosting provider that offers various levels of service ranging from SSD-powered shared hosting to dedicated servers.

![](dreamhost.png)

Let’s focus on the lower end offer, shared hosting. It comes with a great admin panel, not the usual cPanel but a custom panel you can use to configure anything ranging from managing SSH users to choose the PHP version you run.

## Configuring PHP

You can set every (sub)domain to have its own PHP version. Grav 2 needs PHP 8.3 or newer, so pick PHP 8.3 or later for the domain you install Grav on.

![](php-version.png)

## Enabling SSH

Open the Users panel. Every Dreamhost user can have different access levels. Set your user to Shell User.

Check the PHP version your shell uses with `php -v`. If it is older than 8.3, the Grav CLI tools will not run until you point your shell at a newer PHP binary.

## Install and Test Grav

When you add a new domain, Dreamhost creates a folder for it under your account folder.

Access the server using SSH and go into that folder, then download Grav into it:

[codesh=bash]
wget https://github.com/getgrav/grav/releases/download/<< grav_version >>/grav-v<< grav_version >>.zip
[/codesh]

(Please check on [](https://github.com/getgrav/grav/releases/) the latest version available)

Unzip with `unzip grav-v<< grav_version >>.zip`. This will create a `grav` folder, so we need to move the files up to the current folder.
Just type:

[codesh=bash]
mv grav/* grav/.htaccess ./; rmdir grav
[/codesh]

You can now also delete the zip file:

[codesh=bash]
rm grav-v<< grav_version >>.zip
[/codesh]

Grav has now been successfully installed. Try accessing the site from the browser, you should see a Grav welcome message.

You can now install plugins and themes, for example type this to install Admin Next, the Grav 2 admin panel:

[codesh=bash]
bin/gpm install admin2
[/codesh]

![](install-plugin.png)

## Enable OPCache

### On Dreamhost Shared Hosting Plans

OPCache is enabled by default.

### On Dreamhost VPS Plans

OPCache is supported but not enabled by default. You need to manually activate it by creating a phprc file under your user folder, under `.php/7.4/phprc` (change the number according to your PHP version). In this file, put the following code:

[codesh=txt]
zend_extension=opcache.so
[/codesh]

You can further customize OPCache in that file according to your needs.
