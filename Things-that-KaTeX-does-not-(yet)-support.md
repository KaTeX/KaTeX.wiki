This is a list of functions, features, and extensions that KaTeX does not currently support. It is **not** comprehensive. Sources include KaTeX’s GitHub [Issues pages](https://github.com/khan/katex/issues) and the list at <http://utensil-site.github.io/available-in-katex/>.

Things in KaTeX master that are not yet released
-------------

Auto-break (#327, #1023)

\hline

Unicode ° ≘ ≙ ≚ ≛ ≝ ≞ ≟ ≪ ⋘

Unicode Greek capitals: ΑΒΕΖΗΙΚΜΝΟΡΤΧ

Unicode: 𝐀𝐁𝐂𝐃𝐄𝐅𝐆𝐇𝐈𝐉𝐊𝐋𝐌𝐍𝐎𝐏𝐐𝐑𝐒𝐓𝐔𝐕𝐖𝐗𝐘𝐙

𝐚𝐛𝐜𝐝𝐞𝐟𝐠𝐡𝐢𝐣𝐤𝐥𝐦𝐧𝐨𝐩𝐪𝐫𝐬𝐭𝐮𝐯𝐰𝐱𝐲𝐳

𝑨𝑩𝑪𝑫𝑬𝑭𝑮𝑯𝑰𝑱𝑲𝑳𝑴𝑵𝑶𝑷𝑸 𝑹𝑺𝑻𝑼𝑽𝑾𝑿𝒀𝒁

𝒂𝒃𝒄𝒅𝒆𝒇𝒈𝒉𝒊𝒋𝒌𝒍𝒎𝒏𝒐𝒑𝒒𝒓𝒔𝒕𝒖𝒗𝒘𝒙𝒚𝒛

𝔅 𝔇 𝔈 𝔉 𝔊 𝔍 𝔎 𝔏 𝔐 𝔑 𝔒 𝔓 𝔔 𝔖 𝔗 𝔘 𝔙 𝔚 𝔛 𝔜

𝔞 𝔟 𝔠 𝔡 𝔢 𝔣 𝔤 𝔥 𝔦 𝔧 𝔨 𝔩 𝔪 𝔫 𝔬 𝔭 𝔮 𝔯 𝔰 𝔱 𝔲 𝔳 𝔴 𝔵 𝔶 𝔷

𝔸 𝔹 𝔻 𝔼 𝔽 𝔾 𝕀 𝕁 𝕂 𝕃 𝕄 𝕆 𝕊 𝕋 𝕌 𝕍 𝕎 𝕏 𝕐

𝒜 𝒞 𝒟 𝒢 𝒥 𝒦 𝒩 𝒪 𝒫 𝒬 𝒮 𝒯 𝒰 𝒱 𝒲 𝒳 𝒴 𝒵

Unicode delimiters: ⌊  ⌋ ⌈ ⌉ ⟮  ⟯ ⟨ ⟩ ⎰ ⎱ ┌  ┐ └  ┘

\yen in text mode

\copyright, \textregistered, \textcircled

Array nuances
-------------

\\cline, \\multicolumn, \\hfill, \\vline (#269)

Characters for direct input
----------

⊥ ⊨ ⋗ ⋖ © ∌ € ₹ ₽

Fonts
-----

Blackboard bold for small letters and digits (#473)

\\cal

\\oldstyle

\\pmb

\\textsc, i.e., small caps (#471)

Persian, Arabic alphabet and numerals (#212 and #729)

Upright lower-case Greek (#564)

Functions from LaTeX packages
-----------------------------

astrosymbols (#373)

\\above

\\atopwithdelims, \\overwithdelims

\\bigominus, \\bigoslash, \\bigsqcap   (#1222)

\\brace, \\brack

\\buildrel

\\cancelto

\\cfrac (#85)

\\dddot

\\euro

\\genfrac

\\iddots (#1223)

\\includegraphics (#898)

\\leftroot, \\uproot

\\newline (#171)

\\oiint, \\oiiint (#392)

\\operatorname* (#1242)

\\overbracket, \\underbracket

\\projlim, \\varprojlim, \\injlim, \\varinjlim, \\varliminf, \\varlimsup

\\sideset

\\substack

\\tag (#899)

\\widecheck  (#1221)

\\wideparen (#560)

\\phase

\\angl

Measurement, spacing, shifts
----------------------------

\\>

\\hskip

\\moveleft, \\moveright

\\mspace

\\negthickspace, \\negthinspace

\\raise*distance*

\\rotatebox (#681)

\\scalebox

\\setlength (#687)

\\shoveleft, \\shoveright

\\skew

\\strut

\\vcenter

Functions from KaTeX Extensions that don’t yet exist
----------------------------------------------------

\\ce (#50)

\\class, \\cssId (#90)

Modes
-----

Extension architecture (#762)

Right-to-left (#343)

\\def, \\newcommand (#250) (KaTeX macros can be defined in the [rendering options](https://github.com/Khan/KaTeX#rendering-options))

\\DeclareMathOperator

\\definecolor (#750)

\\newenvironment (#37)

\\renewcommand, \\renewenvironment

\\require

Automatic left/right delimiters, as in `nath` package (#806)

Equation numbering (#350)

Canvas output

SVG output (#375)

Intermediate representation (HAST?)

Macros
------

\\if, \\fi, \\ifx, \\else, \\ifmmode

\\def, \\newcommand

MathJax non-standard functions
------------------------------

|||
|----------------|-------------------------------|
| \\array        | KaTeX supports \\begin{array} |
| \\cases        | KaTeX supports \\begin{cases} |
| \class, \cssId |                               |
| \\enclose      |                               |
| \\mathtip      |                               |
| \\Newextarrow  |                               |
| \\Rule         | KaTeX supports \\rule         |
| \\Space        | KaTeX supports \\space        |
| \\texttip      |                               |
| \\Tiny         | KaTeX supports \\tiny         |
| \\unicode      |                               |
