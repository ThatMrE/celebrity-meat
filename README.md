# LONG PIG

A one-night Halloween performance-art site for **LONG PIG**, a celebrity meat tasting at Mabuhay Gardens (the Fab Mab). The bait is cannibalism. The reveal is cultivated pork. *Soylent Green was people. This is pork.*

**Live:** https://celebrity-meat.netlify.app

Static HTML, CSS, and SVG. There is no build step and no dependency install. Netlify publishes the repository root (`publish = "."` in `netlify.toml`).

## Pages

- [`index.html`](index.html) — Halloween “Modest Proposal” (the live homepage)
- [`loud.html`](loud.html) — louder carnival cut
- [`elegant.html`](elegant.html) — biopunk / clinical cut
- [`LONG_PIG_one_pager_spooky.md`](LONG_PIG_one_pager_spooky.md) — event one-pager

Social stills live in `thumbnails/`.

## Local preview

From the repo root:

```bash
python3 -m http.server 8080
```

Then open:

- http://localhost:8080
- http://localhost:8080/loud.html
- http://localhost:8080/elegant.html

The files also open directly in a browser. Use the local server when you want the favicon and root-relative paths to resolve the way they do on Netlify.

## Deploy

Push to the connected Netlify site, or from this folder:

```bash
netlify deploy --prod
```

The publish directory is the repo root, so the HTML pages stay tracked. Do not commit `node_modules/`, `.netlify/`, `dist/`, or zip archives of the site.

## License

MIT. Copyright 2026 Elliot Roth. See [LICENSE](LICENSE).
