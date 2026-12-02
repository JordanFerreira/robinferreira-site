# robinferreira.com

Static site for Robin Ferreira, hosted on GitHub Pages at https://robinferreira.com.

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | Holding page ("coming soon") shown at robinferreira.com until launch |
| `preview/index.html` | The full site, viewable at robinferreira.com/preview/ (hidden from search engines) |
| `preview/img/` | Artwork, hero and portrait images |
| `CNAME` | Tells GitHub Pages to serve this repo at robinferreira.com. Don't delete it. |

## Editing content

All content lives in the `SITE` object at the top of the `<script>` in `preview/index.html`:
name, email, Instagram handle, the hero image, the portrait, the works (title, year, medium, size, `src`),
bio paragraphs, education, exhibitions and the current show.

For each artwork, set `src` to the image path, e.g. `"img/untitled-1.jpg"`. If `src` is empty, the site shows a
placeholder in the proportions given by `ph: [width, height, colour]`. Once the real content is in, set `sample: false`.

Images: export JPGs around 2000px on the long side, under ~500 KB each.

## Launching

1. Move `preview/index.html` and `preview/img/` to the repo root, replacing the holding page.
2. Remove the `<meta name="robots" content="noindex">` line.
3. Commit and push. GitHub Pages redeploys in about a minute.

## DNS (Domains.co.za)

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<github-username>.github.io` |

## Fonts

The design calls for P22 Underground, a paid font (Adobe Fonts / P22). The site uses Cabin from Google Fonts
as a free stand-in. If P22 Underground is loaded (e.g. via an Adobe Fonts web project), the CSS picks it up first.
