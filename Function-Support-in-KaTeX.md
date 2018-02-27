Function Support in KaTeX
=========================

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
| `\ddot`      | `\underline` |                        |                     |

***Accent functions inside \\text{…}***

`\'`  `\~` `\.` `\H` `` \` `` `\=`  `\"` `\v` `\^` `\u`  `\r`

## Delimiters

|||||
|----------------------|------------------------|--------------------------------|----------------|
| `( )`                | `\lgroup`<br>`\rgroup` | `\lceil`<br>`\rceil`           | `\uparrow`     |
| `[ ]`                | `\lbrack`<br>`\rbrack` | `\lfloor`<br>`\rfloor`         | `\downarrow`   |
| `{ }`                | `\lbrace`<br>`\rbrace` | `\lmoustache`<br>`\rmoustache` | `\updownarrow` |
| `⟨ ⟩`                | `\langle`<br>`\rangle` | `\lt`<br>`\gt`                 | `\Uparrow`     |
| `\|`                  | `\vert`                | `\ulcorner`<br>`\urcorner`     | `\Downarrow`   |
| `\\|`                 | `\Vert`                | `\llcorner`<br>`\lrcorner`     | `\Updownarrow` |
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

Acceptable line separators include: `\\`, `\cr`, and `\cr[distance]`. *Distance* can be written with any of the [KaTeX units](#units).

The `{array}` environment does not yet support `\hline`.

##HTML

\\href{https://khan.github.io/KaTeX/}{katex}

## Letters

**Greek Letters**

Direct Input: `Γ Δ Θ Λ Ξ Π Σ Υ Φ Ψ Ω`<br>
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
| `\imath`   | `\jmath`  | `\aleph` | `\beth` | `\gimel` |
| `\daleth`  | `\eth`    | `\Finv`  | `\Game` | `\ell`   |
| `\hbar`    | `\hslash` | `\Im`    | `\Re`   | `\wp`    |
| `\partial` | `\nabla`  | `\Bbbk`  |         |          |

Direct Input: `ℂ ℍ ℕ ℙ ℚ ℝ ℤ ∂ ð ∇ ℑ ℓ ℘ ℜ Ⅎ ℵ ℶ ℷ ℸ ⅁`<br> 
`ÀÁÂÃÄÅÆÇÈÉÊËÌÍÎÏÐÑÒÓÔÕÖÙÚÛÜÝÞß<br>àáâãäåçèéêëìíîïðñòóôöùúûüýþÿ`

**Letters inside `\\text{}`**

`\text{…}` will accept functions: `\aa` `\AA` `\ae` `\AE` `\oe` `\OE` `\o` `\O` `\ss` `\i` `\j`

`\text{…}` will also accept Unicode characters from:

| **Script**       | **Unicode Range** | **Script**                  | **Unicode Range** |
|:-----------------|:------------------|:----------------------------|:------------------|
| Latin-1          | 0080 – 00FF       | Malayalam                   | 0D00 – 0D7F       |
| Latin<br>Extended A | 0100 – 017F       | Sinhala                     | 0D80 – 0DFF       |
| Latin<br>Extended B | 0180 – 024F       | Thai                        | 0E00 – 0E7F       |
| Cyrillic         | 0400 – 04FF       | Lao                         | 0E80 – 0EFF       |
| Devanagari       | 0900 – 097F       | Tibetan                     | 0F00 – 0FFF       |
| Bengali          | 0980 – 09FF       | Georgian                    | 10A0 – 10FF       |
| Gurmukhi         | 0A00 – 0A7F       | CJK symbols and punctuation | 3000 – 303F       |
| Gujarati         | 0A80 – 0AFF       | Hiragana                    | 3040 – 309F       |
| Oriya            | 0B00 – 0B7F       | Katakana                    | 30A0 – 30FF       |
| Tamil            | 0B80 – 0BFF       | CJK ideograms               | 4E00 – 9FAF       |
| Telugu           | 0C00 – 0C7F       | Hangul                      | AC00 – D7AF       |
| Kannada          | 0C80 – 0CFF       | Full width punctuation      | FF00 – FF60       |

## Annotation

`\cancel` `\bcancel` `\xcancel` `\sout` `\overbrace` `\underbrace` `\boxed` `\not`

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
| `\space`        | non-breaking space |                       |                                       |
| `\nobreakspace` | non-breaking space |                       |                                       |
| `\space`        | non-breaking space |                       |                                       |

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

Direct Input: `∀ ∴ ∁ ∵ ∃ ∣ ∈ ∉ ∋ ⊂ ⊃ ∧ ∨ ↦ → ← ↔ ℂ ℍ ℕ ℙ ℚ ℝ ℤ`

## Macros

Before macros can be used, they must be defined in the KaTeX [rendering options](https://github.com/Khan/KaTeX#rendering-options). Available functions include:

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

`\frac` `\dfrac` `\tfrac` `\over` `/`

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
⩾ ⪆ ⪌ ⪕ ⪖ ⪯ ⪰ ⪷ ⪸ ⫅ ⫆ ≔ ≕ ⩴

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

Direct Input: `∉ ∤ ∦ ≁ ≆ ≠ ≨ ≩ ≮ ≯ ≰ ≱ ⊀ ⊁ ⊈ ⊉ ⊊ ⊋ ⊬ ⊭ ⊮ ⊯ ⋠ ⋡`<br>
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

Direct Input: `£ ¥ ∇ ∞ · ∠ ∡ ∢ ♠ ♡ ♢ ♣ ♭ ♮ ♯ ✓`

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

G = 1.21 by default, because KaTeX font-size is normally 1.21 × the surrounding font size. This value can be over-ridden by the CSS of an HTML page.