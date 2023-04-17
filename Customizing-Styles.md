# Customizing styles

Lute doesn't have "theming" support yet, but you _can_ modify the styles with some simple CSS in your `.env` file.

You can define your own styles to replace the existing styles in `public/css/styles.css`.  Don't edit `styles.css`, just redefine your own.

For example, if you wanted the words to be very large in the reading pane, and the whole site to be comic sans, you could write the following in your `.env` file:

```
CUSTOM_STYLES="
  span.textitem { font-size: 16px; }
  body { font-family: \"Comic Sans MS\" }
"
```

Note the backslashes before the quotes for the Comic Sans MS!

If using Docker, you'll have to restart the containers for the changes to take effect.