# Migration plan: miquelvila.cc to Astro on Cloudflare Workers

- **Date:** 2026-12-19
- **Status:** Final plan, combining Claude's and GPT's plans. Nothing has been implemented yet.
- **Current site:** https://www.miquelvila.cc/ (Readymag)
- **Repository:** `~/Webs/miquelvila/miquelvila` (GitHub)

## 1. Summary

miquelvila.cc moves from Readymag to a static Astro site, hosted on Cloudflare Workers with static assets. It deploys automatically on every push to `main` through Cloudflare Workers Builds, and every other branch gets a preview URL.

The first release recreates today's home and About pages with a layout that works on phones and tablets (the current Readymag mobile layout is broken). The approved launch gallery has 44 tiles (40 still images and four animations). Four original tiles are deferred, and the nine-panel Peace tile is replaced with the supplied four-panel artwork. Preserve the relative order of the selected tiles, show complete uncropped artwork and autoplay animations as they enter the viewport. The first release is English-only. Project pages, a contact form and design improvements come after launch.

### Stack

| Layer             | Choice                                                                                                        | Why                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Framework         | Astro 7.5.2 (`^7.5.2`, as in the `npm create astro` starters), static output                                  | Shared layouts, responsive images, Fonts API, content collections for future projects                   |
| Client JavaScript | None, except one small script for animation playback (lazy start, reduced motion, pause)                      | Near-zero Total Blocking Time                                                                           |
| Styling           | Plain CSS with custom properties, scoped in `.astro` components                                               | Bespoke design, little CSS, no extra dependency                                                         |
| Images            | Astro `Picture` with AVIF and WebP, formats confirmed by visual comparison                                    | Automatic `srcset`, sizes, width and height                                                             |
| Animations        | Muted, looping `<video>` (MP4 and WebM) instead of GIF                                                        | Several times smaller; recommended by Lighthouse                                                        |
| Font              | Scenery trial via locally installed fonts for development, licensed WOFF2 via Astro Fonts API for publication | Match the intended typography locally while awaiting the web license                                    |
| Runtime           | Node 26 LTS (`26.15.1`), npm (`11.21.3`), both pinned                                                         | Identical local and CI builds                                                                           |
| Repository        | Public GitHub repository, `main` is production, work on branches                                              | Keep the current visibility and source-control workflow                                                 |
| Hosting           | Cloudflare Workers with static assets, Free plan                                                              | Cloudflare's recommended product for new static sites; static requests are free and unlimited           |
| CI/CD             | Cloudflare Workers Builds (Git integration)                                                                   | Build and deploy on push, previews for branches, no tokens in GitHub                                    |
| CLI and config    | `cf` 1.x with `cloudflare.config.ts`                                                                          | Cloudflare's recommended default CLI since `cf` 1.0 (8 December 2026); used by Astro's Cloudflare guide |
| DNS               | Cloudflare nameservers for miquelvila.cc                                                                      | Required for Workers custom domains                                                                     |

### Phases

| Phase                      | What it delivers                                                              |
| -------------------------- | ----------------------------------------------------------------------------- |
| 0. Discovery and inputs    | Assets from Miquel, reference screenshots, Lighthouse baseline, DNS inventory |
| 1. Development environment | Empty Astro project on a branch that builds, formats and type-checks          |
| 2. Build the clone         | Both pages in Astro, matching the desktop design, responsive                  |
| 3. Performance and testing | Lighthouse and browser checks passing locally                                 |
| 4. Deployment              | Push-to-deploy and branch previews on a `workers.dev` address                 |
| 5. Domain cutover          | www.miquelvila.cc served by the new site, with a rollback path                |
| 6. Documentation           | README with the day-to-day workflow for Albert and Miquel                     |

Rough effort: 15 to 25 hours of hands-on work, plus waiting time for Miquel's assets and reviews and for DNS propagation.

## 2. What the current site contains

Observed on 2026-12-19 at 1024px and 390px wide, after scrolling so that every lazy-loaded tile appeared. GPT's plan independently confirmed the counts.

- **Builder:** Readymag, images served from `rmcdn.net`.
- **Header:** "Miquel Vila" on the left (links home), "About" on the right. Same on both pages.
- **Home page:** a grid of **48 tiles in 12 rows of 4**. Tiles are about 275px wide, with roughly 10px gaps and a 15px page margin. Each row is top-aligned, and tiles have varying heights, so rows are as tall as their tallest tile. It is not a masonry layout.
- **Tiles:** 42 still images and **6 animated GIFs**. One GIF is the third tile of the first row (La Força del Liceu). Readymag serves the stills only about 500px wide, which looks soft on retina screens. The GIFs are very large (up to 1684×2382px). Tiles have small rounded corners and don't link anywhere.
- **About page:** a bio paragraph, links to Instagram (`instagram.com/miquelvila_`) and an email address, a small portrait **with a photography credit**, and four lists in four columns: Exhibitions, Book featurings, Workshops, Worked for.
- **Font:** one custom font, weight 400.
- **Old URLs:** `/1/` (home) and `/p31102495/` (About) exist and need redirects.
- **Mobile (390px):** the grid breaks, leaving large empty areas and scattered images.

## 3. Phase 0: Discovery and inputs

Do this while the Readymag site is still live. Discovery findings and the updated input checklist are recorded in [the independent Phase 0 report](docs/phase-0/GPT-discovery.md), alongside [the gallery inventory](docs/phase-0/GPT-gallery-inventory.csv).

### Assets already received

Miquel's assets are available at `/Users/albert/Webs/miquelvila/assets` (`../assets` relative to the Git repository root). This is the source archive, outside the repository. An inventory on 19 December 2026 found:

| Folder        | Contents                                                                                                                                                                                                                   |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Images/`     | 58 media files, including the original 56 and the two supplied Ver Aguas sources: `miquelvila-packaging-veraguas.png` and `miquelvila-packaging-veraguas2.jpg`. The duplicate `MaterialAlta/` folder is no longer present. |
| `Portrait/`   | `miquelvila-portrait-niadelfau.jpg` (2259 × 3012 px).                                                                                                                                                                      |
| `Tipografia/` | `for-sceneryunlicensedtrial-regular.otf` and `for-sceneryunlicensedtrial-italic.otf`. Both filenames identify trial fonts. A licensed webfont or an approved alternative is required before launch.                        |
| `SVG/`        | `Shuffle.ai` (Adobe Illustrator source). Inspect its purpose and obtain or export the corresponding SVG if that artwork is needed on the website.                                                                          |

Use `Images/` as the working source for all 44 gallery assets. The original 56 files had been verified as byte-identical in the former duplicate `MaterialAlta/` folder. Use the `source_folder` in the gallery inventory to select each file. Keep the existing source archive available for future changes. The implementation and Cloudflare builds must use the prepared artwork committed to the repository, without absolute paths, symlinks to `../assets` or access to the archive on either collaborator's computer. Commercial font files are supplied separately through the approved private build workflow described below.

### Asset verification and remaining inputs

- [x] Asset archive received, including still images, motion files, portrait and font sources.
- [x] Match the original 48 live gallery tiles to the approved launch selection. Miquel supplied the Ver Aguas sources for tiles 4 and 22, and Albert confirmed substituting the four-panel Peace artwork for the original nine-panel tile 13. Defer tiles 24, 45, 46 and 47. Use `miquelvila-lettering-poster-taller57-sentir.jpg` for tile 11, and retain the inventoried likely Burriac source (`miquelvila-lettering-burriac2.jpg`) for tile 17, subject to normal visual review. The [updated inventory](docs/phase-0/GPT-gallery-inventory.csv) assigns 44 contiguous launch positions, preserves the original identifiers for comparison, and records each source file. The other 14 archive media files remain outside this release.
- [x] Inventory image dimensions and colour profiles for the selected files. Some still images in the archive have a long side below 1200 px. Use the selected smaller files at their native resolution initially, with Astro image candidate widths capped by their intrinsic dimensions. No larger exports are needed at this stage. Request a higher-resolution source only if a real high-density display test reveals insufficient quality.
- [ ] During Phase 2, prepare large still images for Git with a maximum long side of approximately 2400 px and around 90% JPEG quality for suitable opaque artwork. Some originals reach 5574 × 7884 px. Retain lossless or alpha-capable formats where transparency, type or fine linework requires them. Use the smallest source that meets the agreed visual quality and avoid upscaling smaller images. Aim for roughly 30–40 MB of prepared, versioned media rather than copying the 155.7 MiB source archive; measure the actual result and adjust the target if the artwork requires higher fidelity.
- [x] Resolve the animation selection. Miquel requested the omission of tiles 24 and 46, and autoplay of the four remaining animated tiles as they enter the viewport. Use the supplied Lavs Festival MP4 as the source for tile 21, following the performance-based choice. At an 800 px width, test encodes from the MP4 source yielded 89.7 KiB H.264 and 73.8 KiB VP9, compared with 121.1 KiB H.264 and 63.3 KiB VP9 from the GIF source. The MP4 source has the smaller combined output size and H.264 variant. Confirm visual quality and playback after final encoding. The two Boboli videos and other unused media remain in the archive for future consideration.
- [x] About portrait file received.
- [x] Capture the current portrait, collaboration and photography credits. Preserve their original wording and review their placement during the visual review with Miquel.
- [x] Inspect the live site's CSS, font requests and font metadata. Both published WOFFs identify themselves as Scenery Unlicensed Trial Regular and Italic, matching the family and styles supplied in the archive. Confirm with Miquel whether he holds a separate paid web license.
- [x] **Development font decision.** Albert and Miquel will keep the GitHub repository public. Miquel intends to purchase the Scenery web license soon. In the meantime, install the supplied trial OTFs locally for design evaluation and use CSS `local()` references in Astro's development mode, with a system-font fallback. The trial binaries remain in `../assets/Tipografia/` and local font libraries. Cloudflare previews and all published builds use the fallback until authorized webfonts are available.
- [ ] **Font licensing is a launch requirement.** Obtain the foundry-supplied licensed Scenery Regular and Italic WOFF2 or WOFF files. Confirm self-hosting and private CI asset delivery permissions with Formagari, whose [license terms](https://formagari.com/eula) restrict conversion and public storage of font files. Configure an approved authenticated private build asset delivery workflow that supplies these fonts to Cloudflare Builds without committing them to public Git history. If the license is delayed past launch, use an alternative with appropriate web usage rights and Miquel's approval.
- [x] Capture the complete current About page text and lists, including supplementary text. Preserve English copy and turn the displayed email address into a `mailto:` link.
- [x] Draft descriptive alternative text for each selected tile in the gallery inventory. Miquel asked us to use these visual descriptions initially and will refine them later. Avoid inventing client names or project details.
- [ ] Keep source/master files in the external archive and commit only web-ready image sources, encoded videos and posters needed for reproducible builds. Obtain the commercially licensed fonts separately through the approved private build workflow.

### Reference and baseline

- [x] Capture visual references of both pages at 390, 768, 1280 and 1920px. Eight tall-viewport captures and four standard-height Lighthouse screenshots are saved in `../phase-0-reference-gpt/screenshots/`. The tall viewport is necessary because the original site uses an internal scroll container. Its limitations are documented in the Phase 0 report.
- [ ] A short screen recording of the home page for additional interaction reference is being prepared separately by Claude. The six exact public GIFs are already preserved in `../phase-0-reference-gpt/motion-reference/` for individual motion and loop reference.
- [x] **Lighthouse baseline of the Readymag site:** home and About, mobile and desktop, three runs each completed. Medians and LCP observations are documented in the Phase 0 report. The 12 original reports are saved in `../phase-0-reference-gpt/lighthouse/`.

### Accounts and domain

- [x] Cloudflare account ownership agreed. Miquel will own the Free plan account, with Albert granted collaborator access in Phase 4.
- [x] GitHub repository access and `main` verified. Keep the repository public.
- [x] Registrar and current nameservers verified. Miquel and Albert will coordinate the Namecheap nameserver change at the agreed cutover.
- [ ] Before the DNS move, obtain the full Namecheap DNS record export and verify the imported records. Miquel confirmed he uses no `@miquelvila.cc` address, so the existing unused Namecheap email-forwarding MX and associated SPF records need not be carried over once this is reconfirmed at cutover.
- [x] **DNSSEC status checked:** the domain is currently unsigned (no DS record returned). Recheck at cutover.
- [x] Readymag cancellation decision agreed. Its renewal date does not determine the migration schedule. Cancel only after the new site is live, stable and approved.

**Exit criteria:** assets received or listed as outstanding, reference and baseline saved, DNS documented.

## 4. Phase 1: Development environment

**Result:** an Astro project on a branch that builds, is formatted and type-checks.

1. **Branch.** `git switch -c astro-migration`. Keep `main` deployable; merge when the scaffold works.
2. **Node and npm, pinned.** Use Node 26 LTS. Pin `26.15.1` in `.nvmrc` and set `"packageManager": "npm@11.21.3"` in `package.json` to match the verified local installation. Albert uses `fnm` (`fnm install` and `fnm use` from the repository root), and Miquel uses Homebrew. Both should check their installed versions with `node --version` and `npm --version`. Keep the starters' `"engines": { "node": ">=22.23.4" }`, which is Astro 7's minimum. Commit `package-lock.json`. Cloudflare's build image reads `.nvmrc` and `packageManager`, so local and CI builds match.
3. **Install Astro manually** in the existing folder, mirroring the two `npm create astro@latest` starters Albert generated on 2026-12-19 (`~/Desktop/astro-basic`, the minimal template, and `~/Desktop/astro-blog`, the blog template, both on Astro 7.5.2). Installing by hand keeps the README and Git history and avoids the CLI's non-empty-folder check. Use the starters' versions:

   ```sh
   cd ~/Webs/miquelvila/miquelvila
   npm init -y
   npm pkg set type=module
   npm install astro@7.5.2 @astrojs/sitemap@3.7.8 sharp@0.35.6
   npm install --save-dev @astrojs/check@0.9.12 typescript@6.0.3 prettier@3.10.3 prettier-plugin-astro@1.1.2 cf@1.2.0
   ```

   Use the starters' actually installed versions and verify the resulting top-level dependency versions in the portfolio's own `package-lock.json`.

   | Package                 | Starter declaration       | Initial resolved version | Why                                                                                                                            |
   | ----------------------- | ------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
   | `astro`                 | `^7.5.2` in both starters | `7.5.2`                  | Core framework.                                                                                                                |
   | `@astrojs/sitemap`      | `^3.7.8` in `astro-blog`  | `3.7.8`                  | Sitemap generation.                                                                                                            |
   | `sharp`                 | `^0.35.0` in `astro-blog` | `0.35.6`                 | Both starters resolve this version. Declare it explicitly as the blog starter does for reliable build-time image optimization. |
   | `@astrojs/check`        | Absent                    | `0.9.12`                 | Static checking.                                                                                                               |
   | `typescript`            | Absent                    | `6.0.3`                  | `@astrojs/check@0.9.12` supports TypeScript 5 and 6. The current TypeScript 7.1.2 is outside its peer dependency range.        |
   | `prettier`              | Absent                    | `3.10.3`                 | Formatting.                                                                                                                    |
   | `prettier-plugin-astro` | Absent                    | `1.1.2`                  | Astro component formatting.                                                                                                    |
   | `cf`                    | Absent                    | `1.2.0`                  | Cloudflare build/preview/deploy tooling.                                                                                       |

   Omit the blog's `@astrojs/mdx` (8.2.0 installed) and `@astrojs/rss` (4.0.20 installed). The initial portfolio needs neither. Plain Markdown is sufficient for the later project pages, with MDX available if needed. The installed reference versions were checked against both starters' lockfiles, and registry metadata for the additional tools was verified on 2026-12-19. Use npm's ordinary caret ranges in `package.json` and commit the exact portfolio-specific lockfile. Change reference versions only if there is a concrete compatibility, security or relevant functionality reason. Recreate only the relevant starter files in the existing repository. Its Git history, README and migration documents are retained. The starters remain read-only references, and the portfolio and CI builds must be independently reproducible from the committed source and authorized build-time assets.

4. **Scripts** in `package.json`:

   ```json
   {
     "private": true,
     "type": "module",
     "packageManager": "npm@11.21.3",
     "engines": { "node": ">=22.23.4" },
     "scripts": {
       "dev": "astro dev",
       "build": "astro build",
       "preview": "astro preview",
       "astro": "astro",
       "check": "astro check",
       "format": "prettier --write .",
       "format:check": "prettier --check ."
     }
   }
   ```

   The first four scripts are the starters' own; `check`, `format` and `format:check` are added.

5. **Config files:**
   - `tsconfig.json` copied from the starters: `{ "extends": "astro/tsconfigs/strict", "include": [".astro/types.d.ts", "**/*"], "exclude": ["dist"] }`
   - `.prettierrc` with `{ "plugins": ["prettier-plugin-astro"] }`, and a `.prettierignore` for generated directories, installed dependencies and `package-lock.json`
   - `.gitignore`: start from the starters' file (`dist/`, `.astro/`, `node_modules/`, npm/yarn/pnpm logs, `.env`, `.env.production`, `.DS_Store`, `.idea/`) and add `.cloudflare/` (where `cf` writes build output and local state), `.env*` and the designated licensed-font staging directory (`src/assets/fonts/`). Keep the trial fonts exclusively in the external archive and locally installed font libraries.
6. **Astro config:**

   ```js
   // @ts-check
   import { defineConfig } from "astro/config";
   import sitemap from "@astrojs/sitemap";

   export default defineConfig({
     site: "https://www.miquelvila.cc",
     output: "static",
     trailingSlash: "always",
     build: { format: "directory", inlineStylesheets: "auto" },
     integrations: [sitemap()],
   });
   ```

   The `// @ts-check` line comes from the starters. Phase 2 adds a `fonts` block here, in the same shape as `astro-blog` (see Phase 2, step 2).

7. **Minimal pages:** a placeholder `index.astro` and `404.astro`. Run `npm run dev`, `npm run check`, `npm run build` and `npm run preview`.
8. **Editor and agent files:** copy `.vscode/extensions.json` (recommends the Astro extension, `astro-build.astro-vscode`) and `.vscode/launch.json` from `astro-basic`, and `AGENTS.md` from the starters (it points coding agents to the Astro docs and to `astro dev --background`).

**Exit criteria:** a fresh clone builds with `npm ci && npm run check && npm run build`, without any Cloudflare credentials.

## 5. Phase 2: Build the clone

**Result:** both pages rebuilt in Astro, matching the current desktop design, with proper phone and tablet layouts.

### Project structure

```
.
├── AGENTS.md                   from the starters
├── astro.config.mjs
├── cloudflare.config.ts        (Phase 4)
├── package.json
├── tsconfig.json
├── .nvmrc
├── .vscode/                    extensions.json, launch.json (from the starters)
├── docs/reference/             screenshots (optional)
├── public/
│   ├── _headers
│   ├── _redirects
│   ├── robots.txt
│   ├── favicon.svg
│   ├── favicon.ico
│   └── videos/                 encoded animations (.mp4, .webm)
└── src/
    ├── assets/
    │   ├── home/               40 still images and four video posters
    │   ├── about/portrait.jpg
    │   └── fonts/              ignored directory for licensed build-time .woff2 files
    ├── components/
    │   ├── BaseHead.astro      meta tags, canonical, Open Graph, font, global CSS (as in astro-blog)
    │   ├── Header.astro
    │   ├── Grid.astro
    │   ├── ImageTile.astro
    │   └── VideoTile.astro
    ├── consts.ts               site title and description (as in astro-blog)
    ├── data/home-grid.ts       tile order, alt text, image or video
    ├── layouts/Layout.astro    page shell (named as in astro-basic)
    ├── pages/
    │   ├── index.astro
    │   ├── about.astro
    │   └── 404.astro
    ├── scripts/motion.ts       animation playback (see step 7)
    └── styles/global.css
```

This follows the starters' layout: `astro-basic` for the page shell (`layouts/Layout.astro`, `pages/`, `public/` favicons), and `astro-blog` for site-wide metadata (`components/BaseHead.astro`, `consts.ts`, `styles/global.css` imported once in `BaseHead`). The blog template's `src/content.config.ts` and `src/content/` are added after launch for the project pages (section 10).

### Steps

1. **Global CSS.** A small reset, plus custom properties for colours, spacing (15px page margin, 10px gap), border radius and the type scale. Use `clamp()` for the header size so it scales between phone and desktop. Add visible focus styles.
2. **Font.** Install Scenery Unlicensed Trial Regular and Italic from `../assets/Tipografia/` on the local development computer. Only in Astro's development mode, apply `@font-face` definitions with `src: local("Scenery Unlicensed Trial Regular"), local("SceneryUnlicensedTrial-Regular")` for normal weight 400 and the corresponding `Scenery Unlicensed Trial Italic` / `SceneryUnlicensedTrial-Italic` names for italic weight 400. Use the same `--font-main` CSS property with a system fallback such as `Arial, Helvetica, sans-serif`. Keep the local-only CSS conditional on `import.meta.env.DEV` so even a local production build uses the public-safe fallback while the license is pending.
   - After acquiring the web license and private storage permission, arrange for the supplied licensed WOFF2 files to be available in the ignored `src/assets/fonts/` directory at build time. Register them with Astro's Fonts API in the same shape as `astro-blog`: in `astro.config.mjs`, `fonts: [{ provider: fontProviders.local(), name: "Scenery", cssVariable: "--font-main", fallbacks: ["Arial", "Helvetica", "sans-serif"], options: { variants: [ { src: ["./src/assets/fonts/scenery-regular.woff2"], weight: 400, style: "normal", display: "swap" }, { src: ["./src/assets/fonts/scenery-italic.woff2"], weight: 400, style: "italic", display: "swap" } ] } }]` (import `fontProviders` from `astro/config`), and `<Font cssVariable="--font-main" preload />` from `astro:assets` in `BaseHead.astro`. Use the original licensed web files and supported font settings. A plain `@font-face` with `font-display: swap` and a measured preload is an alternative implementation.
   - Keep fallback-only previews available during the licensing wait. After switching to licensed Scenery, repeat the typography, responsive layout and Lighthouse checks with the final licensed files. Verify that only authorized webfont files enter the build output.
3. **Layout.** `layouts/Layout.astro` takes `title` and `description` props. It renders `<html lang="en">`, a `<head>` containing `BaseHead.astro`, then `Header.astro` inside `<header><nav>`, and `<main>`. `BaseHead.astro` follows `astro-blog`: it imports `styles/global.css`, and renders the charset and viewport tags, favicons, `<link rel="sitemap" href="/sitemap-index.xml">`, the generator tag, the `Font` component, the canonical URL, the title and description, and Open Graph and Twitter tags. Default title and description live in `src/consts.ts`. Leave out the blog's RSS link.
4. **Prepare the gallery assets and home grid data.** Use the Phase 0 inventory and its `release_position` and `source_folder` fields to select the 44 launch items from `../assets/Images/`, including the two new Ver Aguas files. Copy or export web-ready stills into `src/assets/home/` and prepare the portrait from `../assets/Portrait/` in `src/assets/about/`. Follow the 2400 px long-side and JPEG quality guidelines above, and let Astro generate the final responsive variants at build time. Normalize the prepared asset names to lowercase, hyphen-separated, URL-safe descriptive file names. Remove the `+` from `miquelvila-lettering-boboli-squish+.mp4`, for example `miquelvila-lettering-boboli-squish.mp4`, and correct `reivsta` to `revista` in the editorial file name. Check for collisions and preserve a source-to-output mapping for future updates. Apply the same naming convention to videos and posters, while keeping the archive filenames intact. `src/data/home-grid.ts` exports a typed, ordered array. Each entry has `kind: "image" | "video"`, the imported image (or poster), the video file names, `alt` and an optional `credit`. Reordering the grid means editing only this file.
5. **Grid layout.** `Grid.astro` uses CSS Grid:
   - `grid-template-columns: repeat(var(--cols), 1fr)`, `align-items: start`, `gap: var(--gap)`
   - `--cols: 2` by default, `3` from about 640px, `4` from about 1024px
   - an optional max width (about 1160px) to match the current desktop proportions
   - 44 tiles form 11 complete rows of four on desktop. Display each complete source image or video in its native aspect ratio, with no inherited Readymag crops. Rows remain top-aligned and can differ in height.
6. **Still tiles.** `ImageTile.astro` renders Astro's `Picture`:
   - `formats={["avif", "webp"]}` as the default. Before fixing quality settings, compare AVIF and WebP visually on 4 or 5 representative works with fine type, thin lines, flat colour and gradients. Raise the quality, or drop AVIF for specific pieces, if you see banding or soft edges. Miquel should sign off on these.
   - `layout="constrained"`, `widths` around `[320, 480, 640, 960, 1280]` (capped by each source's size)
   - `sizes="(min-width: 1024px) 25vw, (min-width: 640px) 33vw, 50vw"` (adjust if a max width is set)
   - **Loading strategy:** `priority` (which sets `fetchpriority="high"`) on one or two likely LCP tiles only, normally the first or second tile. The other tiles in the first visible row get `loading="eager"` at normal priority. Everything below lazy-loads. Confirm the LCP element in Lighthouse and move `priority` to it if needed.
   - use natural aspect ratios (`width: 100%; height: auto`) and rounded corners in CSS. Do not copy the recorded Readymag crop coordinates into the launch layout.
7. **Animated tiles.**
   - **Art direction before encoding.** Keep the four retained animations uncropped, respecting their source aspect ratios. Generate posters from the same full framing as the final video. Use `miquelvila-catalina-lavs-festival.mp4` as the approved performance-based source for the Lavs Festival tile; preserve its 0.6-second motion and loop. Other archive videos, including Boboli, are outside this release.
   - **Encode** the four retained animations with ffmpeg, using the supplied MP4 source where appropriate and the GIF sources for the other animations. If a supplied MP4 already meets the approved web delivery requirements and framing, it can be reused after verification. The commands below illustrate the GIF workflow and can use MP4 input as well, with an appropriate crop filter before scaling when needed. Keep the sources in `../assets/Images/` and commit the optimized outputs under `public/videos/` and posters under `src/assets/home/`:

     ```sh
     # MP4 (H.264), ~800px wide, even dimensions, fast start, no audio
     ffmpeg -i in.gif -vf "scale=800:-2:flags=lanczos" -c:v libx264 -pix_fmt yuv420p \
       -crf 23 -preset slow -movflags +faststart -an out.mp4
     # WebM (VP9, opaque video)
     ffmpeg -i in.gif -vf "scale=800:-2:flags=lanczos" -c:v libvpx-vp9 -pix_fmt yuv420p -crf 38 -b:v 0 -an out.webm
     # Poster frame
     ffmpeg -i in.gif -vframes 1 poster.png
     ```

     If an animation needs transparency, H.264 can't carry it: use animated WebP (or VP9 with alpha) for that piece instead. Compare each result with the original GIF for speed, colour, legibility and loop point, and have Miquel approve a few on a phone and on desktop.

   - **Markup.** `VideoTile.astro` renders `<video muted loop playsinline preload="none" loading="lazy">` with WebM and MP4 sources, explicit `width` and `height`, and a poster generated with `getImage()` (WebP). `preload="metadata"` with `autoplay` does not stop off-screen videos from downloading, so off-screen videos must not autoplay from the start.
   - **Playback script** (`motion.ts`, a few dozen lines, loaded as a module):
     - An `IntersectionObserver` autoplays each video when it enters the viewport and pauses it when it leaves, without requiring hover or tap. This also limits how many videos decode at once.
     - With `prefers-reduced-motion: reduce`, videos stay on their poster frame.
     - A small, keyboard-accessible pause/play control on each animated tile (or one global control). Looping motion longer than 5 seconds needs one for accessibility (WCAG 2.2.2).
   - **First-row animation.** The Liceu tile is above the fold. Its poster must appear immediately, but its video download must not compete with the first-row images. Start with `preload="none"` and no `loading="lazy"`, show the poster at once, and have the script start the video after the page's `load` event. If the poster turns out to be the LCP element, preload it in `<head>` with `<link rel="preload" as="image" fetchpriority="high">` (using the same URL Astro generates for the `poster` attribute). Then measure on a throttled mobile profile: if starting the video earlier (for example with `preload="auto"`) doesn't move LCP or the first-row image timings, it's fine to start it sooner.
   - Keep each video file well under Cloudflare's 25 MiB per-file limit (they should be well under 2 MB).
8. **About page.** The bio, Instagram link, a `mailto:` email link, the portrait (`Picture`, lazy) **with its photo credit**, and the four lists as `<section>`s with `<h2>` headings. Use a 4-column grid on desktop, 2 on tablets and 1 on phones. Keep the original wording and spelling.
9. **404 page.** Same layout, a short message and a link home. It must return HTTP 404.
10. **Redirects.** `public/_redirects`:

    ```
    /1           /        301
    /1/          /        301
    /p31102495   /about/  301
    /p31102495/  /about/  301
    ```

11. **SEO files.** Preserve the current favicon initially, an Open Graph image (1200×630, made from a few tiles), meta descriptions from the current site, and `public/robots.txt` pointing to `sitemap-index.xml`. Preserve the existing public sitemap address with a `/sitemap.xml /sitemap-index.xml 301` rule in `_redirects`.
12. **Visual review.** Compare both pages with the reference screenshots at each width, then review the preview with Miquel on his own phone and desktop.

**Exit criteria:** Miquel has approved both pages on desktop and mobile, including the final typeface, framing of the existing artwork and choice of Lavs Festival animation. The intended font's web usage rights (or an approved alternative) must be confirmed before production cutover.

## 6. Phase 3: Performance and testing

Locally, run Lighthouse on the production build (`npm run build`, then `npm run preview`) in a private Chrome window, never on the dev server. `npx cf dev` runs Astro's dev server, so it doesn't apply `_headers`, `_redirects` or Cloudflare's status codes. Check those on a deployed preview URL (Phase 4), and repeat Lighthouse there too, since that result is the one that counts.

### Lighthouse targets

Run each page three times, on mobile and desktop, with the same settings as the baseline, and use the median.

| Metric                                       | Aim         | Acceptance threshold                              |
| -------------------------------------------- | ----------- | ------------------------------------------------- |
| Performance (mobile and desktop)             | 100         | 95 or higher, repeatably                          |
| Accessibility, Best Practices, SEO           | 100         | 100                                               |
| Largest Contentful Paint (mobile)            | under 2.0 s | 2.5 s or less                                     |
| Cumulative Layout Shift                      | 0           | 0.1 or less                                       |
| Total Blocking Time                          | 0 ms        | 200 ms or less                                    |
| Home page transfer before scrolling (mobile) | under 1 MB  | agreed with Miquel if a piece needs more fidelity |

Record the results next to the Readymag baseline.

### Checks

- [ ] In the network panel, the first visible row's images (and the LCP image first) load before anything else, with the right size variant. Native lazy loading starts fetching tiles a little before they reach the viewport, which is intended. What matters is that nothing far below the fold competes with the first row.
- [ ] Off-screen videos don't download until they approach the viewport.
- [ ] No image is served larger than about twice its displayed width (check `sizes` against the real column widths).
- [ ] Astro inlines the small CSS; the font loads once.
- [ ] No requests to `rmcdn.net` or any other third party.
- [ ] Layout at 320, 390, 768, 1024, 1440 and 1920px, with no horizontal overflow.
- [ ] Safari and Chrome on desktop, Safari on an iPhone, Chrome on Android: videos play inline and loop, and reduced motion works.
- [ ] Keyboard: logical tab order, visible focus, pause controls reachable.
- [ ] Routing, on a deployed preview URL: `/about` and `/about/`, the old URLs, a missing page (HTTP 404), and the cache headers.
- [ ] `npm run format:check` and `npm run check` pass.

## 7. Phase 4: Deployment with Cloudflare Workers Builds

**Result:** every push to `main` builds and publishes the site; every other branch gets a preview URL. A fully static site does not need the `@astrojs/cloudflare` adapter.

1. **Config.** Add `cloudflare.config.ts` at the root, following [Astro's Cloudflare guide](https://docs.astro.build/en/guides/deploy/cloudflare/) and the [`cloudflare.config.ts` reference](https://developers.cloudflare.com/cf/projects/cloudflare-config/). Before the cutover:

   ```ts
   import { defineConfig } from "cf/config";

   export default defineConfig({
     worker: {
       name: "miquelvila",
       compatibilityDate: "YYYY-MM-DD", // the day of the first deploy
       assets: {
         notFoundHandling: "404-page",
         htmlHandling: "auto-trailing-slash", // the default; matches trailingSlash: "always"
       },
     },
   });
   ```

   With no `domains` set, `workersDev` and `previewUrls` both default to `true`, so the site gets a `workers.dev` address and branch preview URLs. Phase 5 changes this config.

2. **First deploy.** Optionally run `npx cf deploy` once by hand to see it succeed. `npx cf dev` is only Astro's dev server, so check the 404 page, redirects and headers on the deployed address instead.
3. **Connect GitHub.** In the Cloudflare dashboard (Miquel's account): Compute, Workers & Pages, Create application, Import a repository. Install the Cloudflare GitHub app for this repository only.
4. **Build settings.**

   | Setting           | Value                                         |
   | ----------------- | --------------------------------------------- |
   | Production branch | `main`                                        |
   | Root directory    | `/`                                           |
   | Build command     | `npm run check && npx cf build`               |
   | Deploy command    | `npx cf deploy --prebuilt`                    |
   | Preview builds    | On for all non-production branches            |
   | Preview command   | `npx cf previews deploy` (see the note below) |
   | Node and npm      | From `.nvmrc` and `packageManager`            |

   Running `astro check` in the build command means a type error stops the deploy. Check the build log once to confirm the pinned Node and npm versions were used.

   **Licensed webfonts with a public repository.** Initially the Cloudflare build uses the system-font fallback and requires no font credentials. After Miquel obtains the web license, confirm a permitted private asset storage/CI workflow with Formagari. Add a pre-build retrieval step for the original licensed WOFF2 files using scoped credentials stored in Cloudflare's build secrets. Stage the files in the ignored `src/assets/fonts/` directory. Keep downloads, private URLs where required, and credentials out of Git and build-log output. Once the licensed font is enabled for production, a missing or failed font retrieval must fail that build before deployment. Verify licensed media access, clean-checkout builds, and absence of trial font files from `dist/` and all preview deployments.

   **Build only once on preview branches.** Workers Builds runs the build command on every branch, and `cf previews deploy` runs its own build in preview mode. As written, preview branches would build twice, which is slower but still correct. On the first preview build, check the log and pick whichever of these works with the installed `cf`:
   - `npx cf previews deploy --prebuilt`, if that flag exists, so the preview reuses the build command's output; or
   - set the build command to just `npm run check`, the deploy command to `npx cf deploy` (without `--prebuilt`), and the preview command to `npx cf previews deploy`, so each command does its own single build.

5. **Previews.** New Workers use Worker Previews by default. The Workers Builds preview command defaults to `npx wrangler preview`, so replace it with `npx cf previews deploy`, which Cloudflare's build docs list for projects that use `cloudflare.config.ts` (it builds the project in preview mode and uploads a Worker Preview). Wrangler isn't needed. Each branch or pull request then gets its own preview URL.
6. **Keep previews out of search engines.** Preview and `workers.dev` URLs are public by default. Either protect them with Cloudflare Access (free for small teams), or send `X-Robots-Tag: noindex` on those hostnames through `_headers` (check the host-pattern syntax in Cloudflare's headers docs). After the cutover, the production `workers.dev` address is turned off (Phase 5), so there is only one public copy.
7. **Cache headers.** `public/_headers`:

   ```
   /_astro/*
     Cache-Control: public, max-age=31536000, immutable
   /videos/*
     Cache-Control: public, max-age=31536000, immutable
   ```

   Video files aren't fingerprinted, so give a changed video a new file name. HTML, `robots.txt` and the sitemap keep the default revalidation.

8. **Verify.** Open a small pull request, check its preview URL, merge it, and confirm production updates within a few minutes.

**Exit criteria:** pushes to `main` deploy, branches produce previews, nothing else reaches production, and Readymag still serves the domain.

## 8. Phase 5: Domain and DNS cutover

**Result:** www.miquelvila.cc served by the new site, with no downtime. The DNS move and the host switch are separate steps, so each can be checked and undone on its own.

Before switching the live domain, confirm that Miquel has approved the production typography, obtained the appropriate web license, and that the authenticated private asset delivery workflow succeeds from a clean Cloudflare build. Use the approved, appropriately licensed alternative if the intended font cannot be licensed in time.

### Step A: Move DNS to Cloudflare (site still on Readymag)

Discovery verified Namecheap BasicDNS and MX/SPF records pointing to Namecheap email forwarding. Miquel confirmed he uses no `@miquelvila.cc` addresses. Preserve the old zone export for rollback and omit the unused forwarding MX and associated SPF records from the new zone after verifying that no other mail services depend on them. Review CAA records for the new TLS certificate. The public record snapshot is in the Phase 0 report.

1. **Add miquelvila.cc to Cloudflare** (Free plan, Miquel's account). Compare the imported records with the export from Phase 0, including MX, TXT (SPF, DKIM, DMARC, verification) and CAA. Mail-related records must be "DNS only", not proxied.
2. **DNSSEC, before the move.** If the domain has a DS record at the registrar, **remove it first**, wait for its TTL to expire (often 24 to 48 hours), and confirm with `dig DS miquelvila.cc` that it's gone. Changing nameservers while an old DS record is published can make validating resolvers return SERVFAIL, so the domain looks offline.
3. **Change the nameservers** at the registrar to Cloudflare's two, with Miquel acting as domain owner and Albert assisting. Wait until Cloudflare marks the zone active and the old NS TTL has passed. Check that the Readymag site and any email still work.
4. **DNSSEC, after the move.** In Cloudflare, under DNS, then Settings, enable DNSSEC. Copy the DS record it shows to the registrar (algorithm 13, ECDSA P-256 with SHA-256, if the registrar asks). Wait until Cloudflare reports DNSSEC as active, then verify validation: `dig +dnssec www.miquelvila.cc` should return RRSIG records, and [DNSViz](https://dnsviz.net/) should show a valid chain. Skip this step if DNSSEC was never on and you don't want it, though it's recommended.

Read-only checks:

```sh
dig NS miquelvila.cc
dig DS miquelvila.cc
dig A miquelvila.cc
dig CNAME www.miquelvila.cc
dig MX miquelvila.cc
curl -IL https://www.miquelvila.cc/
```

### Step B: Switch the site to the Worker

The only moment of possible downtime is between deleting the Readymag records and the custom domains going live. Everything that can be prepared beforehand is, so that gap is a few seconds of dashboard work, not a build.

1. **Before the cutover:**
   - The approved version is live on `main` and its `workers.dev` address has passed the Phase 3 checks (pages, redirects, headers, 404, Lighthouse).
   - A branch with the config change below has a green preview build, so the config is known to work.
   - A day ahead, lower the TTL of the `www` and apex records to the minimum, so any rollback spreads quickly.
   - **Save** the current Readymag records for `www` and the apex (type and value), for rollback.
2. **Switch, in one sitting, in the dashboard:** delete the Readymag CNAME (and any A or AAAA records) for `www` and the apex, since Cloudflare can't create a Worker custom domain over an existing CNAME. Then immediately add `www.miquelvila.cc` and `miquelvila.cc` under the Worker's Domains & Routes. Cloudflare creates the DNS records and certificates. Confirm HTTPS works on both.
3. **Bring the config in line** by merging the prepared branch, so the hosting setup is version-controlled. In `cloudflare.config.ts`, it adds to `worker`:

   ```ts
   domains: ["www.miquelvila.cc", "miquelvila.cc"],
   workersDev: false,  // turns off the production workers.dev address
   previewUrls: true,  // must be explicit: it defaults to workersDev
   ```

   Without `previewUrls: true`, turning off `workersDev` would also turn off branch preview URLs. After the deploy, check in the dashboard that both domains are still attached, the production `workers.dev` address is off, and branch previews still work.

4. **Canonical address.** Keep `www`, as today. Add a Redirect Rule from `miquelvila.cc/*` to `https://www.miquelvila.cc/${1}`, 301, keeping the query string. Test it for loops.
5. **Test** from a clean browser and a phone on mobile data: both hostnames over HTTP and HTTPS, `/about/`, the old URLs, a missing page, the sitemap and `robots.txt`. Confirm production sends no `noindex` header. Run Lighthouse on the live domain.
6. **Watch** for 2 or 3 days. Then disconnect the domain in Readymag and cancel the subscription. Optionally, submit the sitemap in Google Search Console.

### Rollback

| Problem                     | What to do                                                                                                                                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A build fails               | Nothing changes in production. Fix it on a branch.                                                                                                                                                                  |
| A deploy breaks the site    | Roll back to the previous version in the Worker's Deployments view, then revert the commit so the next deploy matches.                                                                                              |
| The cutover (Step B) fails  | Detach the Worker custom domains in the dashboard (and revert the `domains` change if it was merged), then restore the saved Readymag records. With the lowered TTL, Readymag serves the site again within minutes. |
| The DNS move (Step A) fails | Fix the zone with the recorded configuration, or point the registrar back to the old nameservers, keeping DNSSEC off until things are stable.                                                                       |

## 9. Phase 6: Documentation

Update `README.md` so either of you can work on the site without this plan:

- Setup: verify the pinned Node and npm versions with `node --version` and `npm --version`, then run `npm ci` and `npm run dev`.
- How to add, replace or reorder a home tile: web-ready export settings, normalized file naming and source-to-output mapping, alt text, and the ffmpeg commands and crop settings for animations.
- Checks before committing: `npm run check`, `npm run format:check`, `npm run build`.
- Publishing: branch, push, review the preview URL (send it to Miquel), merge to `main`.
- Where the Cloudflare settings live (`cloudflare.config.ts`, `_headers`, `_redirects`, the dashboard), how to read a failed build log, and how to roll back.
- Where the source asset archive (`../assets`, with `Images/` as the selected media source) and DNS backup are kept, which prepared artwork files must be committed, how to install the local Scenery trial fonts for evaluation, and how the licensed WOFF2 files are supplied securely to Cloudflare Builds once available.

## 10. After launch

- **Project pages (7 or 8).** A `projects` content collection, set up like `astro-blog`'s `blog` collection: `src/content.config.ts` uses the `glob()` loader from `astro/loaders` and `z` from `astro/zod`, with one Markdown file per project in `src/content/projects/`, validated by a schema (title, year, client, cover via `image()`, gallery, credits, order). One template, `src/pages/projects/[slug].astro`, renders them all, and matching home tiles become links.
- **Contact form.** Agree first on the fields, recipient, spam protection and privacy text. Then keep the pages static and add one on-demand route: install `@astrojs/cloudflare`, handle the form with an Astro Action, verify Cloudflare Turnstile, and send through an email API such as Resend (API key as a Worker secret). A hosted service such as Formspree is the no-server alternative.
- **Analytics (optional).** Cloudflare Web Analytics: free, cookieless, no consent banner needed.
- **Editing without Git (only if needed).** If Miquel wants to publish on his own, evaluate a Git-based CMS later. It isn't needed for the first release.

## 11. Open questions

- Keep `www.miquelvila.cc` as the main address? This plan assumes yes.
- Before launch, Miquel intends to purchase the Scenery web license. Confirm the licensed WOFF2 delivery and permitted private build-time storage workflow, or his approved alternative if the license is delayed past launch.
- Before Phase 4, create the Cloudflare account in Miquel's name and grant Albert collaborator access. Before Phase 5, export the complete Namecheap DNS zone and coordinate the cutover.
- Keep the existing www canonical hostname, favicon, static gallery items and English content as defaults, unless Miquel requests a change during the visual review. All unused archive media are reserved for later work.

## 12. Sources

- Reference starters: `~/Desktop/astro-basic` and `~/Desktop/astro-blog`, created with `npm create astro@latest` on 2026-12-19 (Astro 7.5.2, Vite 8.4.4, sharp 0.35.6)

- [Cloudflare CLI (`cf`) 1.0 general availability](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) (recommended default CLI, 8 December 2026)
- [Astro: Deploy to Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/)
- [Astro: Image and Assets API](https://docs.astro.build/en/reference/modules/astro-assets)
- [Cloudflare Pages docs](https://developers.cloudflare.com/pages/) (recommends Workers for new static sites)
- [Cloudflare: Workers vs Pages compatibility matrix](https://developers.cloudflare.com/workers/static-assets/compatibility-matrix)
- [Cloudflare `cloudflare.config.ts` reference](https://developers.cloudflare.com/cf/projects/cloudflare-config/) (`domains`, `workersDev`, `previewUrls`, `assets`)
- [Cloudflare `cf` projects](https://developers.cloudflare.com/cf/projects/) (`cf dev` runs the framework's dev server; `.cloudflare/` output)
- [Workers Builds configuration](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/) (preview command, `cf previews deploy`)
- [Cloudflare Worker Previews](https://developers.cloudflare.com/workers/previews/get-started/)
- [web.dev: Browser-level image lazy loading](https://web.dev/articles/browser-level-image-lazy-loading)
- [Cloudflare Workers custom domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/) (no custom domain over an existing CNAME)
- [Cloudflare DNSSEC](https://developers.cloudflare.com/dns/dnssec/)
- [web.dev: Optimize LCP](https://web.dev/articles/optimize-lcp)
- [web.dev: Lazy-loading video](https://web.dev/articles/lazy-loading-video)
- [web.dev: Replace animated GIFs with video](https://web.dev/articles/replace-gifs-with-videos)

- [Formagari EULA](https://formagari.com/eula) (local trial evaluation, published webfont licensing and storage restrictions)
