# robinferreira.com

Portfolio site for Robin Ferreira, hosted on GitHub Pages at https://robinferreira.com.
One static page (`index.html`) with hash routing: `#works`, `#bio`, `#contact`, and one route per project (`#wear-and-tear`, …).

## Editing content

Everything on the site comes from the `SITE` object at the top of the `<script>` in `index.html`:
name, email, Instagram handle, hero image, portrait, the projects (title, year, medium, dimensions, images),
bio paragraphs, education, awards, exhibitions, and the current show (`showing`, which hides itself after `until`).

### Images

```
img/home.jpg                 front page photo
img/robin.jpg                bio portrait
img/<project-id>/01.jpg      gallery image (about 2000px on the long side)
img/<project-id>/01-s.jpg    small version used on the Recent works grid
```

Each project lists its images in order, e.g. `images: [{ f: "01", w: 2000, h: 1333 }]`.
The first image is the grid cover unless `cover` is set; `pos` sets the crop focus on the grid (CSS object-position).

## Publishing

Push to `main`. GitHub Pages redeploys in about a minute.

## DNS (Domains.co.za)

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | jordanferreira.github.io |

`CNAME` in this repo tells GitHub Pages to serve it at robinferreira.com. Don't delete it.

## Fonts

The design calls for P22 Underground, a paid font (Adobe Fonts / P22). The site uses Cabin from Google Fonts
as a free stand-in; if P22 Underground is loaded (e.g. via an Adobe Fonts web project), the CSS picks it up first.
