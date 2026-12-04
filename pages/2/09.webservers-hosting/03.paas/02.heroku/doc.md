---
title: Heroku
menu: Heroku
visible: true
taxonomy:
    category: docs
---
# Heroku

> [!WARNING]
> This guide was written for Grav 1.x and has not been checked against Grav 2 yet. Grav 2 needs **PHP 8.3 or newer** and uses the `admin2` plugin (Admin Next) in place of the classic `admin` plugin, so make sure your plan offers PHP 8.3 and adapt any older PHP versions or install commands below. If you run Grav 2 on this host, corrections are welcome on [GitHub](https://github.com/getgrav/grav-learn/tree/develop/pages/2/09.webservers-hosting).

Heroku is a very well known hosting for web applications.
It has a free plan useful for testing purposes, and paid options to deploy the website.

It offers a wide variety of addons and it's one of the most flexible PAAS around.

They are PHP friendly, and they have a great "Getting Started with PHP on Heroku" guide at [https://devcenter.heroku.com/articles/getting-started-with-php#introduction](https://devcenter.heroku.com/articles/getting-started-with-php#introduction), and it will be the base of the instruction set.

Let's see how to install Grav on Heroku.

First, sign up for Heroku.

Download the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli), which is a command-line utility needed to deploy create and deploy your site.

Once installed, type


[codesh=bash]
heroku login
[/codesh]


Enter your credentials.

Now checkout the PHP "Getting Started" example they provide in your local web root, so you can test locally the site prior to deploying it.

[codesh=bash]
git clone https://github.com/heroku/php-getting-started.git your-folder
[/codesh]

[codesh=bash]
cd your-folder
[/codesh]

Now deploy your app with

[codesh=bash]
heroku create
[/codesh]

and

[codesh=bash]
git push heroku master
[/codesh]

Ensure that at least one instance of the app is running:

[codesh=bash]
heroku ps:scale web=1
[/codesh]

and open the site in the browser:


[codesh=bash]
heroku open
[/codesh]



You should now see the sample PHP project. Now that all is set, you're ready to go on and run Grav instead of the sample site.

First, delete the web/ folder in your current site folder.

Copy your Grav site files there, making sure you're also copying the `.htaccess` hidden file. Overwrite all the files that were existing.

Now open the `Procfile` file. This is a Heroku-specific file. Change the line to

[codesh=txt]
web: vendor/bin/heroku-php-apache2 ./
[/codesh]

You should make sure the site works locally, prior to uploading it to Heroku, just to ensure the are no errors.

Now commit to the repository with

`git add . ; git commit -am 'Added Grav'`

Then edit `composer.json` and add post deploy command to the `scripts` section as in

[codesh=json line-numbers="true"]
"scripts": {
  "compile": [
    "bin/grav install",
    "bin/gpm install quark -y"
  ]
}
[/codesh]

and commit that to the repository with 

[codesh=bash]
git add . ; git commit -am 'Add post deploy bin/grav install'
[/codesh]

Then run

[codesh=bash]
git push heroku master
[/codesh]

and the site should be good to go!

Due to the ephemeral nature of Heroku's filesystem, all needed plugins or themes must be added to `composer.json` just like above and kept there so they are installed every time the site is pushed to Heroku. For example, if you need the `admin2` plugin (Admin Next) and a theme, add them in composer like in

[codesh=json line-numbers="true"]
"scripts": {
  "compile": [
    "php bin/grav install",
    "php bin/gpm install admin2 -y",
    "php bin/gpm install awesome-theme-name-here -y"
  ]
}
[/codesh]
