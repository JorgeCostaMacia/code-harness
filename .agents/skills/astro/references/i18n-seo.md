# Languages and SEO

Search engines read the language links, the sitemap and the metadata of each page. When two of them disagree, the search engine picks one, and the build gives no error.

## One URL per language

- Turn on Astro's i18n routing with every locale prefixed:

  ```js
  i18n: {
    locales: ['en', 'es'],
    defaultLocale: 'en',
    routing: { prefixDefaultLocale: true },
  },
  ```

- Each page has one URL in each language, and the page under a prefix is in that language. Do not publish a copy in one language under the prefix of another language: `hreflang` would call it a translation.
- Write the slug in the language of the page (`/en/about`, `/es/sobre-nosotros`). Pair the files of one page with a translation key in their front matter (`translationKey: about`). From that key, build the page's alternates (locale to URL) and pass them to the layout. `getRelativeLocaleUrl()` only changes the prefix of a path, so it cannot find a translated slug.
- A language switcher links the same page in each language. When the page does not exist in a language, it links that language's home.
- Keep the interface texts (buttons, labels) in one typed dictionary per locale, all under one shared type. A missing text then fails `astro check`.

## `hreflang` and the sitemap agree

- Each page writes `<link rel="alternate" hreflang="…">` for every language it exists in, itself included, and one `x-default`.
- The sitemap carries the same alternates. The `i18n` option of `@astrojs/sitemap` pairs pages by their path without the locale prefix. With translated slugs it pairs the wrong pages, or none. Write the alternates in the `serialize` hook instead, as `links` with `url` and `lang`.
- A test reads the built pages and the built sitemap and checks that their alternates are equal.
- Exclude from the sitemap every page with `noindex`, with the `filter` option.

## 404 pages

- Build one 404 page per locale, in that language. The host must serve it for a missing path under that prefix.
- A 404 page has `noindex` and no canonical link. It answers at any address, so no URL is its own.

## Metadata

- Each page has a unique `<title>` of about 60 characters or fewer, and a meta description of about 160 characters or fewer. Search results cut longer text.
- The canonical URL is absolute, built from `site`. With `build.format: 'file'`, `Astro.url.pathname` ends in `.html` (`/index.html` for the home). Remove `(/index)?\.html` before you build the canonical URL or compare routes.
- Set `<html lang>`, `og:locale` and one `og:locale:alternate` for each translation from one table of locales. Mark a fragment in another language with its own `lang` attribute.
- Give each page an `og:image` generated with `getImage()`, with `og:image:width` and `og:image:height`.

## JSON-LD

- Build the structured data from the content collections. Escape `<` as `\u003c`, so a value that holds `</script>` cannot close the block:

  ```astro
  ---
  const json = JSON.stringify(data).replace(/</g, '\\u003c');
  ---
  <script is:inline type="application/ld+json" set:html={json} />
  ```

- The browser does not run a JSON-LD block, so the CSP needs no hash for it.
- Use the most specific schema.org type that is true for the page.
