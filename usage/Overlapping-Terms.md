> Feature initially released in v2.0.7

Sometimes Terms you define may "overlap", so Lute displays those with an extra indicator.

For example, suppose you're studying Spanish, and you have defined two Terms: "tengo un gato", and "un gato bueno y gordo".  If you were reading a book with text "Tengo un gato bueno y gordo.", Lute displays that like this:

TODO IMAGE

The small "+" sign next to the "bueno y gordo" indicates that the full Term "un gato bueno y gordo" is _partially overlapped by the preceding term.

If you hover over the "+ bueno y gordo", you'll see the full term:

TODO IMAGE

and clicking on it will open the Term form with the full term as well:

TODO IMAGE

If you don't like the "+" sign as the overlap indicator, you can customize it using a [custom style](Customizing-Styles):

```
/* content in data/custom_styles/custom_styles.css */
span.overlapped:before {
   content: "\00BA";
   color: green;
}
```

which gives this:

TODO IMAGE