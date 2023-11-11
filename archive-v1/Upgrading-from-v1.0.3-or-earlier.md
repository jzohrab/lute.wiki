---

**This documentation is deprecated/obsolete.**
Lute v2 has been replaced by Lute v3, a full Python rewrite.  Please see the [Lute v3 manual](https://jzohrab.github.io/lute-manual/intro.html) which includes notes on installation.  If you have Lute v2, you can easily [migrate to v3](https://jzohrab.github.io/lute-manual/v2-to-v3.html). _Thank you!_

---


To a later release, or to the `develop` branch as of 2023-Jan-17 or earlier.

> If you've used Lute on or prior to v1.0.3, you'll need to migrate your Terms stored in your database.  If not, skip this page.

Prior to this `commit 29118078288; Date:   Tue Jan 17 23:35:18 2023 -0600; Merge branch 'concat_textitems_with_zero_width_space' into develop`, Lute used to store "multi-word terms" (i.e., terms the user creates in the UI by clicking-and-dragging over multiple words) in the database as simple strings, e.g., dragging on "Hello" + "there" would create the term "Hello there", which would be stored in the database as such.

Lute is now changed to add some special delimiters (zero-width spaces) between each part of text rendered on the page, so now the same term will be stored as "Hello[ZWS] [ZWS]there", and the text sentences also have these same tokens.  This vastly simplifies parsing and searching.

> If you've starting using Lute after v1.0.3, skip this page. :-)

## Back up your db

Just to be safe!

## Fix the terms in your db

* Connect to your db
* Run the individual statements in `utils/v1_0_3_terms_are_zero_width_space_joined_tokens.sql` one after another, checking the results.  Some of the steps couldn't be easily automated, so you'll need to check them and figure them out.  Ping me (jz) if you have trouble sorting this out.

## Re-parse everything

* Run `php utils/reparse_all.php` to force-reparse everything.