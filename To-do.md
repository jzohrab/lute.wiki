Nothing here is planned, no dates assigned or anything.  A laundry list of stuff, with the most important items indicated.

# Features

* IMPORTANT: **backup and restore**.  Users can create their own cron scripts for db backups, but this could potentially be a part of Lute.  Data is critical.
* IMPORTANT: **Anki exports**.  I want Lute to stay focussed as a reading app, but export to Anki is potentially a very useful feature.
* statistics
* tracking "words read" per day
* implement news feeds/article imports - simplify importing of a web page
* import terms
* manage term tags
* manage text tags
* bulk translation (?)
* archive language.  (Deleting would lose all texts, so just archive the language and all its texts, and have option to re-activate).
* Playing media in /public/media or from other sources.

See "features from LWT not ported into Lute" below for other things.

## Small-ish features to add at any point

* Command-line job to fix bad multiword expressions.  See devscripts/verify_mwords.sql for a starting point.
* Check text length constraint - 65K too long.
* Fix docs for exporting a DB backup, skip triggers (trigger in dumpfile was causing mysql to fail on import)
* Language "reparse all texts" on language change - or just reparse on open

# Work for project stability, addressing tech debt

This section is a bunch of big ideas, and if Lute gets popular they may be worth exploring further.  Even though Lute is sort of a "toy project", it may grow, and some things may be useful to consider.

## Add Behat/BDD testing

I've written enough tests in Lute to ensure it works for my current cases, but more (and easier) testing would be good.  I'd say use Behat: https://docs.behat.org/en/latest/ for testing things at the UI/user acceptance level.

The current code in tests/src/Domain/ReadingFacade_Test.php (e.g. `test_update_multiword_textitem_status_replaces_correct_item()`) may provide some of the wiring for BDD tests.

## Clarify architecture

I'm not sure about this one.  I'm a fan of "Domain Driven Design", but I don't think Lute's core concept is tricky enough to merit a full DDD approach.  This may come back to haunt me later.

On the other hand, there are a few `Domain` half-baked ideas that are definitely good conceptually, but feel architecturally unclear, and are scattered in a few places:

* `Domain/ReadingFacade.php` - is basically a service layer for reading
* `Repository/ReadingRepository.php` - used by the `ReadingFacade`
* `Domain/RomanceLanguageParser.php` - for parsing text

# Features from LWT not ported into Lute

A bunch of LWT features were removed for the initial launch of Lute.  All of the code was scrapped, as it was not manageable.  (That's my judgement as a former professional software guy.)

These features *might* be re-introduced after the MVP is done.  I say *might* because I am not sure that they all *should* be re-introduced.

| Feature | Notes |
| --- | --- |
| Chinese, and right-to-left languages | (Japanese parsing is included in Lute, if you have MeCab installed.)  Chinese, and right-to-left languages like Hebrew, are currently not supported, because I didn't have good test cases for those languages. |
| Anki-like testing | The current LWT testing code isn't the best, and needs a massive rethink and re-architecture.  It assumes that it should just potentially test everything.  I should be able to select the terms I want to test, especially parent terms that implicitly include many child sentences.  In addition, I question whether Anki testing falls within the primary use-case of Lute, which is just to get you reading. |
| multi-word edit screen | i.e. `/edit_words.php` - to be replaced by a datatables-type view. |
| bulk translation | A good idea, but the code was pretty rough. |
| Docker | This is probably a very good thing to look into, but users would have to have docker on their systems, which might not be common.  Who knows?  And, of course, the docker-to-database issue, which was a big deal a few years ago, might be tricky. |
| theming | Symfony has theming options, should look into that. |
| rss feeds | The current code was brittle for me, at least, it didn't work.  My guess is that it can be simplified. |
| text annotations | i.e., texts.TxAnnotatedText field, and all "Improved annotation" such as `/print_impr_text.php?text=1`.  The data is currently stored in a non-relational way in the database, and doesn't need to be. |
| db import and export | This is important, but needs to be looked at more carefully -- probably some kind of command-line tool would be best.  See [Exporting and restoring the database](./db_export_restore.md). |
