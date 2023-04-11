# Installation

To run Lute, you need at least the following:

* PHP v8.1 (minimum)
* Sqlite
* Lute itself

## Verifying components

Open up a command prompt, and type the following (the `$` is my shell prompt):

```
$ php --version
$ sqlite3 --version
```

If either of these say anything like "command not found", it's not installed correctly.

# Components

## PHP

The steps to install PHP depend on your system.  You'll need to setup PHP so that it can be run from the command line.

### Windows

**Feedback/verification needed for these steps!**

For installing _just_ PHP, I'll steal some of Microsoft's page [Configuring Step 1: Install IIS and PHP](https://learn.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php#to-download-and-install-php-and-wincache).  You _shouldn't_ need IIS or WebCache, so we'll just install PHP.

1. Open your browser to [Windows for PHP Download Page](https://windows.php.net/download/) and download the PHP non-thread-safe zip package.
1. Extract all files in the PHP .zip package to a folder of your choice, for example C:\PHP\.
1. Open Control Panel, click System and Security, click System, and then click Advanced system settings.
1. In the System Properties window, select the Advanced tab, and then click Environment Variables.
1. Under System variables, select Path, and then click Edit.
1. Add the path to your PHP installation folder to the end of the Variable value, for example ;C:\PHP. Click OK.

Other refs:

* https://www.geeksforgeeks.org/how-to-install-php-in-windows-10/

### Mac

* install homebrew, by following the instructions at [brew.sh](https://brew.sh/)
* On Terminal, run: `brew install php`

## Sqlite

### Windows

See https://www.kiltandcode.com/2021/01/21/how-to-install-and-use-sqlite-on-windows/

### Mac

Sqlite comes pre-installed on mac.

## Get Lute

TODO docs here

## (Not required) Setting up a web server

You can run Lute using PHP's built-in web server, so there's no need to set up your own server with Apache, Nginx, etc.  Of course, if you want to set up your own web server for whatever reason, you can -- in that case, I'll assume you already know what you're doing, and won't give any extra instructions.

Lute uses Sqlite, which is built in to PHP.
