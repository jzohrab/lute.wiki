---

**This documentation is deprecated/obsolete.**
Lute v2 has been replaced by Lute v3, a full Python rewrite.  Please see the [Lute v3 manual](https://jzohrab.github.io/lute-manual/intro.html) which includes notes on installation.  If you have Lute v2, you can easily [migrate to v3](https://jzohrab.github.io/lute-manual/v2-to-v3.html). _Thank you!_

---


Because tech is fun.  Google is your friend when it comes to troubleshooting. :-P

# Windows

Pre-check: I'm assuming you've faithfully followed the Lute [XAMPP install docs](https://github.com/jzohrab/lute/blob/master/docs/installation/install_xampp.md):

* file unzipped in `C:/xampp/htdocs/lute_release/`
* `DB_PASSWORD` and `DB_HOSTNAME` set correctly
* etc.

## XAMPP, Access Denied

Googling "xampp access denied" returns a few promising-looking hits.

* https://stackoverflow.com/questions/17816732/xampp-access-forbidden-php
* https://stackoverflow.com/questions/22971248/xampp-phpmyadmin-access-denied-error2002

### 1. change `<Directory />` to `Require all granted`

Per [this](https://stackoverflow.com/questions/17816732/xampp-access-forbidden-php):

Change

```
<Directory />
    AllowOverride none
    Require all denied
</Directory>
```

to

```
<Directory />
    AllowOverride none
    Require all granted
</Directory>
```

Restart Apache.

### 2. Add `Require all granted` to `<Directory "C:/xampp/htdocs/lute_release/public">` 

Per [this](https://stackoverflow.com/questions/17816732/xampp-access-forbidden-php#23594870):

Add `Require all granted` under the `Allow from all` line:

```
    Allow from all
    Require all granted
```

Restart Apache.