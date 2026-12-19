# Migration plan: miquelvila.cc to Astro on Cloudflare Workers

- **Date:** 2026-12-19
- **Author:** Claude, for Albert
- **Status:** Plan only. Nothing has been implemented yet.

## 1. Summary

miquelvila.cc moves from Readymag to a static Astro site, hosted on Cloudflare Workers with static assets. It deploys automatically on every push to `main` through Cloudflare Workers Builds.

The first release is a faithful clone of today's two pages, home and About, with a layout that works on phones and tablets (the current Readymag mobile layout is broken). Improvements, project pages and a contact form come after launch.

### Stack

| Layer             | Choice                                                          | Why                                                                                    |
| ----------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Framework         | Astro 7 (latest 7.5.x), static output                           | Shared layouts, responsive images, Fonts API, content collections for future projects  |
| Client JavaScript | None                                                            | Best possible Total Blocking Time and Lighthouse score                                 |
| Styling           | Plain CSS with custom properties, scoped in `.astro` components | Bespoke design, little CSS, no build dependency                                        |
| Images            | Astro `Picture` component, AVIF and WebP, responsive `srcset`   | Automatic sizes, width and height, lazy loading                                        |
| Animations        | Looping muted `<video>` (MP4 and WebM) instead of GIF           | Several times smaller; recommended by Lighthouse                                       |
| Font              | Astro Fonts API, local provider, WOFF2                          | Self-hosted, preloaded, fallback metrics to avoid layout shift                         |
| Runtime           | Node 24 LTS (Astro needs Node 22 or later)                      | Same version locally and on Cloudflare                                                 |
| Repository        | GitHub, `main` is production                                    | Already in place                                                                       |
| Hosting           | Cloudflare Workers with static assets                           | Cloudflare's recommended product for new static sites; free, unlimited static requests |
| CI/CD             | Cloudflare Workers Builds (Git integration)                     | Build and deploy on push, preview URLs for branches, no tokens in GitHub               |
| CLI               | `cf` (Cloudflare's CLI, used by Astro's Cloudflare guide)       | Local preview and deploy                                                               |
| DNS               | Cloudflare nameservers for miquelvila.cc                        | Required for Workers custom domains                                                    |

### Phases

1. Collect the inputs (original images, font, accounts, domain access).
2. Set up the development environment and an empty Astro project.
3. Build the clone: layout, home grid, About page, images, animations, font.
4. Check performance and Lighthouse scores locally.
5. Connect the repository to Cloudflare and deploy to a `workers.dev` address.
6. Move the DNS to Cloudflare and switch www.miquelvila.cc to the new site.

## 2. What the current site contains

Observed on 2026-12-19 at 1024px and 390px wide.

- **Builder:** Readymag (`meta generator`), images served from `rmcdn.net`.
- **Header:** "Miquel Vila" on the left (links home), "About" on the right. Same on both pages.
- **Home page:** a grid of 48 tiles in 12 rows of 4. Tiles are about 275px wide with roughly 10px gaps and a 15px page margin. Each row is top-aligned and tiles have varying heights, so rows are as tall as their tallest tile. It is not a masonry layout.
- **Tiles:** 42 still images and 6 animated GIFs. Readymag serves the stills at about 500px wide (soft on retina screens). The GIFs are very large (up to 1684×2382px). Tiles have small rounded corners. They don't link anywhere.
- **About page:** a bio paragraph, links to Instagram (`instagram.com/miquelvila_`) and an email address, a small portrait, and four lists in four columns: Exhibitions, Book featurings, Workshops, Worked for.
- **Font:** one custom font, loaded by Readymag as `custom_193040`, weight 400.
- **Old URLs:** `/1/` (home) and `/p31102495/` (About) also exist, so they need redirects.
- **Mobile (390px):** the grid breaks, leaving large empty areas and scattered images.

## 3. Phase 0: Inputs to collect

Most of these come from Miquel. The images matter most.

- [ ] Original files for all 48 home tiles, at least 1200px on the long side, numbered in grid order (left to right, top to bottom).
- [ ] Originals for the 6 animated tiles. Video exports (MP4 or MOV) are better than GIFs, if he has them.
- [ ] The About page portrait, original size.
- [ ] Font files (WOFF2 if possible, otherwise OTF or TTF to convert) and confirmation that the license allows self-hosting on the web.
- [ ] The About page text and the four lists, as plain text.
- [ ] Alt text for each tile: at least the project name (for example "Poster for La Força del Liceu").
- [ ] Where miquelvila.cc is registered, and a login for that registrar.
- [ ] A Cloudflare account (free plan).
- [ ] When the Readymag subscription renews. That sets the deadline for Phase 5.
- [ ] Full-page reference screenshots of the current site at 1280px, kept outside the repository or in `docs/reference/`.

## 4. Phase 1: Development environment

**Result:** an empty Astro project in `~/Webs/miquelvila/miquelvila` that builds, is formatted and type-checks, committed to `main`.

1. **Node.** Install Node 24 LTS (for example with `nvm install 24`). Add `.nvmrc` with `24`. Cloudflare's build image reads it, so local and CI builds match.
2. **Create the project** in the existing repository:

   ```sh
   cd ~/Webs/miquelvila/miquelvila
   npm create astro@latest . -- --template minimal --typescript strict --no-git --install
   ```

   If the CLI refuses the folder because it is not empty, create it in a temporary folder and move everything except `.git` into the repository. Keep the existing `README.md` and update it.

3. **Tooling:**

   ```sh
   npm install --save-dev prettier prettier-plugin-astro @astrojs/check typescript cf
   npx astro add sitemap
   ```

   - `.prettierrc`: `{ "plugins": ["prettier-plugin-astro"] }`
   - `package.json` scripts: add `"check": "astro check"` and `"format": "prettier --write ."`

4. **Site URL.** In `astro.config.mjs`, set `site: "https://www.miquelvila.cc"` (needed for the sitemap and canonical URLs).
5. **Editor.** Install the Astro extension for VS Code.
6. **`.gitignore`.** Make sure it includes `dist/`, `node_modules/`, `.astro/` and `.env`.
7. **Commit and push** to `main`.

Daily commands: `npm run dev`, `npm run build`, `npm run preview`, `npm run check`, `npm run format`.

## 5. Phase 2: Build the clone

**Result:** both pages rebuilt in Astro, matching the current desktop design, with proper phone and tablet layouts.

### Project structure

```
.
├── astro.config.mjs
├── cloudflare.config.ts        (Phase 4)
├── .nvmrc
├── public/
│   ├── _headers
│   ├── _redirects
│   ├── favicon.svg
│   └── videos/                 converted animations (.mp4, .webm)
└── src/
    ├── assets/
    │   ├── home/               01.jpg … 48.jpg, posters for the videos
    │   ├── about/portrait.jpg
    │   └── fonts/              .woff2 files
    ├── components/
    │   ├── Header.astro
    │   ├── Grid.astro
    │   ├── ImageTile.astro
    │   └── VideoTile.astro
    ├── data/home-grid.ts       tile order, alt text, image or video
    ├── layouts/Base.astro
    ├── pages/
    │   ├── index.astro
    │   ├── about.astro
    │   └── 404.astro
    └── styles/global.css
```

### Steps

1. **Global CSS.** A small reset, custom properties for colours, spacing (page margin 15px, gap 10px), border radius and the type scale. Use `clamp()` for the header size so it scales between phone and desktop.
2. **Font.** Register the font with the Fonts API in `astro.config.mjs` using the local provider, pointing at the WOFF2 files, with a CSS variable such as `--font-main`. Add the `Font` component in `Base.astro` with preload on. Check the exact config shape in the Astro Fonts docs for the installed version.
3. **Base layout.** `Base.astro` takes `title` and `description` props and renders `<html lang="en">`, meta tags, canonical URL, Open Graph and Twitter tags, the font and `Header.astro`.
4. **Home grid data.** `src/data/home-grid.ts` exports an ordered array. Each entry has `kind: "image" | "video"`, the imported image (or poster), the video file names for videos, and `alt`. Reordering the grid means editing this file only.
5. **Grid layout.** `Grid.astro` uses CSS Grid:
   - `grid-template-columns: repeat(var(--cols), 1fr)`, `align-items: start`, `gap: var(--gap)`
   - `--cols: 2` by default, `3` from about 640px, `4` from about 1024px
   - optional max width (about 1160px) to match the current desktop proportions
6. **Still tiles.** `ImageTile.astro` renders Astro's `Picture`:
   - `formats={["avif", "webp"]}`, `layout="constrained"`
   - `widths` around `[320, 480, 640, 960]`
   - `sizes="(min-width: 1024px) 25vw, (min-width: 640px) 33vw, 50vw"` (adjust if a max width is set)
   - `priority` for the first 4 tiles only; all others lazy-load
   - rounded corners in CSS
7. **Animated tiles.** Convert each animation once with ffmpeg, keep the sources out of the repository, and commit only the outputs:

   ```sh
   # MP4 (H.264), ~800px wide, even dimensions, fast start
   ffmpeg -i in.gif -vf "scale=800:-2:flags=lanczos" -c:v libx264 -pix_fmt yuv420p \
     -crf 23 -preset slow -movflags +faststart -an out.mp4
   # WebM (VP9)
   ffmpeg -i in.gif -vf "scale=800:-2:flags=lanczos" -c:v libvpx-vp9 -crf 38 -b:v 0 -an out.webm
   # Poster frame
   ffmpeg -i in.gif -vframes 1 poster.png
   ```

   `VideoTile.astro` renders `<video autoplay muted loop playsinline preload="metadata">` with the WebM and MP4 sources, explicit `width` and `height`, and a poster run through `getImage()` (WebP). The third tile in the first row is animated: give its poster `priority` treatment (eager, high fetch priority) and check that LCP stays under target.

8. **About page.** Bio paragraph, Instagram and email links, the portrait (`Picture`, small, lazy), and the four lists as `<section>`s with `<h2>` headings in a grid: 4 columns on desktop, 2 on tablets, 1 on phones. Keep the italic sub-headings and plain entries as they are now.
9. **404 page.** Same layout, a short message and a link home.
10. **Redirects.** `public/_redirects`:

    ```
    /1/          /        301
    /p31102495/  /about/  301
    ```

11. **Metadata.** Favicon, Open Graph image (1200×630, made from a few tiles), meta description from the current site.
12. **Compare.** Check both pages against the reference screenshots at 1280px, then at 390px and 768px.

## 6. Phase 3: Performance and Lighthouse

**Target:** 100 in all four Lighthouse categories on mobile, for both pages. Test the production build (`npm run build` and `npm run preview`) in a private Chrome window, never the dev server.

| Check                             | Target       | How the stack meets it                                           |
| --------------------------------- | ------------ | ---------------------------------------------------------------- |
| Largest Contentful Paint (mobile) | under 2.0 s  | First row `priority`, AVIF, small `srcset` candidates            |
| Cumulative Layout Shift           | 0            | Width and height on every image and video; font fallback metrics |
| Total Blocking Time               | 0 ms         | No client JavaScript                                             |
| Home page weight on first load    | under 1.5 MB | Lazy loading below the fold; GIFs replaced by video              |
| Accessibility                     | 100          | Alt text, `lang`, contrast, visible focus styles                 |
| Best Practices                    | 100          | HTTPS, no console errors, correct image aspect ratios            |
| SEO                               | 100          | Title, description, canonical URL, sitemap, `robots.txt`         |

Also check:

- [ ] The network panel shows only the first row's images loading before scroll.
- [ ] Astro inlines the small CSS (no render-blocking stylesheet request).
- [ ] The font is preloaded and appears once.
- [ ] No image is served larger than about twice its displayed width.

After Phase 4, run [PageSpeed Insights](https://pagespeed.web.dev/) against the preview URL, since it measures real Cloudflare delivery. Optional later: Lighthouse CI as a GitHub Action with score budgets.

## 7. Phase 4: Deployment with Cloudflare Workers Builds

**Result:** every push to `main` builds and publishes the site; every other branch gets a preview URL. No GitHub Actions or API tokens are needed. A fully static site does not need the `@astrojs/cloudflare` adapter.

1. **Config.** Add `cloudflare.config.ts` at the root, following [Astro's Cloudflare guide](https://docs.astro.build/en/guides/deploy/cloudflare/). Sketch (check against the guide for the installed `cf` version):

   ```ts
   import { defineConfig } from "cf/config";

   export default defineConfig({
     worker: {
       name: "miquelvila",
       compatibilityDate: "YYYY-MM-DD", // the day of the first deploy
       assets: { notFoundHandling: "404-page" },
     },
   });
   ```

2. **Local check.** `npm run build`, then `npx cf dev` to serve it the way Cloudflare will. Optionally run `npx cf deploy` once by hand to see the first deploy succeed.
3. **Connect GitHub.** Cloudflare dashboard: Compute, Workers & Pages, Create application, Import a repository. Install the Cloudflare GitHub app for this repository only, and select it.
4. **Build settings.**
   - Build command: `npx cf build`
   - Deploy command: `npx cf deploy --prebuilt`
   - Production branch: `main`
   - Root directory: `/`
5. **Previews.** Enable builds for non-production branches and `workers.dev` preview URLs. Use them to review changes, and to send Miquel links before merging.
6. **Cache headers.** `public/_headers`:

   ```
   /_astro/*
     Cache-Control: public, max-age=31536000, immutable
   /videos/*
     Cache-Control: public, max-age=31536000, immutable
   ```

   Video files aren't fingerprinted, so give a changed video a new file name.

7. **Verify.** Push a small change to a branch, check its preview URL, merge to `main`, and confirm production updates within a few minutes.

## 8. Phase 5: Domain and DNS cutover

**Result:** www.miquelvila.cc served by the new site, with no downtime.

1. **Add miquelvila.cc to Cloudflare** (free plan). Cloudflare imports the existing DNS records. Check every record, especially MX and TXT records used for email or site verification.
2. **Change nameservers** at the registrar to the two Cloudflare provides. The site keeps running on Readymag meanwhile, because the imported records still point there. Wait until Cloudflare marks the zone as active (usually hours, up to 24).
3. **Attach custom domains.** In the Worker's settings, under Domains & Routes, add `www.miquelvila.cc` and `miquelvila.cc`. Cloudflare replaces the Readymag records for those names. This is the actual switch.
4. **Canonical address.** Keep `www` as today. Add a Redirect Rule: `miquelvila.cc/*` to `https://www.miquelvila.cc/$1`, 301, keeping the query string.
5. **Test:** both hostnames, HTTPS, the old URLs in `_redirects`, and a Lighthouse run on the live domain.
6. **Wrap up:** disconnect the domain in Readymag and cancel the subscription only after a few days without problems. Optionally, submit `sitemap-index.xml` in Google Search Console.

### Rollback

Until step 6, rolling back means removing the custom domains from the Worker and restoring the old DNS records that pointed to Readymag. Keep a copy of those records before step 3.

## 9. After launch

- **Project pages (7 or 8).** A `projects` content collection: one Markdown file per project in `src/content/projects/`, frontmatter validated by a schema (title, year, client, cover, gallery, description). One template, `src/pages/projects/[slug].astro`, renders them. Home tiles that belong to a project link to it.
- **Contact form.** Keep pages static and add one on-demand route: install `@astrojs/cloudflare`, handle the form with an Astro Action, protect it with Cloudflare Turnstile, and send mail through an email API such as Resend (API key as a Worker secret). A hosted service such as Formspree is the no-server alternative.
- **Analytics (optional).** Cloudflare Web Analytics: free, cookieless, no consent banner needed.
- **Design improvements.** Once the clone is live, iterate on branches with preview URLs.

## 10. Open questions

- Keep `www.miquelvila.cc` as the main address? This plan assumes yes.
- English only, or Catalan or Spanish versions later? Planning for i18n now is cheaper than adding it later.
- Is the font Miquel's own typeface, and does its license allow self-hosting?
- Should tiles link anywhere before project pages exist? Today they don't.
- The third tile in the first row (La Força del Liceu) is animated, so its poster image can decide LCP. Should it stay animated, or start as a still and animate on hover?

## 11. Sources

- [Astro: Deploy to Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/)
- [Astro: Image and Assets API](https://docs.astro.build/en/reference/modules/astro-assets)
- [Astro 6 release notes](https://astro.build/blog/astro-6) (Fonts API, Node 22 requirement)
- [Cloudflare Pages docs](https://developers.cloudflare.com/pages/) ("For new static sites and full-stack applications, start with Cloudflare Workers.")
- [Cloudflare: Workers vs Pages compatibility matrix](https://developers.cloudflare.com/workers/static-assets/compatibility-matrix) (custom domains need Cloudflare DNS; `_headers` and `_redirects` supported)
- [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)
- [Cloudflare acquires Astro](https://blog.cloudflare.com/astro-joins-cloudflare/) (January 2026)
