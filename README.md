# IÜD / Universität Heidelberg beamer theme

A LaTeX beamer theme in the look of the Universität Heidelberg websites
(www.uni-heidelberg.de and institute sites such as www.iued.uni-heidelberg.de):

- Roboto, headings in bold upper case
- white pages, dark grey text, red (`#cc0130`) used sparingly: arrows as
  list bullets, section numbers, alert blocks
- header as on the websites: current section as a small uppercase label on the
  left, institute logo + university logo on the right
- title page with a "hero" band: a photo or a red band, with the title in white
- section pages with a hairline from the left edge, a red section number, and a
  large pale "ghost" word behind the heading
- blocks as light grey "cards"; alert blocks as red cards
- footer: hairline (optionally a red progress bar), institute · title · author,
  page number

Colours are in `unihdcolours.sty`: the web palette (`WebRed`, `WebDark`,
`WebGray`, `WebLine`, `WebCard`, ...) taken from the university website's
stylesheet, and the print CD colours (`UniRed`, `UniRedOutline`, `UniSand`) from
the [CD manual](https://www.uni-heidelberg.de/md/zentral/einrichtungen/rektorat/kum/corporatedesign/unihd_cdhandbuch.pdf).

## Usage

```latex
\documentclass{beamer}            % or [aspectratio=169]
\usetheme[<options>]{iued}
\graphicspath{{figures/}}         % the logos live in figures/

\title{My Talk}
\subtitle{with a subtitle}
\author{Name}
\institute[Short name]{Full name of the institute}
\date{31.12.2026}
\secondarylogo{iued-logo.pdf}     % optional: institute logo in the header
\titlebackground{photo.jpg}       % optional: photo for the title page
```

The short forms of `\institute`, `\title` and `\author` (in square brackets)
appear in the footer. `\titlebackground` scales the photo to cover the band and
darkens it, so the white title stays readable. Landscape photos work best.

### Options

| option         | effect                                                  |
|----------------|---------------------------------------------------------|
| `bw`           | black-and-white university logo                         |
| `progressbar`  | red progress bar on the footer hairline                 |
| `sectionpages` | divider slide at every `\section`                        |
| `blocks=<s>`   | block style, see below (default `A`)                    |

### Block styles

Eight styles for `block`, `alertblock` and `exampleblock`, after elements of
the university websites. Choose one for the whole talk with
`\usetheme[blocks=E]{iued}` (or `blocks=teaser`), or switch at any point with
`\blockstyle{<style>}`. Used inside a frame, it applies to that frame only.

| style | name       | look                                                   |
|-------|------------|--------------------------------------------------------|
| A     | `card`     | grey card; alert = red card (news teasers, buttons)    |
| B     | `outline`  | white box with grey hairline border                    |
| C     | `edge`     | grey card with a red line on the left                  |
| D     | `label`    | no box: short line + small uppercase label             |
| E     | `teaser`   | grey card, uppercase label, red arrow bottom right     |
| F     | `hairline` | grey separator lines above and below                   |
| G     | `tab`      | title as a small red "button" tab                      |
| H     | `topline`  | grey card with a red line on top                       |

`blockstyles.tex` shows all of them. The styles are defined in
`beamerinnerthemeiued.sty` and use `tcolorbox`.

Compile with pdfLaTeX, XeLaTeX or LuaLaTeX. For CJK scripts, see the comments
in `talk.tex`, which is also the example presentation.

## Notes

- The university logo is protected: it may be used only for university
  purposes and must not be altered.
- `figures/iued-logo.pdf` was cropped from the IÜD website header graphic.

[Original theme](https://github.com/tugi/ZAH_beamer) by Bjoern Malte Schaefer,
Jean-Claude Waizmann and Tim Tugendhat (tugendhat@uni-heidelberg.de).
