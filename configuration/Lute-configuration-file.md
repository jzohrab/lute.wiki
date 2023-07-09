Your environment is configured in the `.env` file in the project root directory, using your favorite text editor (vim, Notepad, emacs, etc).

> The `.env` file may be hidden in your file browser (Windows Explorer, or Mac Finder), depending on your system settings!

You can change the `.env` file, provided you adhere to the config file format (see below for notes).  _Most_ settings in these templates should be fine as defaults.  If the `.env` file says "Don't change this", then ... **please don't.** :-D

* For Docker users: The settings in the `.env` file are passed to the container when you do `docker compose up`.  If you edit the `.env` file, you'll need to restart the container with `docker composer stop; docker compose up`.
* For non-Docker users: changes will be immediately present on any page refresh.

# Config file format

Lines starting with `#` are ignored.
Settings are set per line, as `SETTING=value`, and spaces are not allowed.

For example:

```
# This line is a comment, and is ignored.

# These have spaces, and so won't work
BADEXAMPLE = something
BADEXAMPLE2=spaces between words

# These are OK:
GOOD_EXAMPLE=something_good
GOOD_EX_2="this has quotes and so is ok"
```
