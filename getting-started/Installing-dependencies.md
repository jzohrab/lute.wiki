To run Lute, you need at least the following:

* PHP v8.1 (minimum)
* Sqlite
* MeCab (for people studying Japanese)

> All of these components are included in the Docker image, so it might be easier to [run Lute using Docker](Installation-using-docker) -- but sometimes, e.g. for Windows, getting Docker working can be challenging.

Steps for installing these components are given below.

- [Components](#components)
  * [PHP](#php)
    + [Windows](#windows)
    + [Mac](#mac)
  * [Sqlite](#sqlite)
    + [Windows](#windows-1)
    + [Mac](#mac-1)
  * [MeCab](#mecab)
    + [Mac](#mac-2)
    + [Windows](#windows-2)
    + [Linux](#linux)
    + [Testing your MeCab installation](#testing-your-mecab-installation)
- [Extra dependencies (appears to vary by platform)](#extra-dependencies-appears-to-vary-by-platform)
  * [Ubuntu 22.04.2(LTS)](#ubuntu-22042-lts)
  * [Windows](#windows-3)
- [Verifying components](#verifying-components)
- [Other options are possible](#other-options-are-possible)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Components

## PHP

The steps to install PHP depend on your system.  You'll need to setup PHP so that it can be run from the command line.

### Windows

**Feedback/verification needed for these steps!**

For installing _just_ PHP, I'll steal some of Microsoft's page [Configuring Step 1: Install IIS and PHP](https://learn.microsoft.com/en-us/iis/application-frameworks/scenario-build-a-php-website-on-iis/configuring-step-1-install-iis-and-php#to-download-and-install-php-and-wincache).  You _don't_ need IIS or WebCache, so we'll just install PHP.

1. Open your browser to [Windows for PHP Download Page](https://windows.php.net/download/) and download the PHP thread-safe zip package.
1. Extract all files in the PHP .zip package to a folder of your choice, for example C:\PHP\.
1. Open Control Panel, click System and Security, click System, and then click Advanced system settings.
1. In the System Properties window, select the Advanced tab, and then click Environment Variables.
1. Under System variables, select Path, and then click Edit.
1. Add the path to your PHP installation folder to the end of the Variable value, for example ;C:\PHP. Click OK.

The page https://www.geeksforgeeks.org/how-to-install-php-in-windows-10/ gives the same instructions, in a more verbose but perhaps easier-to-follow layout.

### Mac

* install homebrew, by following the instructions at [brew.sh](https://brew.sh/)
* On Terminal, run: `brew install php`

## Sqlite

The official site: https://www.sqlite.org/download.html

https://www.sqlitetutorial.net/download-install-sqlite/ also has installation notes, but refers you to the above link.

## MeCab

Lute users who are studying Japanese will need to install MeCab and an appropriate dictionary for parsing Japanese text.  If MeCab is not installed or not on your PATH, you will not be able to parse Japanese texts.

### Mac

You can install MeCab and a dictionary using `homebrew`:

```
brew install mecab
brew install mecab-ipadic
```

### Windows

> better instructions needed!

On Windows, Lute tests a few places for MeCab:

```
where /R "%ProgramFiles%\\MeCab\\bin" mecab.exe'
where /R "%ProgramFiles(x86)%\\MeCab\\bin" mecab.exe'
where mecab.exe
```

### Linux

Use apt-get:

```
sudo apt-get update -y
sudo apt-get install -y mecab mecab-ipadic-utf8
```

### Testing your MeCab installation

Test mecab from the terminal:

```
$ mecab
すもももももももものうち
すもも    名詞,一般,*,*,*,*,すもも,スモモ,スモモ
も    助詞,係助詞,*,*,*,*,も,モ,モ
もも    名詞,一般,*,*,*,*,もも,モモ,モモ
```

# Extra dependencies (appears to vary by platform)

> _If you have to do extra stuff to get Lute to work on your system, please let me know here or in the Discord.  Thanks!_

## Ubuntu 22.04.2(LTS)

* Install extra libraries: `apt-get update; apt-get install php-mbstring php-xml php-sqlite3`
* Change php.ini, uncomment the line `;extension=mbstring`

## Windows

I _believe_ that Windows requires another PHP Sqlite driver or extra configuration, but am not certain.  Ref https://www.php.net/manual/en/sqlite3.installation.php

# Verifying components

Open up a command prompt, and type the following (the `$` is my shell prompt):

```
$ php --version
$ sqlite3 --version
$ mecab --version  # if installed
```

If either of these say anything like "command not found", it's not installed correctly.


# Other options are possible

You can use pre-packaged solutions like MAMP and XAMPP as well, which give you an Apache web server, PHP, and Sqlite, but those are rather heavyweight.  You can run Lute using PHP's built-in web server, so there's no need to set up your own Apache, Nginx, etc.  Of course, if you want to set up your own web server for whatever reason, you can -- in that case, I'll assume you already know what you're doing, and won't give any extra instructions.


