By changing the variables in the `fonts.less` file, several properties of the way fonts are used can be changed. Note that this file is the [katex-fonts submodule](https://github.com/KaTeX/katex-fonts/) so be sure to check it out first via `git submodule update --init --recursive`.

### Kinds of fonts used

The default build of KaTeX includes each of the needed fonts in three different formats: `ttf`, `woff`, and `woff2`.

- `ttf`s are included to support old versions of Chrome, Safari, Firefox, etc. (By old, I mean Firefox 3.5, Chrome <5, Safari <=5.1 all of which are no longer supported: see [woff](http://caniuse.com/#search=woff) vs [ttf](http://caniuse.com/#search=ttf)).
- `woff` is the format that is most widely supported (all modern browsers support it), so it probably provides the most benefit to being included. 
- `woff2`s are included for very new versions of Chrome, because they are much smaller and faster to load.

Based on this information and what you want to support with your website, you might decide to include different versions of the fonts besides what comes with the standard installation.

For example, if you wanted to create a trimmed down version of KaTeX, you could only include the `woff` files and gain the most support with the least number of files. To do this:

1. Set `@use-ttf`, and `@use-woff2` to `false` at the top of [fonts.less](https://github.com/KaTeX/katex-fonts/blob/master/fonts.less).
2. Rebuild KaTeX by running `npm run build` from the top-level directory.
3. Include only the `build/fonts/*.woff2` files in your distribution.

### Location of font files

The default build of KaTeX expects the KaTeX fonts to be located in a directory called `fonts` which is a sibling of the `katex.min.css` stylesheet. This can be changed as such:

1. At the top of the [fonts.less](https://github.com/KaTeX/katex-fonts/blob/master/fonts.less) file, set `@font-folder` to the location of your fonts. You can use relative or absolute paths, so setting it to `"/fonts"` would cause it to search for the fonts in a root `fonts` folder, while `"../fonts"` would search in a `fonts` directory one level above the `katex.min.css` file.
2. Rebuild KaTeX by running `npm run build` from the top-level directory.
3. Use the newly generated `build/katex.min.css` file, and place the fonts where you indicated.

### Font Size

The default font-size of KaTeX math is 21% larger than the surrounding text. That can be reset in CSS as, for example,
```css
.katex { font-size: 1em !important; }
```