Nothing here is planned, no dates assigned or anything.  A laundry list of stuff, with the most important items indicated.

# Features

* IMPORTANT: **Anki exports**.  I want Lute to stay focussed as a reading app, but export to Anki is potentially a very useful feature.  See https://github.com/jzohrab/lute/issues/24.
* statistics
* tracking "words read" per day
* bulk translation (?)
* archive language.  (Deleting would lose all texts, so just archive the language and all its texts, and have option to re-activate).
* Playing media in /public/media or from other sources.

See "features from LWT not ported into Lute" below for other things.

## Small-ish features to add at any point

* Command-line job to fix bad multiword expressions.  See devscripts/verify_mwords.sql for a starting point.
* Language "reparse texts" on language change - could accomplish this by deleting all texttokens for that language, b/c texts are parsed on demand

# Work for project stability, addressing tech debt

This section is a bunch of big ideas, and if Lute gets popular they may be worth exploring further.  Even though Lute is sort of a "toy project", it may grow, and some things may be useful to consider.

## Add more BDD testing

Lute has some acceptance tests `tests/acceptance` driving browser-level tests, which is great.  More could be done :-) but it's a good start.  There's an open issue for the acceptance tests.

## Clarify architecture

I'm not sure about this one.  I'm a fan of "Domain Driven Design", but I don't think Lute's core concept is tricky enough to merit a full DDD approach.  This may come back to haunt me later.

On the other hand, there are a few `Domain` half-baked ideas that are definitely good conceptually, but feel architecturally unclear, and are scattered in a few places:

* `Domain/ReadingFacade.php` - is basically a service layer for reading
* `Repository/ReadingRepository.php` - used by the `ReadingFacade`
* `Domain/RomanceLanguageParser.php` - for parsing text

## Clearer API vs front-end separation

Currently Lute's approach uses a fairly basic Symfony model-controller-view, but _maybe_ separating out an API layer would provide some interesting benefits.  Not sure yet.

## Migrate to ... Python?

Obviously this is a massive suggestion, requiring pretty much a full rewrite of everything.  But Lute has simplified a lot of things along the way as it has matured ... so perhaps this isn't as stupid an idea as it sounds.  The _SOLE REASON_ to even consider this is that it could _potentially_ simplify installation for users, but even that is not a given!

# Features from LWT not ported into Lute

A bunch of LWT features were removed for the initial launch of Lute.  All of the code was scrapped, as it was not manageable.  (That's my judgement as a former professional software guy.)

These features *might* be re-introduced after the MVP is done.  I say *might* because I am not sure that they all *should* be re-introduced.

| Feature | Notes |
| --- | --- |
| Right-to-left languages | (Japanese parsing is included in Lute, if you have MeCab installed.)  Right-to-left languages like Hebrew, are currently not supported, because I didn't have good test cases for those languages.  EDIT: one user checked it out and said that Lute appears to work for Hebrew ... but I haven't verified that! |
| Anki-like testing | The current LWT testing code isn't the best, and needs a massive rethink and re-architecture.  It assumes that it should just potentially test everything.  I should be able to select the terms I want to test, especially parent terms that implicitly include many child sentences.  In addition, I question whether Anki testing falls within the primary use-case of Lute, which is just to get you reading. |
| multi-word edit screen | i.e. `/edit_words.php` - to be replaced by a datatables-type view. |
| bulk translation | A good idea, but the code was pretty rough. |
| theming | Symfony has theming options, should look into that. |
| rss feeds | The current code was brittle for me, at least, it didn't work.  My guess is that it can be simplified. |
| text annotations | i.e., texts.TxAnnotatedText field, and all "Improved annotation" such as `/print_impr_text.php?text=1`.  The data is currently stored in a non-relational way in the database, and doesn't need to be. |
| db import and export | This is important, but needs to be looked at more carefully -- probably some kind of command-line tool would be best.  See [Exporting and restoring the database](./db_export_restore.md).  EDIT: with the move to Sqlite, this is much less of an issue. |
