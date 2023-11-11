---

**This documentation is deprecated/obsolete.**
Lute v2 has been replaced by Lute v3, a full Python rewrite.  Please see the [Lute v3 manual](https://jzohrab.github.io/lute-manual/intro.html) which includes notes on installation.  If you have Lute v2, you can easily [migrate to v3](https://jzohrab.github.io/lute-manual/v2-to-v3.html). _Thank you!_

---


As good as Lute is, it might not be for you.  Below are some things that may lead you to decide to postpone using Lute for now:

| Item | Notes |
| --- | --- |
| Installation        | Lute is not "shrinkwrap" software, yet.  You have to [install some components](https://github.com/jzohrab/lute/wiki/Getting-started-without-Docker) like PHP and Sqlite, or to use [Docker](https://github.com/jzohrab/lute/wiki/Getting-Started).  I've done my best to simplify the installation, and my ultimate goal is for a [single-click install](https://github.com/jzohrab/lute/wiki/Project-goal), but that's not ready yet. |
| Audio | Lute doesn't have an audio player. | 
| Support "non-consecutive multiword terms" | Some languages, like German and Dutch, have terms that that split apart.  For example, in German, the verb "einladen" can be split into "laden ... ein": "Ich lade dich zu meiner Party ein."  I don't think any tool currently solves this well.  See the notes at on [this GitHub issue](https://github.com/jzohrab/lute/issues/58). |
| Flashcards/testing | Lute is designed for reading only, there is no testing. |
| Automated or bulk translation | Lute isn't designed to automatically create bidirectional readers, or to auto-create translations.  You can use Lute's [Term import](https://github.com/jzohrab/lute/wiki/Bulk-Term-Import) feature, along with something like Google Sheets, to imitate that. |

There are other smaller features that Lute doesn't have yet (see [the backlog](Backlog)), but the above are the biggest ones that may be dealbreakers for you.
