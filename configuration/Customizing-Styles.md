# Customizing styles

Lute doesn't have "theming" support yet, but you _can_ modify the styles with a simple CSS file, `data/custom_styles/custom_styles.css`.  Create your own `data/custom_styles/custom_styles.css` with whatever styles you want.

Below are some examples:

```
/* Change reading text font. */
span.textitem { font-size: 16px; }

/* Change background color etc for statuses: */
span.status1 { background-color: pink; }   /* status2-5 for the rest */

/* Ignored is 98 */
span.status98 { background-color: lightgrey; }

/* Well-known is 99 */
span.status99 { background-color: none; color: red; }
```

With those rather ugly styles, some text might look like this:

> <img width="194" alt="image" src="https://github.com/jzohrab/lute/assets/1637133/8b088df2-35fd-486c-8694-8bd580afe974">

Notes:

* The file `custom_styles.css` **must be valid CSS**, as it is picked up verbatim and inserted into the HTML.
* Some of the current css class names are bad (e.g. "status98" means "ignored", but that's pretty hard to follow).  If those class names get changed in a future release, I'll add a note in the release notes.
* Using css is pretty tricky, but it works for now!
