# Images, icons, fonts, video and CSS

Each asset goes through the build. The build then resizes it, converts it and gives it a hashed name that the host can cache for good.

## Images

- Keep every image in `src/assets/` and show it with `<Image>`, `<Picture>` or `getImage()` from `astro:assets`. An image in `public/` is never optimized.
- An image that content only links to (a larger version behind a thumbnail) also goes through the build. Generate it with `getImage()`, cap its width, and write its `src` in the link:

  ```astro
  ---
  import { getImage, Image } from 'astro:assets';
  import plan from '../../assets/images/plan.jpg';

  const large = await getImage({ src: plan, width: 1600 });
  ---
  <a href={large.src}><Image src={plan} alt="Floor plan" width={400} densities={[1, 2]} /></a>
  ```

- When content names an image by a path (in data or in imported HTML), resolve the path through an eager `import.meta.glob` over `src/assets/`. Throw when the path is not in it, so a wrong path fails the build and not the page.
- Generate each image at about twice the largest box that shows it. For a fixed box, set `width` to the box and `densities={[1, 2]}`. For a fluid box, set `widths` up to twice its largest size and a `sizes` that matches the box at each breakpoint. A larger file costs every visitor and looks no sharper.
- Give every image its `width` and `height`, SVG included, and `height: auto` in CSS. The browser then keeps the space and the layout does not move.
- Set `priority` on the image that is the largest in the first screen (the LCP image). Leave the rest lazy, which is the default of `<Image>`.

## Icons

- Keep interface icons as SVG files in `src/assets/icons/`. Draw them with CSS `mask-image` and `background-color: currentColor`:

  ```css
  .icon {
    display: inline-block;
    inline-size: 1em;
    block-size: 1em;
    background-color: currentColor;
    mask-position: center;
    mask-repeat: no-repeat;
    mask-size: contain;
  }

  .icon-search {
    mask-image: url('../../assets/icons/search.svg');
  }
  ```

- The icon then takes the colour of the text, and the browser caches the file across pages. An inline `<svg>` downloads again with every page. An `<img>` cannot take the text colour.
- An icon is decoration: give it `aria-hidden="true"`. A control that shows only an icon gets an accessible name (`aria-label` or visually hidden text).
- A logo or an illustration with its own colours is an image, not an icon.

## Fonts

- Self-host every font with Astro's Fonts API (the top-level `fonts` config). Never link a font CDN: it adds a third party, its origins in the CSP, and a request to another host before text shows.
- The API downloads the files of a remote provider at build time and serves them from the site. For files in the repository, use `fontProviders.local()`:

  ```js
  import { defineConfig, fontProviders } from 'astro/config';

  export default defineConfig({
    fonts: [
      {
        provider: fontProviders.local(),
        name: 'Body',
        cssVariable: '--font-body',
        fallbacks: ['sans-serif'],
        options: {
          variants: [{ src: ['./src/assets/fonts/body-regular.woff2'], weight: 400, style: 'normal' }],
        },
      },
    ],
  });
  ```

- End `fallbacks` with a generic family (`sans-serif`, `serif`, `monospace`). Astro builds the metric-matched fallback from the last generic family, so the text does not jump when the font loads.
- Put `<Font cssVariable="--font-body" />` from `astro:assets` in the head. Add `preload` only for the fonts that the first screen uses.

## Video and animation

- Show an animation as a muted looping video, not as an animated GIF or WebP. A video is many times smaller.
- `astro:assets` does not process video. Encode the file before you commit it: WebM and MP4, no audio track, the MP4 with `+faststart`. Import it from `src/assets/` to get a hashed URL.
- Write `<video autoplay muted loop playsinline poster="…">` with a `<source>` for each format. Generate the poster with `getImage()`.
- Under `prefers-reduced-motion: reduce`, do not play it. When it plays for more than five seconds, give the visitor a control to pause it (WCAG 2.2.2).

## CSS

- Keep CSS in files. Set `build.inlineStylesheets: 'never'`. The host caches the files across pages, and a person can debug them. A report may call the CSS render-blocking: measure before you change this.
- Set `vite.build.assetsInlineLimit: 0`. Small icons and images then stay files instead of `data:` URIs, so the CSP needs no `data:` source.
- Global CSS lives in its files in `src/styles/` (tokens, reset, base), and every global file wraps its rules in a cascade layer. Declare the order of the layers once, at the top of the first global file that the layout imports: `@layer reset, base;`.
- Component styles stay in the component's `<style>`, out of any layer. An unlayered rule wins over every layered rule, so a component always wins over the global CSS, whatever the specificity.
- Keep global values as custom properties in one tokens file in `src/styles/`.
