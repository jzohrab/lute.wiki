# Customizing styles

Lute doesn't have "theming" support yet, but you _can_ modify the styles with a simple CSS file, `data/custom_styles/custom_styles.css`.  Create your own `data/custom_styles/custom_styles.css` with whatever styles you want.

For example, to increase the size of the reading pane font, you could put the following in your `custom_styles.css`:

```
/* Change reading text font. */
span.textitem { font-size: 16px; }
```

Note: The file `custom_styles.css` **must be valid CSS**, as it is picked up verbatim and inserted into the HTML.
