# dessert

Values written to and read from any format, with no tree in between: `@Dessert` derives both ways for a struct or an enum.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [git("github.com/som-language/dessert", "main")] }
```

Then `use dessert`. The doc at the top of `dessert.som` has an example.
