# Testing an Astro site

This file adds the Astro parts to the `testing-node` skill: how Vitest gets Astro's config, how a component renders in a test, and what the browser tests check on the built site.

## Vitest with Astro's config

`vitest.config.ts` takes its config from `getViteConfig()`. The tests then resolve the path aliases and the `astro:*` modules as the site does:

```ts
/// <reference types="vitest/config" />
import { getViteConfig } from 'astro/config';

export default getViteConfig({
  test: {
    include: ['src/**/*.test.ts'],
  },
});
```

`getViteConfig()` takes a second argument with Astro settings for the tests only, such as `site`.

## Components with the Container API

Render an `.astro` component with the Container API, and assert on the HTML. Put the test next to the component: `Card.test.ts` beside `Card.astro`.

```ts
import { experimental_AstroContainer as AstroContainer } from 'astro/container';
import { describe, expect, test } from 'vitest';
import Card from './Card.astro';

describe('Card', () => {
  test('shows the title as a heading', async () => {
    const container = await AstroContainer.create();

    const html = await container.renderToString(Card, { props: { title: 'Plans' }, slots: { default: 'Text' } });

    expect(html).toMatch(/<h2[^>]*>Plans<\/h2>/);
  });
});
```

The Container API is experimental and can change in a minor or patch release. Assert what a page depends on (text, roles, attributes, links), not the whole markup, so a change of the API touches few tests.

## Browser tests on the preview

- Run Playwright against `astro preview` of the build, never against `astro dev`. The dev server applies no Content Security Policy, so a CSP violation shows only on the built site.
- In the Playwright config, `webServer` runs the project's preview script on Astro's port (`4321` by default).
- Build before the browser tests. Do not rebuild `dist/` while they run: the preview serves the files as they change.

## The smoke test

One test per page in `dist/`. It fails on a CSP violation, a console error, an uncaught error, a status other than 200, or a page without exactly one `h1`:

```ts
import { readdirSync } from 'node:fs';
import { expect, test } from '@playwright/test';

// Map each built file to its URL. Adjust to the site's build.format and trailingSlash.
const urls = readdirSync('dist', { recursive: true, encoding: 'utf8' })
  .filter((file) => file.endsWith('.html') && !file.endsWith('404.html'))
  .map((file) => '/' + file.replaceAll('\\', '/').replace(/\.html$/, '').replace(/(^|\/)index$/, ''));

for (const url of urls) {
  test(`smoke ${url}`, async ({ page }) => {
    const errors: string[] = [];
    await page.addInitScript(() => {
      document.addEventListener('securitypolicyviolation', (event) => {
        console.error(`CSP violation: ${event.violatedDirective} ${event.blockedURI}`);
      });
    });
    page.on('console', (message) => {
      if (message.type() === 'error') errors.push(message.text());
    });
    page.on('pageerror', (error) => errors.push(error.message));

    const response = await page.goto(url);

    expect(response?.status()).toBe(200);
    await expect(page.locator('h1')).toHaveCount(1);
    expect(errors).toEqual([]);
  });
}
```

- The init script listens before any script of the page runs, so it catches a violation during the load.
- Check each 404 page apart: it has `noindex` and no canonical link.

## Checks over the build

A rule that holds for every page is one test over `dist/`, not a test per page:

- Every internal link points to a page that exists.
- The `hreflang` links of each page equal its alternates in the sitemap (see [i18n-seo.md](i18n-seo.md)).
- In the production build, no page but a 404 page carries `noindex` (see [config.md](config.md)).

## `astro check`

`astro check` is the framework's own type check that `code-style-node` asks for: `tsc` does not read `.astro` files. It checks `.astro` and `.ts` files and exits with code 1 on an error. `tsconfig.json` extends `astro/tsconfigs/strictest`, which already sets every flag that `code-style-node` asks for. The formatting and linting of `.astro` files (`prettier-plugin-astro`, `eslint-plugin-astro`) are in the skill's *Format, lint and types* section.
