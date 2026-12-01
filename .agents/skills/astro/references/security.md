# Security

A strict Content Security Policy stops most cross-site scripting. Astro writes it for you, but some Astro features write markup that a strict policy blocks. The browser then drops the style or the script without an error in the build.

## The Content Security Policy

- Turn on `security.csp` in `astro.config`. Astro then adds a `<meta http-equiv="content-security-policy">` to each page, with the hashes of the scripts and styles that it generates.
- Add the other directives in `security.csp.directives`:

  ```js
  security: {
    csp: {
      directives: [
        "default-src 'self'",
        "base-uri 'self'",
        "object-src 'none'",
        "form-action 'self'",
        "upgrade-insecure-requests",
      ],
    },
  },
  ```

- To load a script or a style from another origin, list the origin in `scriptDirective.resources` or `styleDirective.resources`. These lists replace Astro's default sources, so write `'self'` in them too.
- Never add `'unsafe-inline'`. When a directive holds it, Astro stops writing hashes for that directive, and the directive protects nothing.
- A `<meta>` policy cannot carry `frame-ancestors`, `report-uri`, `report-to` or `sandbox`. The browser ignores them there: only the HTTP header from the host can set them (see *Headers from the host*).
- Astro applies no CSP in the dev server. A violation shows only on the built site, so the browser tests run on the preview of the build.

## Headers from the host

A built site sets no HTTP header itself: the host that serves it sets the headers. The host sets these on every response. This skill does not cover the host, so tell the person which headers it needs:

- `frame-ancestors`, through a `Content-Security-Policy` header (`frame-ancestors 'self'` or `'none'`) or `X-Frame-Options` (`SAMEORIGIN` or `DENY`). Then another site cannot show the pages in a frame.
- `X-Content-Type-Options: nosniff`.
- `Referrer-Policy` (`strict-origin-when-cross-origin`, or stricter).
- `Strict-Transport-Security` (HSTS), on a site that is served only over HTTPS.

## No `style` attribute

A strict `style-src` blocks every `style="…"` attribute. The element then renders without that style, and nothing fails.

- Write no `style` attribute in markup. Put a variant in a class or a `data-*` attribute that sets custom properties in the component's CSS.
- Do not use `define:vars` on `<style>`: Astro writes the variables as a `style` attribute.
- Do not use `define:vars` on `<script>`: it makes the script `is:inline`, so Astro does not bundle it.
- Do not use the `layout` prop of `<Image>` or `<Picture>`, or `image.layout` in the config: Astro writes `style="--fit: …; --pos: …"` on the image. Size images with `widths` or `densities` and your own CSS (see [assets.md](assets.md)).
- Do not use Shiki for code blocks: it writes inline styles. If the site shows code, use Prism and its stylesheet.
- Do not open `style-src-attr` to allow these attributes, not even with the `kind: 'attribute'` resources that Astro 7.1 adds (`'unsafe-hashes'`, `'unsafe-inline'`). A strict policy is the reason to have one.

## Scripts

- Write client code in a plain `<script>` in the component. Astro processes it: it bundles it, hashes it and lists the hash in the policy.
- Use `is:inline` only for a JSON-LD block (the browser does not run it) or for an external script whose origin is in `scriptDirective.resources`.

## `set:html` and `innerHTML`

Astro does not escape the value of `set:html`. A value that holds markup from outside opens the page to cross-site scripting.

- Use `set:html` only for HTML that is committed to the repository, or for HTML that went through an allow-list sanitizer. The sanitizer removes scripts, `on*` handlers, `style` attributes, and `javascript:` and `data:` URLs.
- For JSON-LD, escape `<` as `\u003c` before `set:html` (see [i18n-seo.md](i18n-seo.md)).
- In client code, never write variable data with `innerHTML`. Build the nodes and set `textContent`.
