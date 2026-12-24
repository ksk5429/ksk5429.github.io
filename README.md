# ksk5429.github.io

Landing page of Kyeong Sun Kim: <https://ksk5429.github.io/>. It links to the
[research profile](https://ksk5429.github.io/research/), the
[research notes](https://ksk5429.github.io/research-notes/) and the
[code on GitHub](https://github.com/ksk5429).

## Status

| | |
|---|---|
| Stage | In use since 25 November 2026 |
| Works today | The page and its three links answer. An automatic accessibility test (axe) finds no violation |
| Not yet | The source file `index.qmd` is not in this repository, so the page cannot be rebuilt from here |
| Last checked | 25 Dec 2026, by an AI agent (links and accessibility test); no person has checked this |

## How it works

`index.html` is one self-contained file (4.2 MB), built with Quarto 1.11.9 from a single `index.qmd`. GitHub Pages serves
it directly from the `master` branch, and `.nojekyll` switches off GitHub's own page builder. A push to `master`
therefore changes the public page.

The earlier site (2015) stays in the git history.
