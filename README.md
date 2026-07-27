# Coffee TAB — support links

Single-page static site listing three ways to support Coffee TAB: gift cards,
coffee subscriptions, and donations. No build step, no dependencies.

## Files

| File        | Purpose                                          |
|-------------|--------------------------------------------------|
| `index.html`| The whole site — markup and CSS in one file      |
| `.nojekyll` | Tells GitHub Pages to serve files as-is          |

## Deploy to GitHub Pages

1. Create a repo and commit both files at the root.
2. Repo **Settings → Pages**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Wait ~1 minute. The site appears at `https://<user>.github.io/<repo>/`.

## Custom domain (optional)

Add a `CNAME` file at the repo root containing the hostname only, e.g.:

```
support.coffeetab.org
```

Then add a DNS `CNAME` record for that subdomain pointing at
`<user>.github.io`. Enable **Enforce HTTPS** in Settings → Pages once the
certificate provisions.

## Changing the links

The three URLs are inline in `index.html`, in the `<nav class="rows">` block —
one `<a class="row">` per destination. Edit the `href`, the `.row-label`, and
the `.row-note` caption. Adding a fourth link means copying one `<a>` block.

## Notes

- The logo is currently hotlinked from the Webflow CDN. To make the site fully
  independent, download it to `assets/logo.avif` and swap the `src` (a
  commented-out line in `index.html` shows the replacement).
- Archivo loads from Google Fonts. To self-host, drop the woff2 into `assets/`
  and replace the `<link>` with an `@font-face` rule.
