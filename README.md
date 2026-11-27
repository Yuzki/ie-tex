# ie-tex

Unicode transliteration packages for several Indo-European philology workflows.

This repository currently provides six LaTeX packages:

| Package | Command | Scope |
| --- | --- | --- |
| `translit-sanskrit.sty` | `\translitSanskrit{...}` | Sanskrit transliteration |
| `translit-proto-indo-european.sty` | `\translitProtoIndoEuropean{...}` | Proto-Indo-European transliteration |
| `translit-proto-indo-iranian.sty` | `\translitProtoIndoIranian{...}` | Proto-Indo-Iranian transliteration |
| `translit-avestan.sty` | `\translitAvestan{...}` | Avestan transliteration |
| `translit-armenian.sty` | `\translitArmenian{...}` | Classical Armenian transliteration (Hübschmann–Meillet) |
| `translit-dravidian.sty` | `\translitDravidian{...}` | Dravidian transliteration (Tamil Lexicon / DEDR; Tulu ɯ ɛ) |

The packages convert ASCII-oriented input conventions into Unicode output. The exact replacement rules are package-specific and are regression-tested in `testfiles/`.

## Requirements

- A modern LaTeX distribution with `expl3` and `xparse`
- A Unicode-capable engine is recommended for document output
  - `lualatex` is the engine used by the automated regression tests
  - `xelatex` has also been smoke-tested successfully in this repository
- A font with broad Unicode coverage is strongly recommended when typesetting the output
  - Good options include `FreeSerif` and the `Noto` family

## Quick Start

```tex
\documentclass{article}
\usepackage{fontspec}
\setmainfont{FreeSerif}

\usepackage{translit-sanskrit}
\usepackage{translit-proto-indo-european}

\begin{document}
\translitSanskrit{;aa .t .s .m}

\translitProtoIndoEuropean{g'h gwh h1}
\end{document}
```

If you only need one language, load just that package.

## Input Conventions

The input syntax is intentionally compact and rule-driven. A few examples:

- Sanskrit: `;aa`, `:aa`, `.t`, `.d`, `;s`, `.s`, `.m`
- Proto-Indo-European: `g'h`, `gwh`, `h1`, `h2`, `h3`
- Proto-Indo-Iranian: `;ch`, `;jh`, `:jh`, `sh`, `zh`
- Avestan: `;kh`, `xw`, `xv`, `.n`, `;sh`
- Armenian: `ch` (cʻ), `^c` (č), `^ch` (čʻ), `:r` (ṙ), `.e` (ə), `ee` (ē)
- Dravidian: `,u` (ɯ), `,e` (ɛ), `,r` `,n` `,l` (ṟ ṉ ḻ), `;l` (ḷ), `.t` (ṭ)

Shared grammar (all packages but Sanskrit TF, which is kept as it is): a doubled
vowel is long; `;` is an acute (on consonants too: ś ń ḱ ǵ ć j́ ź); `:` is a
grave on vowels and a dot above on consonants (ṅ ṙ); `.` is a dot below (ring
below for syllabic r l m n in the proto-languages); `,` marks a short or other
vowel quality (Tulu ɯ ɛ, Avestan å) and other marks below (t̰ ṟ ṉ ḻ); C+`h` is an
aspirate (Avestan: the fricatives ϑ δ γ x); `^` is a haček (č ǰ); `{}` keeps
letters apart.

For the authoritative behavior, see the package sources and the regression expectations in `testfiles/*.tlg`.

## Testing

This project uses `l3build`.

Run the full regression suite:

```powershell
l3build check
```

Update a saved expectation after an intentional change:

```powershell
l3build save translit-sanskrit
```

The smoke test `testfiles/smoke-all-packages.lvt` verifies that all four public packages load together in one document.

## Repository Layout

- `translit-core.sty`: shared ordered-replacement engine
- `translit-*.sty`: public language packages
- `testfiles/`: regression inputs and expected logs
- `build.lua`: `l3build` configuration

## Compatibility

This refactor removed the old `legacy/` package names and commands. The current public API is the `translit-*` package set listed above.
