# altair_cheatsheet

Vega-Altair cheatsheets built with the [Quarto](https://quarto.org/) engine.

| Language | HTML | PDF |
| --- | --- | --- |
| English | [altair_en.html](htmls/altair_en.html) | [Vega-Altair v6 CHEATSHEET EN.pdf](pdfs/Vega-Altair%20v6%20CHEATSHEET%20EN.pdf) |
| Russian | [altair_ru.html](htmls/altair_ru.html) | [Vega-Altair v6 CHEATSHEET RU.pdf](pdfs/Vega-Altair%20v6%20CHEATSHEET%20RU.pdf) |

## Requirements

- [Quarto](https://quarto.org/docs/get-started/) 1.9+
- Python 3.9+ with Jupyter, Altair 6, and `vega_datasets`

```bash
pip install altair vega_datasets jupyter
```

## Build

The main build command is `quarto render`. From the repository root, render both cheatsheets with:

```bash
quarto render source/altair_en.qmd --output-dir ../htmls
quarto render source/altair_ru.qmd --output-dir ../htmls
```

To build a single language:

```bash
quarto render source/altair_en.qmd --output-dir ../htmls
```

Rendered pages are written to `htmls/altair_en.html` and `htmls/altair_ru.html`. They are self-contained (`embed-resources: true`), so each HTML file can be shared on its own.

For live preview while editing:

```bash
quarto preview source/altair_en.qmd
```

PDF versions in `pdfs/` are exported from the rendered HTML via the browser's **Print to PDF**.

## Project structure

```text
source/
  altair_en.qmd   # English cheatsheet
  altair_ru.qmd   # Russian cheatsheet
  custom.scss     # Quarto theme overrides
  _brand.yaml     # Brand (fonts, colors)
  img/            # Icons and images
htmls/            # Rendered self-contained HTML
pdfs/             # PDF exports
```
