This is a list of TeX functions supported by KaTeX. It is sorted into logical groups.

There is another version of this page, [with working examples](https://khan.github.io/KaTeX/function-support.html).

For a list of things that are not (yet) in KaTeX, there is a [wiki page](https://github.com/Khan/KaTeX/wiki/Things-that-KaTeX-does-not-%28yet%29-support).

## Accents

|||||
|:-------------|:-------------|:-----------------------|:--------------------|
| `'`         | `\grave`     | `\overleftarrow`       | `\overrightarrow`   |
| `''`        | `\hat`       | `\underleftarrow`      | `\underrightarrow`  |
| `^{\prime}` | `\widehat`   | `\overleftrightarrow`  | `\overbrace`        |
| `\acute`     | `\mathring`  | `\underleftrightarrow` | `\underbrace`       |
| `\bar`       | `\tilde`     | `\overgroup`           | `\overlinesegment`  |
| `\breve`     | `\widetilde` | `\undergroup`          | `\underlinesegment` |
| `\check`     | `\vec`       | `\overleftharpoon`     | `\overrightharpoon` |
| `\dot`       | `\overline`  | `\Overrightarrow`      | `\utilde`           |
| `\ddot`      | `\underline` | `\widecheck`           |                     |

***Accent functions inside \\text{…}***

`\'`  `\~` `\.` `\H` `` \` `` `\=`  `\"` `\v` `\^` `\u`  `\r`

## Delimiters

|||||
|----------------------|------------------------|--------------------------------|----------------|
| `( )`                | `\lgroup`<br>`\rgroup` | `\lceil`<br>`\rceil`           | `\uparrow`     |
| `[ ]`                | `\lbrack`<br>`\rbrack` | `\lfloor`<br>`\rfloor`         | `\downarrow`   |
| `{ }`                | `\lbrace`<br>`\rbrace` | `\lmoustache`<br>`\rmoustache` | `\updownarrow` |
| `⟨ ⟩`                 | `\langle`<br>`\rangle` | `\lt`<br>`\gt`                 | `\Uparrow`     |
| `\|`                 | `\vert`                | `\ulcorner`<br>`\urcorner`     | `\Downarrow`   |
| `\\|`                | `\Vert`                | `\llcorner`<br>`\lrcorner`     | `\Updownarrow` |
| `\lvert`<br>`\rvert` | `\lVert`<br>`\rVert`   | `\left.`                       | `\right.`      |
| `\backslash`         |                        |                                |                |

**Delimiter Sizing**

|||||
|-----------|---------|----------|----------|
| `\left`   | `\big`  | `\bigl`  | `\bigr`  |
| `\middle` | `\Big`  | `\Bigl`  | `\Bigr`  |
| `\right`  | `\bigg` | `\biggl` | `\biggr` |
|           | `\Bigg` | `\Biggl` | `\Biggr` |

## Environments

`array` `matrix` `bmatrix` `Bmatrix` `pmatrix` `vmatrix` `Vmatrix` <br>
`aligned` `alignedat` `gathered` `cases` `darray` `dcases`

Acceptable line separators include: `\\`, `\cr`, `\\[distance]`, and `\cr[distance]`. *Distance* can be written with any of the [KaTeX units](#units). `\hline` and `\hdashline` are supported.

The `{array}` environment supports `|` and `:` vertical separators.

The `{array}` environment does not yet support `\cline` or `\multicolumn`.

## HTML

\\href{https://khan.github.io/KaTeX/}{katex}

## Letters

**Greek Letters**

Direct Input: `Α Β Γ Δ Ε Ζ Η Θ Ι Κ Λ Μ Ν Ξ Ο Π Ρ Σ Τ Υ Φ Χ Ψ Ω`<br>
`α β γ δ ϵ ζ η θ ι κ λ μ ν ξ o π ρ σ τ υ ϕ χ ψ ω ε ϑ ϖ ϱ ς φ`

|||||
|---------------|-------------|-------------|---------------|
| `\Gamma`      | `\Delta`    | `\Theta`    | `\Lambda`     |
| `\Xi`         | `\Pi`       | `\Sigma`    | `\Upsilon`    |
| `\Phi`        | `\Psi`      | `\Omega`    |               |
| `\varGamma`   | `\varDelta` | `\varTheta` | `\varLambda`  |
| `\varXi`      | `\varPi`    | `\varSigma` | `\varUpsilon` |
| `\varPhi`     | `\varPsi`   | `\varOmega` |               |
| `\alpha`      | `\beta`     | `\gamma`    | `\delta`      |
| `\epsilon`    | `\zeta`     | `\eta`      | `\theta`      |
| `\iota`       | `\kappa`    | `\lambda`   | `\mu`         |
| `\nu`         | `\xi`       | `\omicron`  | `\pi`         |
| `\rho`        | `\sigma`    | `\tau`      | `\upsilon`    |
| `\phi`        | `\chi`      | `\psi`      | `\omega`      |
| `\varepsilon` | `\varkappa` | `\vartheta` | `\varpi`      |
| `\varrho`     | `\varsigma` | `\varphi`   | `\digamma `   |

**Other Letters**

||||||
|------------|-----------|----------|---------|----------|
| `imath`    | `\eth`    | `\Im`      | `\text{\aa}`   | `\text{\o}`  |
| `\jmath`   | `\Finv`   | `\Re`      | `\text{\AA}`   | `\text{\O}`  |
| `\aleph`   | `\Game`   | `\wp`      | `\text{\ae}`   | `\text{\ss}` |
| `\beth`    | `\ell`    | `\partial` | `\text{\AE}`   | `\text{\i}`  |
| `\gimel`   | `\hbar`   | `\nabla`   | `\text{\oe}`   | `\text{\j}`  |
| `\daleth`  | `\hslash` | `\Bbbk`    | `\text{\OE}`   |              |

Direct Input: `ℂ ℍ ℕ ℙ ℚ ℝ ℤ ∂ ð ∇ ℑ ℓ ℘ ℜ Ⅎ ℵ ℶ ℷ ℸ ⅁`<br> 
`ÀÁÂÃÄÅÆÇÈÉÊËÌÍÎÏÐÑÒÓÔÕÖÙÚÛÜÝÞß<br>àáâãäåçèéêëìíîïðñòóôöùúûüýþÿ`

**Unicode Mathematical Alphanumeric Symbols**

| Item         |  Range        |  Item               |  Range        |
|--------------|---------------|---------------------|---------------|
| Bold         |  A-Z a-z 0-9  |  Double-struck      |  A-Z k        |
| Italic       |  A-Z a-z      |  Sans serif         |  A-Z a-z 0-9  |
| Bold Italic  |  A-Z a-z      |  Sans serif bold    |  A-Z a-z 0-9  |
| Script       |  A-Z          |  Sans serif italic  |  A-Z a-z      |
| Fractur      |  A-Z a-z      |  Monospace          |  A-Z a-z 0-9  |

## Unicode

The letters listed above will render in any KaTeX rendering mode.

If the KaTeX rendering mode is set to `strict: false` or `strict:"warn"` (default), then KaTeX will accept all Unicode letters. The letters not listed above will be rendered from system fonts, not KaTeX-supplied fonts, so their typography may clash. They may also cause small vertical alignment issues. KaTeX has detailed metrics for glyphs in Latin, Greek, and Cyrillic, but other glyphs are treated as if they are each as tall as the letter M.

For Persian composite characters, a user-supplied [plug-in](https://github.com/HosseinAgha/persian-katex-plugin) is under development.

## Annotation

`\cancel` `\bcancel` `\xcancel` `\sout` `\overbrace` `\underbrace` `\boxed` `\not` `\tag` `tag*`

## Line Breaks

KaTeX 0.10.0+ will insert automatic line breaks in inline math after relations or binary operators such as “=” or “+”. These can be suppressed by placing math inside a pair of braces, as in `{F=ma}`.

Hard line breaks are `\\` and `\newline`.

In display math, KaTeX does not insert automatic line breaks. It ignores display math hard line breaks when rendering option `strict: true`.

## Overlap

`\mathllap` `\mathrlap` `\mathclap` `\llap` `\rlap` `\clap` `\smash`

## Spacing

| Function        | Produces           | Function              | Produces                              |
|:----------------|:-------------------|:----------------------|:--------------------------------------|
| `\!`            | – ³∕₁₈ em space    | `\kern{distance}`     | space, width = *distance*             |
| `\,`            | ³∕₁₈ em space      | `\mkern{distance}`    | space, width = *distance*             |
| `\thinspace`    | ³∕₁₈ em space      | `\skip{distance}`     | space, width = *distance*             |
| `\:`            | ⁴∕₁₈ em space      | `\mskip{distance}`    | space, width = *distance*             |
| `\medspace`     | ⁴∕₁₈ em space      | `\hspace{distance}`   | space, width = *distance*             |
| `\;`            | ⁵∕₁₈ em space      | `\hspace\*{distance}` | space, width = *distance*             |
| `\thickspace`   | ⁵∕₁₈ em space      | `\phantom{content}`   | space the width and height of content |
| `\enspace`      | ½ em space         | `\hphantom{content}`  | space the width of content            |
| `\quad`         | 1 em space         | `\vphantom{content}`  | a strut the height of content         |
| `\qquad`        | 2 em space         |                       |                                       |
| `\~`            | non-breaking space |                       |                                       |
| `\space`        |  space             |                       |                                       |
| `\nobreakspace` | non-breaking space |                       |                                       |
| `\space`        |  space             |                       |                                       |

**Notes:**

`distance` will accept any of the [KaTeX units](#units).

`\kern`, `\mkern`, and `\hspace` accept unbraced distances, as in: `\kern1em`.

`\mkern` and `\mskip` will not work in text mode and both will write a console warning for any unit except `mu`.

## Vertical Layout

`x_n` `e^x` `_u^o` `\atop` `\stackrel` `\overset` `\underset` `\raisebox`

## Logic and Set Theory

|||||
|------------|---------------|-------------------|------------------------------|
| `\forall`  | `\complement` | `\therefore`      | `\neg` or `\lnot`            |
| `\exists`  | `\subset`     | `\because`        | `\emptyset` or `\varnothing` |
| `\nexists` | `\supset`     | `\mapsto`         |                              |
| `\in`      | `\mid`        | `\to`             | `\implies`                   |
| `\notin`   | `\land`       | `\gets`           | `\impliedby`                 |
| `\ni`      | `\lor`        | `\leftrightarrow` | `\iff`                       |
| `\notni`   |               |                   |                              |

Direct Input: `∀ ∴ ∁ ∵ ∃ ∣ ∈ ∉ ∋ ⊂ ⊃ ∧ ∨ ↦ → ← ↔ ¬ ℂ ℍ ℕ ℙ ℚ ℝ ℤ`

## Macros

* `\\def\\macroname#1#2…{definition}`
* `\\gdef\\macroname#1#2…{definition}`
* `\\global\\def\\macroname#1#2…{definition}`
* `\\newcommand\\macroname\[numargs]{definition}`
* `\\renewcommand\\macroname\[numargs]{definition}`
* `\\providecommand\\macroname\[numargs]{definition}`

Macros can also be defined in the KaTeX [rendering options](https://github.com/Khan/KaTeX#rendering-options).

Macros accept up to ten arguments: #1, #2, etc.

`\gdef` and `\global\def` macros will persist between math expressions.
Available functions include:

`\mathchoice` `\TextOrMath` `\@ifstar` `\@ifnextchar` `\@firstoftwo` `\@secondoftwo` `\relax`

@ is a valid character for commands, as if `\makeatletter` were in effect.

## Operators

**Big Operators**

|||||
|----------|-------------|-------------|--------------|
| `\sum`   | `\prod`     | `\bigvee`   | `\bigotimes` |
| `\int`   | `\coprod`   | `\bigwedge` | `\bigoplus`  |
| `\iint`  | `\intop`    | `\bigcap`   | `\bigodot`   |
| `\iiint` | `\smallint` | `\bigcup`   | `\biguplus`  |
| `\oint`  |             | `\bigsqcup` |              |

Direct Input: `∫ ∬ ∭ ∮ ∏ ∐ ∑ ⋀ ⋁ ⋂ ⋃ ⨀ ⨁ ⨂ ⨄ ⨆`

**Binary Operators**

|||||
|-------------|-------------------|-------------------|--------------------|
| `+`         | `\cdot`           | `\gtrdot`         | `\pmod`            |
| `-`         | `\cdotp`          | `\intercal`       | `\pod`             |
| `/`         | `\centerdot`      | `\land`           | `\rhd`             |
| `*`         | `\circ`           | `\leftthreetimes` | `\rightthreetimes` |
| `\amalg`    | `\circledast`     | `\ldotp`          | `\rtimes`          |
| `\And`      | `\circledcirc`    | `\lor`            | `\setminus`        |
| `\ast`      | `\circleddash`    | `\lessdot`        | `\smallsetminus`   |
| `\barwedge` | `\Cup`            | `\lhd`            | `\sqcap`           |
| `\bigcirc`  | `\cup`            | `\ltimes`         | `\sqcup`           |
| `\bmod`     | `\curlyvee`       | `\mod`            | `\times`           |
| `\boxdot`   | `\curlywedge`     | `\mp`             | `\unlhd`           |
| `\boxminus` | `\div`            | `\odot`           | `\unrhd`           |
| `\boxplus`  | `\divideontimes`  | `\ominus`         | `\uplus`           |
| `\boxtimes` | `\dotplus`        | `\oplus`          | `\vee`             |
| `\bullet`   | `\doublebarwedge` | `\otimes`         | `\veebar`          |
| `\Cap`      | `\doublecap`      | `\oslash`         | `\wedge`           |
| `\cap`      | `\doublecup`      | `\pm`             | `\wr`              |

Direct Input: `+ - / \* ⋅ ± × ÷ ∓ ∔ ∧ ∨ ∩ ∪ ≀ ⊎ ⊓ ⊔ ⊕ ⊖ ⊗ ⊘ ⊙ ⊚ ⊛ ⊝`<br>
`⊞ ⊟ ⊠ ⊡ ⊺ ⊻ ⊼ ⋇ ⋉ ⋊ ⋋ ⋌ ⋎ ⋏ ⋒ ⋓ ⩞`

**Binomial Coefficients**

`\binom` `\dbinom` `\tbinom` `\choose`

`\atop` is also useful

**Fractions**

`\frac` `\dfrac` `\tfrac` `\cfrac` `\over` `/`

**Math Operators**

|||||
|-----------|---------|-----------------|-----------|
| `\arcsin` | `\cotg` | `\ln`           | `\det`    |
| `\arccos` | `\coth` | `\log`          | `\gcd`    |
| `\arctan` | `\csc`  | `\sec`          | `\inf`    |
| `\arctg`  | `\ctg`  | `\sin`          | `\lim`    |
| `\arcctg` | `\cth`  | `\sinh`         | `\liminf` |
| `\arg`    | `\deg`  | `\sh`           | `\limsup` |
| `\ch`     | `\dim`  | `\tan`          | `\max`    |
| `\cos`    | `\exp`  | `\tanh`         | `\min`    |
| `\cosec`  | `\hom`  | `\tg`           | `\Pr`     |
| `\cosh`   | `\ker`  | `\th`           | `\sup`    |
| `\cot`    | `\lg`   | `\operatorname` |           |

Functions on the right side of this table can take `\limits`.

**sqrt**

`\sqrt`

## Relations

`\stackrel`

||||||
|----------------|------------------|---------------|------------------|---------------------|
| `=`            | `\curlyeqsucc`   | `\gtrapprox`  | `\perp`          | `\succapprox`       |
| `\<`           | `\dashv`         | `\gtreqless`  | `\pitchfork`     | `\succcurlyeq`      |
| `>`            | `\dblcolon`      | `\gtreqqless` | `\prec`          | `\succeq`           |
| `:`            | `\doteq`         | `\gtrless`    | `\precapprox`    | `\succsim`          |
| `\approx`      | `\Doteq`         | `\gtrsim`     | `\preccurlyeq`   | `\Supset`           |
| `\approxeq`    | `\doteqdot`      | `\in`         | `\preceq`        | `\supset`           |
| `\asymp`       | `\eqcirc`        | `\Join`       | `\precsim`       | `\supseteq`         |
| `\backepsilon` | `\eqcolon`       | `\le`         | `\propto`        | `\supseteqq`        |
| `\backsim`     | `\Eqcolon`       | `\leq`        | `\risingdotseq`  | `\thickapprox`      |
| `\backsimeq`   | `\eqqcolon`      | `\leqq`       | `\shortmid`      | `\thicksim`         |
| `\between`     | `\Eqqcolon`      | `\leqslant`   | `\shortparallel` | `\trianglelefteq`   |
| `\bowtie`      | `\eqsim`         | `\lessapprox` | `\sim`           | `\triangleq`        |
| `\bumpeq`      | `\eqslantgtr`    | `\lesseqgtr`  | `\simeq`         | `\trianglerighteq`  |
| `\Bumpeq`      | `\eqslantless`   | `\lesseqqgtr` | `\smallfrown`    | `\varpropto`        |
| `\circeq`      | `\equiv`         | `\lessgtr`    | `\smallsmile`    | `\vartriangle`      |
| `\colonapprox` | `\fallingdotseq` | `\lesssim`    | `\smile`         | `\vartriangleleft`  |
| `\Colonapprox` | `\frown`         | `\ll`         | `\sqsubset`      | `\vartriangleright` |
| `\coloneq`     | `\ge`            | `\lll`        | `\sqsubseteq`    | `\vcentcolon`       |
| `\Coloneq`     | `\geq`           | `\llless`     | `\sqsupset`      | `\vdash`            |
| `\coloneqq`    | `\geqq`          | `\lt`         | `\sqsupseteq`    | `\vDash`            |
| `\Coloneqq`    | `\geqslant`      | `\mid`        | `\Subset`        | `\Vdash`            |
| `\colonsim`    | `\gg`            | `\models`     | `\subset`        | `\Vvdash`           |
| `\Colonsim`    | `\ggg`           | `\multimap`   | `\subseteq`      |                     |
| `\cong`        | `\gggtr`         | `\owns`       | `\subseteqq`     |                     |
| `\curlyeqprec` | `\gt`            | `\parallel`   | `\succ`          |                     |

Direct Input: `= \< > : ∈ ∋ ∝ ∼ ∽ ≂ ≃ ≅ ≈ ≊ ≍ ≎ ≏ ≐ ≑ ≒ ≓ ≖ ≗ ≜ ≡ ≤ ≥ ≦ ≧`<br>
`≫ ≬ ≳ ≷ ≺ ≻ ≼ ≽ ≾ ≿ ⊂ ⊃ ⊆ ⊇ ⊏ ⊐ ⊑ ⊒ ⊢ ⊣ ⊩ ⊪ ⊸ ⋈ ⋍ ⋐ ⋑ ⋔ ⋙ ⋛ ⋞ ⋟ ⌢ ⌣`<br>
`⩾ ⪆ ⪌ ⪕ ⪖ ⪯ ⪰ ⪷ ⪸ ⫅ ⫆ ≲ ⩽ ⪅ ≶ ⋚ ⪋ ⟂ ⊨ ≔ ≕ ⩴`

**Negated Relations**

`\not`

|||||
|--------------|-------------------|---------------------|------------------|
| `\gnapprox`  | `\ngeqslant`      | `\nsubseteq`        | `\precneqq`      |
| `\gneq`      | `\ngtr`           | `\nsubseteqq`       | `\precnsim`      |
| `\gneqq`     | `\nleq`           | `\nsucc`            | `\subsetneq`     |
| `\gnsim`     | `\nleqq`          | `\nsucceq`          | `\subsetneqq`    |
| `\gvertneqq` | `\nleqslant`      | `\nsupseteq`        | `\succnapprox`   |
| `\lnapprox`  | `\nless`          | `\nsupseteqq`       | `\succneqq`      |
| `\lneq`      | `\nmid`           | `\ntriangleleft`    | `\succnsim`      |
| `\lneqq`     | `\notin`          | `\ntrianglelefteq`  | `\supsetneq`     |
| `\lnsim`     | `\notni`          | `\ntriangleright`   | `\supsetneqq`    |
| `\lvertneqq` | `\nparallel`      | `\ntrianglerighteq` | `\varsubsetneq`  |
| `\ncong`     | `\nprec`          | `\nvdash`           | `\varsubsetneqq` |
| `\ne`        | `\npreceq`        | `\nvDash`           | `\varsupsetneq`  |
| `\neq`       | `\nshortmid`      | `\nVDash`           | `\varsupsetneqq` |
| `\ngeq`      | `\nshortparallel` | `\nVdash`           |                  |
| `\ngeqq`     | `\nsim`           | `\precnapprox`      |                  |

Direct Input: `∉ ∌ ∤ ∦ ≁ ≆ ≠ ≨ ≩ ≮ ≯ ≰ ≱ ⊀ ⊁ ⊈ ⊉ ⊊ ⊋ ⊬ ⊭ ⊮ ⊯ ⋠ ⋡`<br>
`⋦ ⋧ ⋨ ⋩ ⋬ ⋭ ⪇ ⪈ ⪉ ⪊ ⪵ ⪶ ⪹ ⪺ ⫋ ⫌`

## Arrows

|||||
|---------------------|------------------------|----------------------|----------------------|
| `\circlearrowleft`  | `\Leftarrow `          | `\looparrowright`    | `\rightrightarrows`  |
| `\circlearrowright` | `\leftarrowtail`       | `\Lsh`               | `\rightsquigarrow`   |
| `\curvearrowleft`   | `\leftharpoondown`     | `\mapsto`            | `\Rrightarrow`       |
| `\curvearrowright`  | `\leftharpoonup`       | `\nearrow`           | `\Rsh`               |
| `\dashleftarrow`    | `\leftleftarrows`      | `\nleftarrow`        | `\searrow`           |
| `\dashrightarrow`   | `\leftrightarrow`      | `\nLeftarrow`        | `\swarrow`           |
| `\downarrow`        | `\Leftrightarrow`      | `\nleftrightarrow`   | `\to`                |
| `\Downarrow`        | `\leftrightarrows`     | `\nLeftrightarrow`   | `\twoheadleftarrow`  |
| `\downdownarrows`   | `\leftrightharpoons`   | `\nrightarrow`       | `\twoheadrightarrow` |
| `\downharpoonleft`  | `\leftrightsquigarrow` | `\nRightarrow`       | `\uparrow`           |
| `\downharpoonright` | `\Lleftarrow`          | `\nwarrow`           | `\Uparrow`           |
| `\gets`             | `\longleftarrow`       | `\restriction`       | `\updownarrow`       |
| `\hookleftarrow`    | `\Longleftarrow`       | `\rightarrow`        | `\Updownarrow`       |
| `\hookrightarrow`   | `\longleftrightarrow`  | `\Rightarrow`        | `\upharpoonleft`     |
| `\iff`              | `\Longleftrightarrow`  | `\rightarrowtail`    | `\upharpoonright`    |
| `\impliedby`        | `\longmapsto`          | `\rightharpoondown`  | `\upuparrows`        |
| `\implies`          | `\longrightarrow`      | `\rightharpoonu`p    |                       |
| `\leadsto`          | `\Longrightarrow`      | `\rightleftarrows`   |                       |
| `\leftarrow`        | `\looparrowleft`       | `\rightleftharpoons` |                       |

Direct Input∷ `← ↑ → ↓ ↔ ↕ ↖ ↗ ↘ ↙ ↚ ↛ ↞ ↠ ↢ ↣ ↦ ↩ ↪ ↫ ↬ ↭ ↮ ↰ ↱ ↶ ↷ ↺ ↻ ↼ ↽`<br>
`↾ ↾ ↿ ⇀ ⇁ ⇂ ⇃ ⇄ ⇆ ⇇ ⇈ ⇉ ⇊ ⇋ ⇌ ⇍ ⇎ ⇏ ⇐ ⇑ ⇒ ⇓ ⇔ ⇕ ⇚ ⇛ ⇝ ⇠ ⇢ ⟵ ⟶ ⟷ ⟸ ⟹ ⟺ ⟼`

**Extensible Arrows**

||||
|-----------------------|--------------------|-----------------------|
| `\xrightarrow`        | `\xRightarrow`     | `\xrightharpoonup`    |
| `\xrightarrow`        | `\xmapsto`         | `\xrightharpoondown`  |
| `\xleftarrow`         | `\xLeftarrow`      | `\xleftharpoonup`     |
| `\xleftrightarrow`    | `\xLeftrightarrow` | `\xleftharpoondown`   |
| `\xhookleftarrow`     | `\xhookrightarrow` | `\xrightleftharpoons` |
| `\xtwoheadrightarrow` | `\xlongequal`      | `\xleftrightharpoons` |
| `\xtwoheadleftarrow`  | `\xtofrom`         |                       |

Extensible arrows all can take an optional argument.

## Style

**Class Assignment**

`\mathbin` `\mathclose` `\mathinner` `\mathop`
`\mathopen` `\mathord` `\mathpunct` `\mathrel`

**Color**

`\color` `\textcolor` `\colorbox`

For color definition, KaTeX color functions will accept the standard HTML [predefined color names](https://www.w3schools.com/colors/colors-names.asp). They will also accept an RGB argument in CSS hexa­decimal style.

**Font**

||||||
|---------------|---------------|-----------|------------|-------------|
| `\mathrm`     | `\mathbf`     | `\mathit` | `\mathsf`  | `\mathtt`   |
| `\textrm`     | `\textbf`     | `\textit` | `\textsf`  | `\texttt`   |
| `\rm`         | `\bf`         | `\it`     | `\sf`      | `\tt`       |
| `\textnormal` | `\bold`       | `\Bbb`    | `\mathcal` | `\frak`     |
| `\text`       | `\boldsymbol` | `\mathbb` | `\mathscr` | `\mathfrak` |
|               | `\bm`         |           |            |             |

One can stack font family, font weight, and font shape by using the `\textXX` versions of the font functions. 

**Size**

`\Huge` `\huge` `\LARGE` `\Large` `\large` `\normalsize` `\small` `\footnotesize` `\scriptsize` `\tiny`

**Style**

`\displaystyle` `\textstyle` `\scriptstyle` `\scriptscriptstyle` `\limits` `\nolimits` `\verb` `\text`

`\text{…}` will accept nested `\$…\$` fragments and render them in math mode.

## Symbols and Punctuation

|||||
|----------------------|-----------------------|-------------------|------------------|
| `%` comment          | `\Box`                | `\dots`           | `\checkmark`     |
| `%`                  | `\square`             | `\cdots`          | `\dag`           |
| `#`                  | `\blacksquare`        | `\ddots`          | `\dagger`        |
| `\&`                 | `\triangle`           | `\ldots`          | `\textdagger`    |
| `\_`                 | `\triangledown`       | `\vdots`          | `\ddag`          |
| `\textunderscore`    | `\triangleleft`       | `\mathellipsis`   | `\ddagger`       |
| `--`                 | `\triangleright`      | `\textellipsis`   | `\textdaggerdbl` |
| `\textendash`        | `\bigtriangledown`    | `\flat`           | `\\$`            |
| `---`                | `\bigtriangleup`      | `\natural`        | `\textdollar`    |
| `\textemdash`        | `\blacktriangle`      | `\sharp`          | `\pounds`        |
| `\``                 | `\blacktriangledown`  | `\circledR`       | `\textsterling`  |
| `\textquoteleft`     | `\blacktriangleleft`  | `\circledS`       | `\yen`           |
| `\text{\lq}`         | `\blacktriangleright` | `\clubsuit`       | `\surd`          |
| `\textquoteright`    | `\diamond`            | `\diamondsuit`    | `\degree`        |
| `\text{\rq}`         | `\Diamond`            | `\heartsuit`      | `\diagdown`      |
| `\textquotedblleft`  | `\lozenge`            | `\spadesuit`      | `\diagup`        |
| `"`                  | `\blacklozenge`       | `\angle`          | `\mho`           |
| `\textquotedblright` | `\star`               | `\measuredangle`  | `\maltese`       |
| `\colon`             | `\bigstar`            | `\sphericalangle` | `\text{\P}`      |
| `\backprime`         | `\textbar`            | `\top`            | `\text{\S}`      |
| `\prime`             | `\textbardbl`         | `\bot`            | `\nabla`         |
| `\textless`          | `\textbraceleft`      | `\textbraceright` | `\infty`         |
| `\textgreater`       | `\KaTeX`              | `\LaTeX`          | `\TeX`           |

Direct Input: `£ ¥ ∇ ∞ · ∠ ∡ ∢ ♠ ♡ ♢ ♣ ♭ ♮ ♯ ✓ …  ⋮  ⋯  ⋱  ! ‼`

## Units

In KaTeX, units are proportioned as they are in TeX.<br>
KaTeX units are different than CSS units.

|  KaTeX Unit    | Value                   | KaTeX Unit     | Value              |
|:--------------:|:------------------------|:--------------:|:--------------------|
| em             | CSS em                  | bp             | 1/72​ inch × F × G   |
| ex             | CSS ex                  | pc             | 12 KaTeX pt         |
| mu             | 1/18 CSS em             | dd             | 1238/1157​ KaTeX pt  |
| pt             | 1/72.27 inch × F × G    | cc             | 14856/1157 KaTeX pt |
| mm             | 1 mm × F × G            | nd             | 685/642 KaTeX pt    |
| cm             | 1 cm × F × G            | nc             | 1370/107​ KaTeX pt   |
| in             | 1 inch × F × G          | sp             | 1/65536 KaTeX pt    |

where:

F = (font size of surrounding HTML text)/(10 pt)

G = 1.21 by default, because KaTeX font-size is normally 1.21 × the surrounding font size. This value [can be over-ridden](https://github.com/Khan/KaTeX/wiki/Font-Options#user-content-font-size) by the CSS of an HTML page.