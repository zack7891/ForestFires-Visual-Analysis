# ForestFires-Visual-Analysis

**[Open in the browser](https://zack7891.github.io/ForestFires-Visual-Analysis/)**

Visual analysis of forest fire counts in the Brazilian Amazon by year and state.

## What's here

- `amazon.Rmd`: R Markdown source (tidyverse, plotly, ggmap, gganimate). Its knit step writes the page to `docs/index.html`.
- `docs/index.html`: the rendered page published through GitHub Pages.
- `docs/_config.yml`: Jekyll theme setting.
- `ForestFires-Visual-Analysis.Rproj`: RStudio project file.

## How to run

Not run end to end in this check. The Rmd reads `~/amazon/amazon.csv`, which is not in the repo, and it needs the `ggmap` package (`mutate_geocode()` also needs a Google geocoding API key).

What was verified: the R code in `amazon.Rmd` extracts with `knitr::purl` and parses without syntax errors (R 4.3.3). To render with the data in place, put `amazon.csv` at `~/amazon/amazon.csv` and run `rmarkdown::render("amazon.Rmd")`.
