# Sumac & Salt

Marketing site for the Sumac & Salt spice and salt brand.

## About this project

`Sumac & Salt.dc.html` is the actual site. It's exported from a design
tool in a custom `.dc.html` format: instead of plain HTML, the page is a
template (`{{ ... }}` bindings, `<sc-if>` conditionals, a `Component` class)
that gets rendered into real DOM by `support.js` (a small React-based
runtime). That runtime expects `window.React` and `window.ReactDOM` to
already be loaded, so the page includes React/ReactDOM from a CDN before
`support.js`.

Two things follow from that:

- **It won't render correctly if you just double-click the file** (`file://`)
  — the runtime fetches the page over HTTP to re-parse it, which browsers
  block for local files. Serve it over HTTP instead (see below).
- `Canvas.dc.html` and `Canvas-print-1uotibj.dc.html` are earlier wireframe
  exports from the same tool (placeholder boxes like "Logo" / "Hero Text").
  They're not part of the live site.

## Running it locally

From the project folder, start any static file server, for example:

```bash
npx http-server -p 8080
```

Then open:

```
http://localhost:8080/Sumac%20&%20Salt.dc.html
```

(The `%20` and `&` are just the URL-encoded file name.)

## Structure

| Path | Purpose |
|---|---|
| `Sumac & Salt.dc.html` | The site |
| `support.js` | dc-runtime that renders the `.dc.html` template |
| `uploads/` | Video/image assets used by the site |
| `screenshots/` | Reference screenshots taken during design |
| `Canvas.dc.html`, `Canvas-print-1uotibj.dc.html` | Early wireframes, not the live site |
