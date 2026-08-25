# Lei Zan Research Site

A lightweight static portfolio for research and AI engineering work.

The visible navigation has three parts: Bio, Publications, and Awards. Work experience, education, and research interests are organised within the Bio section.

## Preview locally

From this directory, run:

```bash
python3 -m http.server 4173
```

Then open `http://127.0.0.1:4173`.

## Main files

- `index.html`: biography, publications, experience, education, and external links
- `styles.css`: visual system and responsive layouts
- `script.js`: mobile navigation, publication filtering, and active section state
- `assets/`: portrait and English/French CV files

## Updating publications

Copy one `.publication` article in `index.html`, update its text and links, and set `data-category` to one or more of `causality`, `agents`, or `timeseries` so that the filters continue to work.

The folder can be published directly with GitHub Pages, Netlify, Cloudflare Pages, or any static web host.

## GitHub Pages

Create a public repository named `leizan.github.io`, place these files at its root, and publish the `main` branch through GitHub Pages. The production URL will be `https://leizan.github.io/`.

After publication, add this URL as a URL-prefix property in Google Search Console, verify ownership using the HTML-file method, submit `https://leizan.github.io/sitemap.xml`, and request indexing for the homepage.
