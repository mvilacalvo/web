# Miquel Vila — Astro and Cloudflare migration plan

**Date:** 19 December 2026  
**Status:** Proposed implementation plan  
**Current site:** <https://www.miquelvila.cc/>  
**Repository:** `~/Webs/miquelvila/miquelvila`

## 1. Objective and scope

Rebuild Miquel Vila's existing graphic design portfolio as an independently maintained static website using Astro and Cloudflare Workers Static Assets. Preserve the current artwork, visual identity, content and interactions in the first release, while making the layout properly responsive and optimizing the delivery of images and animations.

The first release includes:

- The home page with the existing portfolio gallery, in the intended order.
- The About page, including biography, contact information, portrait, Instagram link and photography credit.
- Shared navigation, typography and visual styling.
- Responsive layouts, accessible markup, optimized images and animated media.
- Basic SEO, a custom 404 page and URL compatibility with the current site.
- Automatic production deployments from GitHub's `main` branch, with preview deployments for review.
- Migration of the existing domain once the new website is approved.

Individual project pages (approximately seven or eight), a contact form and further visual improvements are subsequent releases. The initial architecture should accommodate these features without requiring a redesign of the underlying stack.

## 2. Current website and decisions to validate

### Initial observations

The existing website was inspected on 19 December 2026. At the time of inspection, the home page contained 24 image elements, five of which referenced GIF files. The gallery displayed artwork of differing aspect ratios and cropped dimensions. Some images included credits. The site served media from `rmcdn.net` and the animated images had source dimensions considerably larger than their rendered sizes.

The About page contained a biography, contact information, an Instagram link and a portrait with a photography credit. The navigation linked to `/1/` for the home page and `/about/` for the About page.

These observations establish the initial migration scope. The complete response-size baseline, exact original breakpoints, animation behavior, asset originals, canonical URL and current DNS configuration still need to be recorded during discovery.

| Decision            | Proposed approach                                                                                                                                    |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Canonical hostname  | `https://www.miquelvila.cc`, subject to checking the existing redirect and canonical behavior. Preserve the established hostname if it differs.      |
| Canonical home path | `/`, with legacy `/1` and `/1/` redirects if these are confirmed equivalent to the home page.                                                        |
| About path          | `/about/`, with `/about` accepted and redirected consistently.                                                                                       |
| Gallery layout      | Reproduce the intended rhythm, image sizes, crops and ordering using CSS Grid and native CSS. Confirm the desired small-screen behavior with Miquel. |
| Source assets       | Original web-ready artwork and animation exports supplied by Miquel, with storage appropriate to their size and terms of use.                        |
| Editing workflow    | Git-based updates initially. Miquel reviews preview deployments before design changes go live.                                                       |
| Cloudflare account  | Prefer a project and domain owned by Miquel, with collaborator access for Albert.                                                                    |

## 3. Selected technology stack

| Layer                 | Technology                                                             | Purpose                                                                           |
| --------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Build and templating  | Latest stable Astro                                                    | Pre-render pages and share components and layouts.                                |
| Language              | Astro templates, HTML, TypeScript                                      | Type image metadata and component interfaces.                                     |
| Styling               | Native CSS, Grid, Flexbox and custom properties                        | Responsive, custom art direction and shared typography and spacing.               |
| Client interactions   | Browser APIs and small TypeScript scripts as needed                    | Preserve existing gallery interactions with minimal download and execution costs. |
| Images                | Astro asset pipeline with its Sharp image service                      | Generate responsive sizes and compressed variants at build time.                  |
| Animations            | FFmpeg, with browser-native video or optimized animated raster formats | Retain intended motion with smaller transfers.                                    |
| Toolchain             | Node.js 24 LTS, npm                                                    | Local development and reproducible dependency installation.                       |
| Formatting and checks | Prettier, `prettier-plugin-astro`, `astro check`, TypeScript           | Consistent source formatting and static validation.                               |
| SEO                   | Astro sitemap integration                                              | Generate a sitemap for current and future pages.                                  |
| Source control        | Existing GitHub repository                                             | Versioned website and deployment source.                                          |
| Hosting               | Cloudflare Workers Static Assets, Free plan                            | Host the generated static HTML, CSS, fonts, images and videos.                    |
| Deployment            | Cloudflare Workers Builds, Wrangler                                    | Automatically build and deploy from GitHub.                                       |
| Testing               | Chrome DevTools, Lighthouse, browser checks                            | Verify behavior, visual quality and performance.                                  |

Astro will use static output. Its build generates files in `dist/`. The CDN serves those files directly. The initial site requires no Astro Cloudflare adapter, Worker entry-point script, database, CMS, paid image transformation service or JavaScript UI framework.

Cloudflare's documentation recommends Workers Static Assets for new static websites. Static asset requests are currently free and unlimited. The free plan allows 20,000 static files per version, with a 25 MiB limit per asset. Workers Builds currently includes 3,000 build minutes per month and a 20-minute limit per build. These allowances are sufficient for the proposed site, provided the gallery assets are prepared appropriately. Check the current limits again before deployment.

References: [Astro on Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/) · [Static Assets pricing](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/) · [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) · [Build pricing](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/)

### Architecture

```mermaid
flowchart LR
    A[Original artwork and text] --> B[Astro source and web-ready assets]
    B --> C[GitHub repository]
    C -->|Push to main| D[Cloudflare Workers Builds]
    D -->|Astro build| E[dist]
    E -->|Wrangler deploy| F[Cloudflare Static Assets CDN]
    F --> G[miquelvila.cc]
    C -->|Feature branch / PR| H[Preview deployment]
    H --> I[Miquel reviews]
    I -->|Approve and merge| C
```

The generated website remains a portable static artifact and can be deployed to another static host if hosting requirements change in the future.

## 4. Phase 1 — Discovery, backup and acceptance reference

Complete discovery while the original website is still available.

1. Inventory the current site and record the actual URLs, HTTP redirect chains, canonical tags, page titles, descriptions, icons, external links and any indexing directives.
2. Capture screenshots of both pages at representative widths, including narrow phones (320–390 px), tablets (768 px), desktop (1280–1440 px) and wide displays (1920 px). Capture long pages and video recordings where behavior or motion matters.
3. Measure the layout and note the intended columns, gaps, margins, image alignment, crop, corner radii, text sizes, font family, line height, navigation placement and behavior. Identify unintended overflow or breakpoints that are currently broken. Obtain agreement on the intended mobile layout where the original is ambiguous.
4. Catalogue the gallery artwork and portrait, including logical order, project name, file name, source dimensions, crop or focal point, displayed aspect ratio, alternative text, credits, associated links and animation details. Note whether gallery items open a larger image, link elsewhere or have other interactions, including keyboard behavior.
5. Obtain originals directly from Miquel's design files where available. Collect webfont files and confirm the web embedding license, along with approved originals for third-party photographs and other artwork. If only a builder-generated asset exists, record its resolution and compression before adopting it.
6. Back up the current pages, relevant assets, content, and provider settings. Keep the existing builder account and website operational through validation and DNS cutover.
7. Run Lighthouse on the existing home and About pages for mobile and desktop. Save three comparable cold-load results per page, including the performance score, LCP, CLS, TBT, total transferred bytes, number of requests, image and font sizes, and the LCP element. Use median results as the comparison baseline. Record the date, device profile and throttling settings. If performance tooling cannot reach the existing site, record that limitation and still establish the baseline from browser network observations where possible.
8. Confirm the domain registrar, authoritative DNS provider, existing nameservers, DNS records, TLS arrangements, any email or external services using the domain, DNSSEC status, Cloudflare account access and GitHub permissions.

Use the artwork and reference material as the visual source of truth for the migration. Keep the reference captures and full-resolution masters in a location accessible to both collaborators, outside the deployed `dist/` output.

**Exit criteria:** Miquel has confirmed the visual reference and content inventory. All required assets are available or explicitly identified as outstanding. The existing website remains accessible and the domain's current configuration is documented.

## 5. Phase 2 — Set up the development environment

The existing repository already has a `README.md` and a clean `main` branch tracking `origin/main`, as inspected on 19 December 2026. Preserve its Git history and retain the useful information in the README.

### Local prerequisites

- Install or select a current supported Node.js 24 LTS patch release, using the existing Node version manager if available. Current Astro documentation requires at least Node.js 22.23.4. Use the same exact Node version locally and in Cloudflare Builds through `.nvmrc`.
- Record the package manager version and keep `package-lock.json` committed. Set the exact npm version in `package.json`'s `packageManager` field so Cloudflare and local environments agree.
- Install the official Astro extension in VS Code. FFmpeg and a browser capable of Lighthouse testing are needed for asset preparation and validation.

### Initialize Astro in the existing repository

Once implementation begins, create a development branch. Since the repository already contains files and Git metadata, use Astro's documented manual installation in the existing directory. This avoids overwriting the README or creating a nested repository.

```sh
cd ~/Webs/miquelvila/miquelvila
git status --short --branch
git switch -c astro-migration

npm init -y
npm install astro @astrojs/sitemap
npm install --save-dev @astrojs/check typescript prettier prettier-plugin-astro wrangler
```

Confirm the installed Astro version and image service on the chosen release. Astro uses Sharp for local optimization by default. Add `sharp` as a direct dependency only if required by that release or the project's explicit image-processing needs.

Update `package.json` with the project name, `private: true`, the Node and npm versions, and the following scripts:

```json
{
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "check": "astro check",
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

Add a TypeScript configuration extending `astro/tsconfigs/strict`, Prettier configuration for `.astro` files, and `.gitignore` entries for `node_modules/`, `dist/`, `.astro/`, `.wrangler/`, local environment files and operating-system artifacts. Configure `.prettierignore` to skip binary assets, generated folders and dated migration plan documents. This keeps formatting checks focused on the website source and its configuration. Commit the lockfile and relevant source and configuration files.

The initial `astro.config.mjs` should be similar to the following, assuming the proposed canonical hostname is confirmed in discovery.

```js
import { defineConfig } from "astro/config";
import sitemap from "@astrojs/sitemap";

export default defineConfig({
  site: "https://www.miquelvila.cc",
  output: "static",
  trailingSlash: "always",
  build: {
    format: "directory",
    inlineStylesheets: "auto",
  },
  integrations: [sitemap()],
});
```

Create a minimal, deployable home page and 404 page. Run the following before completing the scaffold:

```sh
npm run dev
npm run check
npm run build
npm run preview
```

Verify the scaffold through the production preview and submit the foundation as a small initial commit or pull request. Update the README to document the local development workflow on both collaborators' computers.

References: [Install Astro manually](https://docs.astro.build/en/install-and-setup/#manual-setup) · [Astro configuration](https://docs.astro.build/en/reference/configuration-reference/) · [Cloudflare build image](https://developers.cloudflare.com/workers/ci-cd/builds/build-image/)

**Exit criteria:** A new collaborator can clone the GitHub repository, select the documented Node version, run `npm ci`, and successfully start and build the minimal project without provider credentials.

## 6. Phase 3 — Architecture and asset preparation

### Proposed repository layout

```text
.
├── public/
│   ├── favicon.svg              # or existing approved favicon files
│   ├── robots.txt
│   ├── _headers
│   ├── _redirects
│   └── media/                   # already optimized video and poster assets
├── src/
│   ├── assets/
│   │   ├── images/
│   │   │   ├── gallery/
│   │   │   └── about/
│   │   └── fonts/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Gallery.astro
│   │   └── GalleryItem.astro
│   ├── data/
│   │   └── gallery.ts
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── about.astro
│   │   └── 404.astro
│   └── styles/
│       └── global.css
├── .gitignore
├── .nvmrc
├── .prettierrc.*
├── astro.config.mjs
├── package.json
├── package-lock.json
├── tsconfig.json
├── wrangler.jsonc
└── README.md
```

The layout is a starting point. Add components when content or rendering logic is shared or benefits from a clear interface. `gallery.ts` should hold the ordered, typed gallery items and import their still image assets explicitly. Keep page-level copy in the relevant pages until reuse justifies separate content files.

`BaseLayout.astro` should provide document metadata, fonts, global styles, canonical URLs, shared navigation and a slot for page content. Component styles remain scoped where appropriate. Shared design values belong in CSS custom properties.

Astro imports processed raster images from `src/assets/`. Files placed under `public/` are copied verbatim to the build output, so only deploy-ready files such as pre-encoded videos, SVG icons and configuration files should go there.

### Image pipeline

1. Export web-ready images from the originals without unnecessary layers or metadata. Keep sufficient resolution for full-width mobile and high-density desktop displays. Preserve the approved master files separately.
2. Use meaningful stable file names and an ordered gallery data structure with descriptions, credits, image types, crops and optional links. Maintain the same visual sequence on the home page.
3. Preserve color accuracy with an appropriate web color space such as sRGB. Compare image variants for banding, fine type, transparency, gradients and sharp edges before reducing image quality. Use SVG where the original artwork is suitable for vector delivery and publication is approved.
4. Use Astro's `<Image />` or `<Picture />` component, with `layout="full-width"` where appropriate and explicit `sizes` tailored to actual CSS column widths. Astro generates `srcset` at build time. Supply explicit candidate `widths` when needed to better match the gallery. Candidate widths such as 320, 480, 640, 960 and 1280 px are a starting point, limited by each source image's dimensions and intended maximum display size.
5. Start with WebP output, compare AVIF for photographs or other suitable work, and use PNG or lossless output selectively if the visual material requires it. Evaluate a few representative works before settling on compression and format defaults. If two formats provide a useful compatibility or compression benefit, use `<Picture />` with an appropriate fallback.
6. Preserve the intended image crop using the aspect ratio and `object-fit`/`object-position` as needed. Ensure the browser can allocate the final dimensions before the image loads through intrinsic width/height or CSS aspect-ratio containers.
7. Set the likely LCP image to eager loading and high fetch priority. Astro's `priority` property sets these hints, so apply it selectively. Load other initially visible items eagerly at normal priority, and lazy-load media below the fold. Measure the likely initially visible items at different widths and adjust the approach accordingly.
8. Serve images from the portfolio's own origin. Inspect the built HTML to ensure that the browser can discover image sources immediately and receives correctly generated `srcset`, `sizes`, dimensions, alt text and loading attributes.

Do not commit large design masters such as layered PSDs or unnecessarily large animation sources. Store the masters in the agreed archive and version the web-ready source images and deployable motion assets required for a clean, reproducible build. Track repository size and the largest files before committing media. Ordinary Git with optimized source assets should suffice initially. If any genuinely required files exceed GitHub or Cloudflare's file limits, determine an appropriate storage strategy before proceeding.

References: [Astro images](https://docs.astro.build/en/guides/images/) · [Image and assets API](https://docs.astro.build/en/reference/modules/astro-assets/) · [Optimizing LCP](https://web.dev/articles/optimize-lcp)

### Animated artwork pipeline

Assess each of the five GIF references individually, preserving the artistic intent, including playback speed, colors, legibility, loop boundaries and transparency where present.

- Obtain original motion exports when possible. Inspect source dimensions, frame rate, duration and file size with FFmpeg tools. Compare a compact MP4 (H.264) and, where useful, a WebM (VP9) variant with the current animation. Graphic assets with transparency may benefit from animated WebP or another suitable format.
- Resize encodes to a sensible maximum display size. Use an appropriate quality setting and remove audio tracks where the original animation is silent. Approve representative output with Miquel on desktop and a high-density phone.
- Implement motion with native `<video>` elements (`muted`, `loop`, `playsinline`, with autoplay for animations intended to start immediately). Include an optimized static poster and a strategy to defer off-screen video sources and playback. Lazy video activation using Intersection Observer is a small JavaScript enhancement if browser-native behavior is insufficient. Verify that deferring media does not leave empty gallery cells.
- Respect `prefers-reduced-motion` by showing the poster or a paused frame, with an accessible way to start or stop motion as appropriate. Automatic motion lasting more than five seconds alongside other content needs an effective pause, stop or hide mechanism unless essential.
- Limit simultaneous decoding and playback on low-powered devices. Test autoplay and looping on Safari/iOS, Android and desktop browsers.
- Keep encoded videos and their delivery-ready posters in `public/media/`, or import still posters through Astro if responsive variants are needed. Check final file sizes against Cloudflare's 25 MiB per-file limit and record encode settings for future artwork updates.

Reference: [Replace animated GIFs with video](https://web.dev/articles/replace-gifs-with-videos)

**Exit criteria:** The gallery data and source media are available in the agreed structure, representative image and animation formats have been visually approved, and a fresh checkout can build the necessary asset variants.

## 7. Phase 4 — Rebuild the website

### Shared layout and typography

- Implement the common navigation, site title, active link state and document structure using semantic header, nav and main elements. Match the typography, spacing and visual alignment from the references.
- Load only the font families and weights used by the site. Prefer approved local WOFF2 files, using Astro's font support or plain `@font-face` declarations. Choose suitable font fallbacks to limit layout shifts and use `font-display: swap` where appropriate. Preload only a critical font after measuring its effect.
- Provide visible keyboard focus, a logical reading order, sensible heading structure, alternative text for informative artwork, decorative image handling and accessible labels for any gallery interactions. Ensure the photography and collaboration credits remain visible or exposed in the same intended context.
- Keep JavaScript limited to the required interactions, such as animation visibility or an existing image viewer if one is identified during discovery.

### Home page

- Render the gallery using the ordered data array and reusable gallery component.
- Reproduce the original arrangement and image crops at desktop sizes. Use CSS Grid and responsive CSS to control the number of columns, gaps and widths. Choose rows or a masonry-style presentation after confirming the reference's intended arrangement.
- Implement breakpoints based on the content and available width. Avoid unintended horizontal overflow, clipped navigation and unreadably small gallery items. Preserve a clear reading order in the DOM and keyboard interaction order where links exist.
- Recreate any confirmed interactive behavior and ensure it works with keyboard, touch and pointer.
- Apply image and animation loading behavior from Phase 3 and ensure the first paint shows real artwork or an appropriate poster promptly, with no unnecessary full-page loading animation.

### About page

- Reproduce the original text, portrait, portrait credit and contact links.
- Build the intended desktop text/portrait arrangement and stack or adapt it appropriately on narrow screens. Ensure long text and addresses wrap cleanly.
- Preserve the original language and spelling. Use a valid mailto link for the existing email unless Miquel wants different contact behavior.

### Visual review

Compare side-by-side screenshots of both pages against the reference at each representative width. Validate typography, colors, image order, aspect ratio, cropping, spacing, animation timing, navigation and credits. Where the old builder's responsive layout malfunctioned, use the agreed intended behavior.

Review changes with Miquel, preferably on real phones and the desktop displays he uses. Resolve differences before treating the first version as ready for migration.

**Exit criteria:** Desktop and mobile versions have been reviewed by Miquel. The agreed original content, appearance and functionality are present and responsive design defects identified during discovery are resolved.

## 8. Phase 5 — SEO, caching and static hosting configuration

### Metadata and URL handling

- Create descriptive page titles and metadata based on the existing page content. Include canonical URLs, appropriate Open Graph metadata and approved representative artwork for social previews.
- Preserve the site's established preferred hostname and internal URLs. The planned canonical URLs are `https://www.miquelvila.cc/` and `https://www.miquelvila.cc/about/`, pending discovery. Configure one preferred hostname across Astro, sitemap, links and Cloudflare.
- Generate `sitemap-index.xml` using `@astrojs/sitemap`, add its link to the document head and reference it from `public/robots.txt`. Include only public, canonical content pages in the sitemap.
- Implement `src/pages/404.astro`. A missing URL should return HTTP 404 with that page and navigation back to the portfolio.
- Add confirmed legacy URL redirects in `public/_redirects`. For example, if `/1/` is the current home page URL alias, preserve external links using:

```text
/1 / 301
/1/ / 301
```

- Astro's directory output and Cloudflare's HTML handling produce `/about/` from `dist/about/index.html`. Test `/about`, `/about/`, and legacy paths on Wrangler and the deployed host to ensure the redirects terminate in the expected URL and status.

### Browser caching and headers

Cloudflare Static Assets supplies ETags and revalidation headers by default. Set an extended immutable cache lifetime for fingerprinted Astro assets only. For example, `public/_headers` may contain:

```text
/_astro/*
  Cache-Control: public, max-age=31536000, immutable
```

Keep HTML, mutable file names, `robots.txt` and sitemap documents revalidatable. If optimized videos or fonts are stored under stable public paths, use appropriate revalidation or versioned file names when changing content. Verify header behavior on actual responses, including media and HTML. Review basic response headers (e.g. `X-Content-Type-Options` and `Referrer-Policy`) in light of the site's verified needs.

### Wrangler configuration

Create a small version-controlled `wrangler.jsonc` at the repository root before connecting the GitHub project. Keep the compatibility date current at the time of implementation. Initially deploy to the Cloudflare-provided staging hostname, using a configuration such as:

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "miquelvila",
  "compatibility_date": "2026-12-19",
  "workers_dev": true,
  "assets": {
    "directory": "./dist",
    "html_handling": "auto-trailing-slash",
    "not_found_handling": "404-page",
  },
}
```

There is no `main` entry point because no runtime Worker script is needed. The Wrangler configuration explicitly defines the static asset directory, so no automatic framework detection or SSR setup is necessary.

Check the deployment behavior locally using the generated production output:

```sh
npm run check
npm run build
npx wrangler dev
```

Exercise Cloudflare-specific URL handling, custom 404 responses and cache headers in this preview in addition to `astro preview`. Test video range requests where appropriate after deployment.

References: [Cloudflare SSG routing](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/) · [Redirects](https://developers.cloudflare.com/workers/static-assets/redirects/) · [Headers](https://developers.cloudflare.com/workers/static-assets/headers/) · [Astro sitemap](https://docs.astro.build/en/guides/integrations-guide/sitemap/)

**Exit criteria:** The local production build generates the intended routes and optimized assets, metadata and canonical URLs. Cloudflare-specific routing and caching behavior have been checked locally.

## 9. Phase 6 — Connect GitHub and deploy the preview

Use Cloudflare's native Git integration for CI/CD. This is separate from changing where the custom domain points.

1. Ensure the reproducible build and initial Wrangler configuration are committed on `main`. Push only after the local checks pass. A minimal deployable scaffold can be merged first, followed by portfolio development in feature branches. During this process the production domain continues pointing to the existing builder.
2. In the intended Cloudflare account, create a Worker from the GitHub repository using **Workers & Pages → Create application → GitHub**.
3. Authorize the Cloudflare GitHub app for the intended repository. Confirm Miquel and Albert have the access needed for development and operation.
4. Use the same Worker name as the Wrangler configuration (`miquelvila`). Configure the following build settings:

   | Setting           | Value                                 |
   | ----------------- | ------------------------------------- |
   | Repository        | Existing miquelvila GitHub repository |
   | Production branch | `main`                                |
   | Root directory    | Repository root                       |
   | Build command     | `npm run check && npm run build`      |
   | Deploy command    | `npx wrangler deploy`                 |
   | Preview builds    | Enabled                               |
   | Preview command   | `npx wrangler preview`                |
   | Node/npm          | From `.nvmrc` and `packageManager`    |
   | Plan              | Workers Free                          |

5. Workers Builds installs dependencies automatically from the Git repository. Inspect the logs to confirm the pinned Node/npm versions, lockfile usage and installed Wrangler dependency. If the standard install does not provide the required reproducibility, configure `SKIP_DEPENDENCY_INSTALL=1` and use `npm ci && npm run check && npm run build` as the build command. Use one installation mechanism.
6. Deploy and open the assigned `*.workers.dev` URL. Use Cloudflare Access for reviewer-only environments, or configure a hostname-specific `X-Robots-Tag: noindex` if the staging URL must be publicly accessible for testing. Production pages should be indexable once the canonical custom domain is live.
7. Open a small feature-branch pull request. Confirm that Cloudflare posts a branch preview URL and that later pushes update the preview without affecting the active staging deployment. Review and merge the PR into `main`, then confirm the automatic production build publishes the merged commit at the staging hostname.
8. Complete the portfolio work in the staging deployment and obtain the design approval from Phase 4. Validate that the worker dashboard lists the intended git integration, deployment history and successful build results.

Cloudflare receives GitHub push notifications, runs the checks and build, and uploads `dist/` with Wrangler. Production deploys are triggered by pushes to `main`. Feature branches generate previews for design review and testing.

References: [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) · [GitHub integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/) · [Build settings](https://developers.cloudflare.com/workers/ci-cd/builds/configuration/) · [Preview builds](https://developers.cloudflare.com/workers/ci-cd/builds/build-branches/)

**Exit criteria:** The new site builds and serves from Cloudflare, a GitHub push updates the appropriate deployment, no other branches publish to production, and the original custom-domain website remains available.

## 10. Phase 7 — Acceptance testing and performance optimization

Test the deployed production build on the staging hostname. Use `astro preview` and Wrangler for diagnosis and compare network behavior against the actual Cloudflare deployment. Perform final smoke tests and a Lighthouse run again after enabling the custom domain.

### Test matrix

| Area                 | Verification                                                                                                                                                     |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Layout               | Both pages at 320, 375, 390, 768, 1024, 1440 and 1920 px, including breakpoint boundaries, orientation changes and long pages.                                   |
| Browsers             | Current Firefox, Chrome and Safari on desktop, plus Safari on iOS and Chrome on Android, using real devices where available.                                     |
| Gallery              | Image order, crops and quality, first viewport fully presented, credits, links, animations, loop timing, responsive variants, no unintended overflow.            |
| Accessibility        | Keyboard navigation, focus visibility, semantic headings, image alternatives, reduced-motion behavior, zoom and text resizing, sufficient contrast.              |
| Routing              | Home, About, legacy home links, both trailing-slash forms, missing page status, external links and HTTPS/canonical redirects.                                    |
| SEO                  | Correct titles, descriptions, canonicals, social metadata, sitemap, robots behavior, and no indexing of review-only deployments.                                 |
| Assets               | No failed requests, correct MIME types or media range responses as applicable, no unexpected runtime builder/CDN requests, correct dimensions and cache headers. |
| Build and deployment | `npm ci`, `npm run check`, `npm run format:check`, `npm run build`, branch preview, main deployment, and Cloudflare file count/build duration.                   |

Confirm that `dist/` contains only files intended for publication. The HTML should include discoverable responsive media elements and each route should remain functional without JavaScript except for interactions that demonstrably require it.

### Lighthouse and Core Web Vitals

Use identical lab conditions to the baseline where possible. Run three cold-load Lighthouse audits for the home page and About page on mobile and desktop, and record medians, outliers, the LCP element and detected opportunities. Prioritize the mobile home page due to its image grid and animations.

| Metric                          | Proposed target                                                      |
| ------------------------------- | -------------------------------------------------------------------- |
| Lighthouse Performance          | At least 95 on mobile and desktop, with 100 as an aspirational score |
| Lighthouse Accessibility        | 100                                                                  |
| Lighthouse Best Practices       | 100                                                                  |
| Lighthouse SEO                  | 100                                                                  |
| Largest Contentful Paint (LCP)  | ≤ 2.5 seconds                                                        |
| Cumulative Layout Shift (CLS)   | ≤ 0.1, with near-zero preferred                                      |
| Interaction to Next Paint (INP) | ≤ 200 ms when sufficient real-user data is available                 |
| Total Blocking Time (lab proxy) | ≤ 200 ms, preferably close to zero                                   |

The Core Web Vitals thresholds apply to real-user measurements at the 75th percentile. Lighthouse is a lab test and does not directly measure real-user INP. A small portfolio may initially have insufficient field data, so use lab results and real-device interaction checks to establish readiness.

Start with a working budget of approximately 1 MB or less for the critical mobile first-viewport transfer (HTML, CSS, font data, visible images and poster frames), then refine it against the actual gallery, connection and visual-quality requirements. Record actual transfer size before changing artwork quality. The site should ideally require zero runtime JavaScript outside small interactions or motion management. Treat these numbers as optimization goals that can be adjusted with Miquel's agreement if a particular work requires higher fidelity.

### Optimization procedure

- Inspect the network waterfall and page screenshots during the initial load. Identify requests blocking the first visible artwork and whether Lazy Loading or priority hints delay the LCP item.
- Check the selected image variant and its transfer size for several gallery items at multiple viewport widths and device pixel ratios. Compare the rendered slot width against the `sizes` attribute and intrinsic dimensions. Avoid loading unnecessarily large sources.
- Confirm off-screen images and videos are deferred sufficiently. Check CPU usage and animation decoding on mobile, and evaluate whether starting multiple animations immediately competes with the first viewport.
- Measure the effects of compressed media, font preload choices, CSS inlining, caching and JavaScript changes individually. Preserve approved artwork detail and intended motion.
- Record before/after performance results using the same methodology. Use PageSpeed Insights and Search Console after launch if field data becomes available.

References: [Core Web Vitals](https://web.dev/articles/vitals) · [LCP optimization](https://web.dev/articles/optimize-lcp)

**Exit criteria:** The website has been approved visually and functionally, measured scores meet the agreed targets or any deviations have been reviewed with Miquel, and all required deployment checks pass. Record the approved Git commit and Cloudflare deployment version before domain migration.

## 11. Phase 8 — Domain and production cutover

Schedule this phase after the preview has been accepted. Keep the current hosting service available until the new deployment and DNS changes are verified. No registrar transfer is needed to use Cloudflare DNS.

### Prepare Cloudflare DNS, if necessary

- If the domain already has an active Cloudflare zone in the intended account, inspect that configuration and proceed to attaching the Worker after validation.
- Otherwise, add `miquelvila.cc` as a Cloudflare zone and use the Free plan. Export or otherwise record every existing DNS record and nameserver. Compare Cloudflare's imported records with the authoritative zone export, including A/AAAA/CNAME, MX, TXT/SPF/DKIM/DMARC, CAA, verification records and any unrelated subdomains. Keep mail-related records DNS-only where required.
- Preserve the current builder's web records and its required proxy/TLS settings at first. If the registrar currently has a DNSSEC DS record, follow the Cloudflare DNSSEC migration procedure. For the standard transition remove the old DS at the registrar, wait for the full old DS TTL to expire and verify externally before changing nameservers. Use multi-signer migration if supported and chosen. Once the new zone is stable, enable DNSSEC and publish Cloudflare's new DS record.
- Replace the authoritative nameservers at the registrar with the assigned Cloudflare nameservers. Wait for the zone to become active and verify the original website and unrelated DNS-dependent services still work. This separates the change of DNS provider from the change of website host.

Example read-only verification commands:

```sh
dig NS miquelvila.cc
dig DS miquelvila.cc
dig A miquelvila.cc
dig CNAME www.miquelvila.cc
dig MX miquelvila.cc
curl -IL https://www.miquelvila.cc/
```

### Switch the website to Workers Static Assets

1. Confirm the final canonical hostname and approved redirect rules. Record the old builder's web DNS configuration so it can be restored.
2. Connect the approved Worker to the custom hostname(s). Prefer recording the custom domains in `wrangler.jsonc` as the configuration source of truth. If the proposed `www` hostname is confirmed, the final configuration will include the following routes (in addition to the earlier `assets` and compatibility settings):

   ```jsonc
   "workers_dev": false,
   "routes": [
     { "pattern": "www.miquelvila.cc", "custom_domain": true },
     { "pattern": "miquelvila.cc", "custom_domain": true }
   ]
   ```

   Either hostname can be bound to the same static deployment, and a Cloudflare Single Redirect rule should direct the non-canonical hostname to the canonical hostname with the path and query preserved. Configure the rule carefully to avoid redirect loops. Retain protected branch previews in Cloudflare as needed.

3. Check for conflicts with the existing DNS record (Cloudflare rejects a Custom Domain on a hostname with an existing incompatible CNAME). Replace only the old website records required for the chosen cutover, keeping their recorded values available. Confirm that the Cloudflare build API token has the necessary domain permissions for a Wrangler-managed cutover. Apply the route configuration with the approved deployment during the agreed cutover window. Cloudflare provisions the required DNS records and edge TLS certificates. Verify the certificates are active for both hostnames.
4. Test the alternate hostname redirect temporarily before selecting a permanent redirect status (301 or 308). Require HTTPS and confirm path/query preservation. Redirect old paths through the committed `_redirects` file.
5. Ensure the canonical custom domain no longer has preview-only access restrictions or `noindex` headers. Confirm that the Workers-provided staging hostname is disabled or restricted to avoid a second public copy of the site. Ensure preview URLs still work under the intended review access.
6. Verify from a clean browser and another network if possible. Check both HTTPS hostnames, both HTTP hostnames, navigation, `/about/`, the legacy `/1/` alias, a missing path, asset responses, sitemap, robot directives, certificates and contact links. Repeat the mobile Lighthouse audit on the production URL. Verify unrelated DNS services if present.
7. Monitor the site and deployment logs over the following 24–72 hours, checking errors and availability from more than one network. Keep the old builder active until Miquel confirms that DNS, page delivery and all dependent services are stable.

References: [Set up a Cloudflare zone](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/) · [DNSSEC migration](https://developers.cloudflare.com/dns/dnssec/) · [Workers Custom Domains](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/) · [Wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/) · [Cloudflare redirects](https://developers.cloudflare.com/rules/url-forwarding/single-redirects/settings/)

### Rollback

| Situation                               | Recovery procedure                                                                                                                                                                                                                                                                                 |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| New Cloudflare build fails              | Inspect build logs and fix the source in a branch. The current successful deployment continues serving.                                                                                                                                                                                            |
| Application regression after deployment | Roll back to a known-good Worker version in Cloudflare's Deployments view. Then revert or correct the relevant Git commit so the next automatic deployment matches the intended state.                                                                                                             |
| Custom-domain cutover fails             | Detach the Worker custom domains or revert the route configuration and suspend further conflicting deployments. Restore the recorded builder A/AAAA/CNAME records and prior redirect/proxy settings in the active DNS zone, then verify HTTPS on the original site. Keep unrelated records intact. |
| Nameserver or DNSSEC failure            | Resolve the zone or registrar error using the recorded configuration and Cloudflare's migration instructions. If restoring the previous nameservers is necessary, coordinate DNSSEC DS values and TTLs so they match the restored authoritative provider.                                          |

A previous Worker version supports rollback for later site deployments. For the first migration, the existing website and saved DNS configuration provide the fallback. Record the previous working configuration, rollback instructions and owner access before touching DNS.

Reference: [Cloudflare version rollbacks](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/)

**Exit criteria:** The public domain and both pages resolve and serve the approved Cloudflare deployment over HTTPS. Legacy paths redirect correctly, unrelated services remain functional, production SEO metadata is correct, and the original-host fallback has been retained through the agreed observation period.

## 12. Phase 9 — Documentation and handover

Update the repository README with the following information:

- How both collaborators install Node/npm, open the repository, run `npm ci` and start Astro locally.
- How to add, replace or reorder a home page image, including source asset exports, crops, alternative text, credits and animation encoding conventions.
- How to run format, type and build checks before committing.
- How to use feature branches and GitHub pull requests to share Cloudflare preview URLs with Miquel, then merge into `main` to publish.
- Where the Cloudflare Worker, build and domain settings are maintained, including the repository configuration files and the dashboard settings.
- How to find active deployment versions, diagnose a failed build or roll back a release, and where the original design masters and hosting configuration backup are stored.

Record the final accepted baseline and production performance results. If Search Console is already configured, retain verification and submit/check the updated sitemap. If it is not configured, consider connecting it after launch to track indexing and field performance.

When both collaborators agree that the migration is stable and all necessary assets/settings have been backed up, Miquel can retire the previous website builder service according to its cancellation terms.

**Exit criteria:** Miquel and Albert can build, review, update and publish the site independently within the agreed workflow. The new website is the sole public portfolio and its deployment settings and rollback procedure are documented.

## 13. Subsequent releases

### Individual project pages

When the seven or eight projects are ready, add a build-time Astro content collection with one entry per project. Define a typed schema with slug, project title, year (if relevant), description, cover image, gallery, credits and ordering metadata. Markdown or structured data is sufficient for the expected amount of content.

Create `/projects/[slug]/` using `getStaticPaths()` and a shared `ProjectLayout.astro`, with support for individual art direction where needed. Gallery items on the home page can become accessible links to the corresponding project once those pages are published. Reuse Astro's image pipeline and include the new pages in the sitemap. Test each page's media performance independently.

Reference: [Astro content collections](https://docs.astro.build/en/guides/content-collections/)

### Contact form

Choose the form requirements with Miquel (recipient, fields, spam protection, privacy, success/error states) before implementing it. A native HTML form can submit to an external managed form service, or to a dedicated Cloudflare Worker endpoint using server-side validation, rate limits/Turnstile verification and an email delivery service.

Both options preserve the static frontend. If the Cloudflare option is chosen, scope runtime code to the contact submission path, keep secrets in the provider's secret management facilities and retain direct static asset delivery for gallery and page requests. A database is only necessary if the form's requirements justify persistent storage. Evaluate ongoing pricing and personal-data handling at that time.

### Independent content editing

Initially, source-controlled gallery data and assets are sufficient for the size of the site. If Miquel later needs to publish without using Git, evaluate a CMS with preview support, structured content and exportable assets, while retaining static generation and deploy-on-change behavior.

## 14. Indicative work sequence and effort

The estimate assumes that source artwork and font files are available, the layout is confirmed early, and there is no complex undocumented gallery interaction. Elapsed time can exceed hands-on development time due to design review and DNS propagation.

| Phase                         |       Estimate | Milestone                                                            |
| ----------------------------- | -------------: | -------------------------------------------------------------------- |
| 1. Discovery and reference    |          3–5 h | Content/visual reference and DNS inventory agreed                    |
| 2. Astro environment          |          1–2 h | Reproducible development and build workflow                          |
| 3. Architecture and media     |          4–8 h | Source images, animation encodes, data and components ready          |
| 4. Visual rebuild             |          5–9 h | Both responsive pages approved                                       |
| 5. Static configuration       |          2–3 h | Metadata, routes, 404, headers and Wrangler validated                |
| 6. GitHub and Cloudflare      |          1–3 h | Automatic deployment and previews proven                             |
| 7. Performance and acceptance |          3–6 h | Tested and approved production release                               |
| 8. Domain cutover             | 1–3 h hands-on | Production domain validated, allowing time for DNS/cache propagation |
| 9. Handover                   |          1–2 h | README and release/rollback documentation complete                   |
| **Total**                     |    **21–41 h** |                                                                      |

Individual future project pages, the contact form and CMS are outside this migration estimate.

## 15. Final acceptance checklist

- [ ] Both original pages are implemented in Astro and pass visual review with Miquel.
- [ ] Gallery content, motion, portrait and credits match the approved reference.
- [ ] Responsive layouts work on the agreed mobile, tablet and desktop sizes and browsers.
- [ ] Source assets required to rebuild the site are available and documented.
- [ ] Responsive image variants, loading priorities, animations and fonts have been measured and optimized.
- [ ] Lighthouse and functional tests have been completed with results recorded.
- [ ] Metadata, sitemap, `robots.txt`, canonical URLs, legacy redirects and HTTP 404 are correct.
- [ ] The site builds from a fresh clone using the committed lockfile and documented Node/npm versions.
- [ ] Cloudflare serves only the generated static site assets on the Free plan.
- [ ] GitHub pushes to `main` automatically deploy production, and branch previews allow review without changing the public website.
- [ ] HTTPS and canonical redirects work, and domain DNS and any unrelated services have been checked.
- [ ] The previous hosting configuration has been backed up, production rollback is documented, and old hosting is retained until the migration is stable.
- [ ] The README describes ongoing development, asset updates and deployment.
- [ ] Miquel has approved the production website and handover is complete.
