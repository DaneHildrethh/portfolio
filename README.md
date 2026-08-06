# Data portfolio

Quarto website, published to GitHub Pages.

## Local preview

    quarto preview

Opens at `localhost:4200` and live-reloads on save.

## Publish

    quarto publish gh-pages

First run creates the `gh-pages` branch and configures the remote. After that,
the same command redeploys.

## Structure

    _quarto.yml           site config, navbar, fonts
    styles.scss           theme — palette and type live here
    index.qmd             landing page, project rows
    about.qmd             bio
    projects/*.qmd        one case study per file
    projects/images/      figures

## Adding a project

Copy any file in `projects/`, edit the front matter, add a `.project-row`
block to `index.qmd` pointing at it.

## Search and replace before publishing

- `YOUR-USERNAME` — GitHub and LinkedIn handles
- `[N]`, `[metric]`, `[model]`, `[tools]` — real values
- Bracketed prompts in each case study — your own writing
