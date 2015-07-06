Since KaTeX should aim to be compatible with TeX resp. LaTeX,
sometimes it becomes important to understand what TeX is doing
when processing a given input.
Here are some tips of how to do this.
Feel free to extend this page as you see fit.

## Invoking TeX

There are essentially two ways how to feed commands into `pdflatex` or some other TeX engine:
either write the commands to some `*.tex` file and process that, or launch the process with no arguments,
then you can type arbitrary commands at the `*` prompts.
In the former case, LaTeX will likely stop after generating some debug output, waiting for you to press enter.
If you want to avoid that, pass `--interaction=nonstopmode` before the name of the file.
After the run, most information will be contained in the `*.log` file generated during the run,
while some things are printed to standard output as well.
The command `\tracingonline=1` will make more things fall into that latter class.

## Group types

The `\showlists` command can be used to show the list of a math
formula before it gets turned into fixed boxes.

```tex
\documentclass{article}
\begin{document}
\tracingonline=1
\showboxbreadth=\maxdimen
\showboxdepth=\maxdimen
$1+(2a+3)\showlists$
\end{document}
```

In particular, this shows the classification of atoms into the types
ord, op, bin, rel, open, close, punct and inner,
which is required in several places in KaTeX code.
These types control the spacing between atoms,
according to a table in Chapter 18 of The TeX Book.
Things which are not printed as one of these atoms
can be converted according to the rules of Appendix G of that book.
E.g. Rule 8 states that a `\vcenter` is turned into a `\mathord`.

## Boxes

If you want to examine the relative dimensions of various items,
looking at the box structure may be helpful.

```tex
\documentclass{article}
\begin{document}
\tracingonline=1
\showboxbreadth=\maxdimen
\showboxdepth=\maxdimen
\setbox0=\vbox{$$ 1 + 2 $$}
\showbox0
\end{document}
```

You can pipe the result to `awk '/> \\box.=/,/^$/{print}'`
to extract the box from the rest of the output.

## Other tracing

The [trace package](http://ctan.org/pkg/trace) can be used to show
a lot of details about what is going on internally, while at the same time
trying to hide the internals of particularly verbose commands.

[This post](http://tex.stackexchange.com/q/60491) on the TeX Stack Exchange
provides a list of tracing commands which may be used to debug various aspects.

## Macro definitions

The command `\show` followed by a macro will display the definition of that macro.
This is best done in interactive mode.

```
$ pdflatex
**\documentclass{article}
*\show\TeX
> \TeX=macro:
->T\kern -.1667em\lower .5ex\hbox {E}\kern -.125emX\@.
<*> \show\TeX
```

## Where to find the rules

Most things about TeX are described in The Tex Book by Knuth.
Of course, one can also read the Web (the programming language) sources of TeX.

For LaTeX, reading `latex.ltx` provides the definitions of most commands.
For many math features, `amsmath.sty` and its dependencies are useful starting points.
All these files can be located easily with the help of the `kpsewhich` command line tool.
