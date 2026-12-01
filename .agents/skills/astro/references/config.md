# Configuration

Set the URL shape and the style settings in the first commit. A change later touches every page and every link. On a live site, a change of the URL shape (`site`, `trailingSlash`, `build.format`, a translated path) breaks the links that other sites and search engines hold: stop and ask the person before you make it, and say which URLs change.

## `astro.config`

```js
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://www.example.com',
  trailingSlash: 'never',
  build: { format: 'file', inlineStylesheets: 'never' },
  scopedStyleStrategy: 'where',
  vite: { build: { assetsInlineLimit: 0 } },
});
```

- `trailingSlash` must match what `build.format` writes and what the host serves. With `'never'` and `'file'`, the build writes `about.html` and the page lives at `/about`.
- `scopedStyleStrategy: 'where'` makes a scoped rule add no specificity. A parent can then style a child through the `class` that it passes, and components never win by the order the stylesheets arrive in.
- For `inlineStylesheets` and `assetsInlineLimit`, see [assets.md](assets.md). For `security.csp`, see [security.md](security.md).
- In a static build, `redirects` writes an HTML page with a meta refresh, not a 301. A real redirect belongs to the host. A redirect page is only a fallback behind it.

## Astro 7

- `compressHTML` is `'jsx'` by default. It removes the whitespace between inline elements, so `<span>a</span> <em>b</em>` can render as `ab`. Write `{' '}` where a space must stay.
- The Rust compiler fails on a non-void element without its closing tag. It does not correct invalid nesting (a `<div>` in a `<p>`): the browser does, in its own way.
- `src/fetch.ts` and `src/fetch.js` are reserved for advanced routing. Rename a file with that name, or set `fetchFile` to another path or to `null`.
- Sätteri is the default Markdown processor. `markdown.smartypants` is deprecated: to configure smart punctuation, pass `satteri({ features: { smartPunctuation: … } })` from `@astrojs/markdown-satteri` to `markdown.processor`.
- Remark and rehype plugins need the `unified()` processor from `@astrojs/markdown-remark`, or a port to Sätteri.

## Environment variables

- Declare every variable in `env.schema` with `envField`. Read it from `astro:env/client` or `astro:env/server`, never from `import.meta.env`. The schema validates each value at build time, and a missing value stops the build.
- Do not use the `PUBLIC_` prefix to make a variable public. `context` and `access` in the schema decide who sees it, so the name only says what the value is.

  ```js
  import { defineConfig, envField } from 'astro/config';

  export default defineConfig({
    env: {
      schema: {
        CONTACT_API_URL: envField.string({ context: 'client', access: 'public', optional: true, url: true }),
      },
    },
  });
  ```

- Use `context: 'client'` only for a value that client code reads. A value that only the build writes into the markup is `context: 'server'`, so it never enters a client bundle.
- A static build writes its output once and serves it to everyone. Use a `secret` only for build-time work, such as a fetch to a content API, and never render it into a page.
- A fact that does not change per environment (the address, the phone) is fixed site data in `src/data/`, not a variable.
- `astro.config.mjs` cannot import `astro:env`. Read `process.env` there, or load the `.env` files with Vite's `loadEnv()`.

## Indexing by build mode

Do not add a variable to switch indexing. The build mode decides it.

- `astro build` builds in mode `production`. That build is the only one that search engines may index.
- Any other mode is not indexable, for example `astro build --mode development` for the development environment. The layout then writes `<meta name="robots" content="noindex">` on every page:

  ```astro
  {import.meta.env.MODE !== 'production' && <meta name="robots" content="noindex" />}
  ```

- Each mode loads its own `.env.<mode>` file (`.env.development`, `.env.production`) on top of `.env`, and its values win. Put the values of each environment there.
- `--mode development` on `astro build` still makes an optimized build. Vite keeps `NODE_ENV` at `production` and `import.meta.env.PROD` at `true`: only `MODE` and the `.env` file change. A development-based build is a separate flag, `--devOutput`.
- A test over the production build fails if a page carries `noindex`. The 404 pages are the exception (see [i18n-seo.md](i18n-seo.md)).

## `robots.txt`

Write `robots.txt` as an endpoint, not as a file in `public/`. The endpoint takes the sitemap URL from `site`:

```ts
// src/pages/robots.txt.ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = ({ site }) => {
  const sitemap = new URL('sitemap-index.xml', site).href;
  return new Response(`User-agent: *\nAllow: /\n\nSitemap: ${sitemap}\n`);
};
```

Do not `Disallow` the pages of a build that is not indexable. `Disallow` stops crawling, not indexing: a crawler that cannot read a page never sees its `noindex`, and a search engine can still list the URL from links.
