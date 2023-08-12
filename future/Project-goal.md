The ultimate goal is for Lute, or a successor, to become as ubiquitous and natural for language learning as Anki is.

I believe that a Lute API/data backend could support other language tools.

## My immediate concerns

Lute's a great tool, but I think that some things need to be changed for its long-term growth and stability.

The main two:

- Simplify installation.  For Docker users, it's pretty easy; for non-Docker, and Windows, not so much.  Lute needs PHP, which isn't on most systems, and various PHP solutions (MAMP, WAMP, etc) have their own challenges.
- Sustainability.  I'm the only person working on Lute, which is a big exposure.  If Lute were written in a more popular/interesting language, it might attract more developer support.

# Changes required

Outside of the usual improvements and feature requests, I think the below areas of work will help Lute move towards the project goal.

In summary, the front and back ends should be split, with the front end written in some Javascript framework (e.g. React) and the back end in Python.  Reasons:

- Python is much more popular than PHP, so it will be easier to find team members
- A Python project can be released as a .dmg for Mac, and ... something else for other platforms
- Python has other language tools available, such as spaCy and stanza for language processing
- Python has built-in support for Sqlite
- potential for other things, like p2p networking
- Lute relies on web dictionaries, and the rendering works just fine with html/css/js.  I don't feel that using Python's Qt or Tkinter adds much benefit (I may be wrong about this)

Lute has many tests (unit and browser-level acceptance tests) that should facilitate any code transition.  The browser-level acceptance tests do need to be beefed up in a few areas, as sanity checks.

Below are the approximate areas of work, in order.

## 1. Front end/back end proof of concept

The POC will help determine the frameworks, work out release and installation, etc, to work out any development/user issues.  The POC only needs to be a toy CRUD app using Sqlite, JS, and Python, and then the release (and install) method should be finalized and tested.

The POC should also ensure that a Docker-based installation still works, for people who prefer that method.

If the POC isn't successful, there's no need to do rewrite the back end.  Other work may still be beneficial.

## 2. ~~Split front end and back end~~ -- EDIT: On second thought, I don't think this is necessary.

> EDIT: after some discussions, I think I've overstressed the importance of this.  Really, the only benefit of splitting is for potentially more hook points via an API but that’s designing for the future and so is a bad idea.  So, having everything be coupled is OK for an initial v3, the main issue is that the back end should be rewritten!

Currently, the front end (what the user sees) and the back end (data processing) are slightly coupled together, in that the front end also uses Symfony (twig templates).

Splitting the front end into a separate client, and using the back end just for data processing, ~~would~~ _could_ give some benefits:

- choosing a good front-end framework could simplify finding and onboarding FE devs
- separate back end API serving JSON allows for different clients: local user Chrome plugins, use of Lute DB as back end for other similar projects (unlikely, but one can dream)
- separate back end allows for back-end only rewrite to different language

**On the other hand,** the app is still pretty small, and so coupling is fine, and would simplify development.

## 3. ~~Implement front end in JS~~ - same as point 2 above, not really necessary.

This can be done piecemeal with the existing Symfony back end.

## 4. Rewrite the back end to Python

This is obviously a big chunk of work. :-)

The back-end rewrite can't be released gradually, due to the nature of the user base.  They've already installed PHP on their systems and set up their environment, I don't feel it's realistic to have them also install Python, and ensure the two systems are communicating correctly.  The code needs to be complete, and the release and deployment method tested on multiple platforms.  Then the upgrade path needs to be documented.
