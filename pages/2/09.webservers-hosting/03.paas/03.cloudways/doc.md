---
title: Cloudways - Managed Cloud for PHP Hosting
menu: Cloudways
visible: true
twig_first: true
process:
    twig: true
taxonomy:
    category: docs
---
# Cloudways - Managed Cloud for PHP Hosting

> [!WARNING]
> This guide was written for Grav 1.x and has not been checked against Grav 2 yet. Grav 2 needs **PHP 8.3 or newer** and uses the `admin2` plugin (Admin Next) in place of the classic `admin` plugin, so make sure your plan offers PHP 8.3 and adapt any older PHP versions or install commands below. If you run Grav 2 on this host, corrections are welcome on [GitHub](https://github.com/getgrav/grav-learn/tree/develop/pages/2/09.webservers-hosting).

[Cloudways](http://www.cloudways.com) is a Managed Cloud Platform for PHP-based web apps. On Cloudways, you can choose your server from four cloud providers: DigitalOcean, Vultr, Google Cloud Engine (GCE) and Amazon Web Services (AWS) to run your PHP work on it. It allows user to launch cloud servers with minutes for PHP app development. Cloud server management is the job of Cloudways; you're only responsible for your Grav CMS application. 

Recently, Cloudways interviewed one of the [lead developer of Grav CMS Andy Miller](https://www.cloudways.com/blog/interview-andy-miller/).

![Cloudways](cw-logo.png)
## Signing Up On Cloudways
First [sign up for an account](https://platform.cloudways.com/signup) on Cloudways by using your GitHub account. If you do not want to use your Grav CMS credentials, you can create an account using a email address. After signing up on Cloudways and launching a PHP Stack application, follow these steps to install and run Grav CMS on your cloud server: 

## Installing And Running Grav On Cloudways
Login in SSH Terminal and move to your application public_html folder.

[codesh=bash]
cd applications/<foldername>/public_html/
[/codesh]

Go [Grav CMS download](https://getgrav.org/downloads) page and copy the download link. Now, go to the terminal and download it there by using the following command

[codesh=bash]
wget https://github.com/getgrav/grav/releases/download/<< grav_version >>/grav-admin-v<< grav_version >>.zip
[/codesh]

After downloading it, unzip the file.

[codesh=bash]
unzip grav-admin-v<< grav_version >>.zip
[/codesh]

That’s it! Grav CMS is ready for your use on Cloudways PHP Hosting Platform. Head to your Application Staging URL and add /grav-admin at the end of the URL.

## Protecting private files

Verify that your selected stack blocks direct access to Grav's private files before storing submissions or backups. A front nginx server may serve static files without consulting Apache's `.htaccess`; protecting `.dat` does not necessarily protect `.txt` submissions or `.zip` backups. Ask Cloudways to apply the equivalent access rules at the layer serving static files, and test several file types using harmless sentinel files. See [User Folder Exposure](/2/security/user-folder-exposure) for checks and for relocating backups and temporary downloads outside the web root.

## Maintenance & Updating Grav on Cloudways

From time to time you may stumble across issues with Grav on Cloudways due to their unusual permissions structure. To reset your file permissions, login to your Cloudways account, navigate to your application, go to Application Settings and click on [Reset Permission](https://support.cloudways.com/using-the-reset-permissions-button-to-solve-permissions-denied-issues/). This may resolve any issues with File Permissions related to caching, loggin, updates or backups.
