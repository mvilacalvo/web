# Phase 0 report: discovery and inputs

- **Date:** 2026-12-19
- **Author:** Claude, for Albert
- **Scope:** Phase 0 of `2026-12-19-Astro-Cloudflare-migration.md`. Nothing has been built yet.

## 1. Summary

- **The new grid has 44 tiles (11 rows of 4), and every one has a source file.** Of the 48 live tiles, 44 match a file in `../assets/` (two of them added by Miquel on 2026-12-19, only in `Images/`), and Miquel dropped the other 4. Tile 13 will use the archive's 4-panel Peace file instead of the live 9-panel version.
- **4 animations** carry over (Liceu, Picasso Convida, Lavs Festival, Teach younger people). The Honeymoon and DJs del Clap GIFs are dropped. The two Boboli MP4s are not on the current site.
- **Font:** the live site uses a custom upload called "Scenery" (regular and italic). The only files in the archive are trial versions (`for-sceneryunlicensedtrial-*.otf`). For now the site uses these trial files, by Albert's decision (2026-12-19); licensed fonts will replace them later.
- **Lighthouse baseline (one run each):** home 65 mobile / 74 desktop, About 64 / 82. Mobile LCP is 23.4 s on the home page, and it transfers about 18 MB.
- **DNS:** registered at Namecheap (expires 2027-09-03), Namecheap BasicDNS, **no DNSSEC**. Namecheap email forwarding is set up on the domain, which needs attention when the nameservers move.

## 2. Home page tile inventory

Order is left to right, top to bottom, as on the live site at 1280px. "Source" is the file in `../assets/MaterialAlta/` (the `miquelvila-` prefix is omitted). "Live size" is the full-size image Readymag stores; most are only 500 to 800px wide.

|   # | Row | Source                                                         | Type          | Live size | Notes                                                                                                                 |
| --: | --: | -------------------------------------------------------------- | ------------- | --------- | --------------------------------------------------------------------------------------------------------------------- |
|   1 |   1 | `catalina-vinyl-cover.jpg`                                     | still         | 750×744   |                                                                                                                       |
|   2 |   1 | `editorial-etica-despiadado.jpg`                               | still         | 800×1229  |                                                                                                                       |
|   3 |   1 | `branding-liceu.gif`                                           | **animation** | 1684×2382 | Above the fold; same file as the live GIF                                                                             |
|   4 |   1 | `packaging-veraguas.png` (in `Images/` only)                   | still         | 500×673   | Added by Miquel on 2026-12-19; transparent rounded corners                                                            |
|   5 |   2 | `lettering-poster-modernobscuremusic.jpg`                      | still         | 500×706   |                                                                                                                       |
|   6 |   2 | `branding-museupicasso-picassoconvida.gif`                     | **animation** | 1415×2000 |                                                                                                                       |
|   7 |   2 | `lettering-stanga3.jpg`                                        | still         | 500×317   |                                                                                                                       |
|   8 |   2 | `branding-casabatllo-sonar.jpg`                                | still         | 500×707   | Teal version; `sonar2` (red) is unused                                                                                |
|   9 |   3 | `editorial-mortals.jpg`                                        | still         | 500×333   | Cropped on the live site; show uncropped                                                                              |
|  10 |   3 | `editorial-aprende-tu-rabia.jpg`                               | still         | 800×1210  |                                                                                                                       |
|  11 |   3 | `lettering-poster-taller57-sentir.jpg`                         | still         | 500×500   | Chosen by Albert (2026-12-19); show uncropped                                                                         |
|  12 |   3 | `lettering-teachpeople.gif`                                    | **animation** | 1319×1920 |                                                                                                                       |
|  13 |   4 | `lettering-poster-peace.jpg` (4-panel version)                 | still         | 500×625   | Live tile has 9 panels; use the 4-panel archive file (Albert, 2026-12-19)                                             |
|  14 |   4 | `branding-macot.jpg`                                           | still         | 500×334   |                                                                                                                       |
|  15 |   4 | `branding-macot2.jpg`                                          | still         | 500×657   |                                                                                                                       |
|  16 |   4 | `lettering-poster-primavera.jpg`                               | still         | 500×500   |                                                                                                                       |
|  17 |   5 | `lettering-burriac2.jpg` (probable) or `lettering-burriac.jpg` | still         | 800×975   | Aspect ratio favours `burriac2`                                                                                       |
|  18 |   5 | `editorial-reivsta-racisme.jpg`                                | still         | 1737×2500 |                                                                                                                       |
|  19 |   5 | `kanpai-casette.jpg`                                           | still         | 500×496   |                                                                                                                       |
|  20 |   5 | `lettering-poster-moremoney.jpg`                               | still         | 500×667   |                                                                                                                       |
|  21 |   6 | `catalina-lavs-festival.mp4`                                   | **animation** | 1982×2304 | Use the MP4 (smaller when encoded for the web, see question 4); it has a different shape and motion from the live GIF |
|  22 |   6 | `packaging-veraguas2.jpg` (in `Images/` only)                  | still         | 1500×2000 | Added by Miquel on 2026-12-19                                                                                         |
|  23 |   6 | `object-hand-tufted-miedos.jpg`                                | still         | 500×625   |                                                                                                                       |
|  24 |   6 | **dropped**                                                    | animation     | 1290×950  | "Honeymoon Updates vol. 3" GIF. Miquel: not carried over                                                              |
|  25 |   7 | `catalina-kanpati-vinyl-back.jpg`                              | still         | 500×500   |                                                                                                                       |
|  26 |   7 | `lettering-lejos.jpg` (probable)                               | still         | 800×615   | The live crop is landscape; the source is square. Show uncropped                                                      |
|  27 |   7 | `lettering-tired.png`                                          | still         | 800×1154  |                                                                                                                       |
|  28 |   7 | `lettering-love.jpg`                                           | still         | 500×625   |                                                                                                                       |
|  29 |   8 | `lettering-stanga2.png`                                        | still         | 1080×1350 |                                                                                                                       |
|  30 |   8 | `lettering-stanga1.png`                                        | still         | 1080×1350 |                                                                                                                       |
|  31 |   8 | `branding-argentona-paretperpintar.jpg`                        | still         | 1579×1902 |                                                                                                                       |
|  32 |   8 | `lettering-volver.jpg`                                         | still         | 1021×1272 |                                                                                                                       |
|  33 |   9 | `catalina-kanpai-vinylcover.jpg`                               | still         | 2100×2100 |                                                                                                                       |
|  34 |   9 | `poster-tienda-campana.png`                                    | still         | 770×1098  | Transparent PNG (black ink); needs a white background. My first pass missed it                                        |
|  35 |   9 | `lettering-poster-peace1.jpg`                                  | still         | 800×1139  |                                                                                                                       |
|  36 |   9 | `lettering-poster-peace3.jpg`                                  | still         | 800×1136  |                                                                                                                       |
|  37 |  10 | `catalina-tshirt.jpg`                                          | still         | 500×455   | Live crop differs from the source; show uncropped                                                                     |
|  38 |  10 | `branding-fmargentona-argentona.webp`                          | still         | 800×1067  |                                                                                                                       |
|  39 |  10 | `lalola-exposicio.jpg`                                         | still         | 750×1014  |                                                                                                                       |
|  40 |  10 | `editorial-taurus-tensionysentido3.jpg`                        | still         | 1000×1000 | `tensionysentido` and `tensionysentido2` are unused                                                                   |
|  41 |  11 | `editorial-debate-fundeu-1001cosassobreespanol.jpg`            | still         | 500×500   | Shown on a light grey square; show uncropped                                                                          |
|  42 |  11 | `illustracio-plantes.png`                                      | still         | 800×1099  |                                                                                                                       |
|  43 |  11 | `musiccover-margarida.jpg`                                     | still         | 500×500   |                                                                                                                       |
|  44 |  11 | `lettering-irati.png`                                          | still         | 800×1213  | The PNG is transparent (black ink); needs a white background                                                          |
|  45 |  12 | **dropped**                                                    | still         | 500×333   | Red room with lamps. Miquel: not carried over                                                                         |
|  46 |  12 | **dropped**                                                    | animation     | 1241×1754 | "Final curs DJs del Clap" GIF. Miquel: not carried over                                                               |
|  47 |  12 | **dropped**                                                    | still         | 800×800   | "3WA Oporto". Miquel: not carried over                                                                                |
|  48 |  12 | `lettering-sketchbook-jazz.webp`                               | still         | 833×750   |                                                                                                                       |

**In the archive but not on the site (14 files):** `branding-casabatllo-sonar2.jpg`, `branding-iac-sindicat.jpg`, `branding-soonointokyo.jpg`, `catalina-lavs-festival.gif` (replaced by the MP4), `editorial-conecta-vivirdosveces.png`, `editorial-quimbumbia.png`, `editorial-taurus-tensionysentido.jpg`, `editorial-taurus-tensionysentido2.jpg`, `lettering-boboli-squish+.mp4`, `lettering-boboli1.mp4`, `lettering-poster-peace2.jpg`, `lettering-vinyl-conwaythemachine-bennythebutcher.jpg`, one of the two Burriac files and `Taller57_Sentir1.jpg`. None of these are used (Albert, 2026-12-19).

**Source folder:** Miquel's two new files are only in `Images/`, so `Images/` and `MaterialAlta/` are no longer identical. Use `Images/` as the working source from now on (or copy the two files into `MaterialAlta/`).

A contact sheet of all 56 archive files is in `asset-contact-sheet.jpg`, next to this report.

## 3. Layout and design tokens (from Readymag's page data)

| Item                         | Value                                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------------ |
| Desktop design width         | 1161px, scaled by Readymag to the window width                                                   |
| Phone layout                 | A separate 320px layout exists in Readymag, but it renders broken at 390px                       |
| Home page height (desktop)   | 5091px                                                                                           |
| Grid                         | 4 columns, about 275px tiles, about 10px gaps, 15px side margin at 1280px; small rounded corners |
| Header                       | "Miquel Vila" (left, links home) and "About" (right), fixed to the top corners                   |
| Text style "Scenery Big"     | 33px / 38px line height, letter-spacing −0.2px, black (header, bio, About headings)              |
| Text style "Scenery text"    | 17px / 23px, black (About lists; titles in italic)                                               |
| Text style "Scenery Caption" | 12px / 15px, #BCBCBC (portrait credit)                                                           |
| Background                   | White                                                                                            |
| Text selection               | Red text on yellow (a custom `p::selection` rule)                                                |

## 4. About page content

Transcribed from the live page. Titles in the lists are italic on the site, shown here in italics.

> Miquel Vila is a Barcelona graphic designer and art director. His type-based practice revolves around brand identities, editorial and type design.
>
> He combines intuition and expression to deliver new and unexpected solutions for the contemporary graphic media.

- **Instagram:** https://www.instagram.com/miquelvila_/ (linked)
- **Email:** mvilacalvo@gmail.com (shown as text on the live site; the new site makes it a `mailto:` link)
- **Portrait credit:** "Portrait by Nia Delfau" (matches `../assets/Portrait/miquelvila-portrait-niadelfau.jpg`, 2259×3012)

**Exhibitions**

- _Group show_, Festival Artístic del Barri Antic (Manresa), 2022
- _Tallers Oberts BCN_, Taller 57, 2021
- _Mastering Type Exhibition_, Staatliche Museen zu Berlin (Berlin), 2020
- _Live Calligraphy for Montblanc_, Montblanc, 2020
- _Alfabetos Mágicos, cien años con Hermann & Gudrun Zapf_, EASD La Llotja, 2020

**Book featurings**

- _The book_, Good Type, 2022
- _Numerografía_, Yorokobu Magazine, 2018
- _The Book — 3_, Typism, 2016
- _The Book — 2_, Typism, 2015

**Workshops**

- _Lettering for Kids_, Centre d'Art La Panera, 2025
- _The Poster Design_, EINA School of Design, 2022

**Worked for**

- Nike, Ajuntament de Barcelona, Fútbol Club Barcelona, TOUS, Fundació Miró, Museu Picasso, Fundació Suñol, Centre d'Art La Panera, Planeta Editorial, Penguin Random House
- "During 2025 Miquel Vila was the _Type Designer in Residence_ at Centre d'Art La Panera"

## 5. Metadata and URLs

| Item             | Home                                                                                                                                                 | About                            |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Title            | Miquel Vila                                                                                                                                          | Miquel Vila — About              |
| Canonical        | https://www.miquelvila.cc/                                                                                                                           | https://www.miquelvila.cc/about/ |
| Other URLs       | `/1/`                                                                                                                                                | `/p31102495/` (used as `og:url`) |
| Description      | "Miquel Vila is a Barcelona graphic designer and art director. His type-based practice revolves around brand identities, editorial and type design." | same                             |
| OG image         | Readymag page screenshot                                                                                                                             | Readymag page screenshot         |
| `lang` attribute | missing                                                                                                                                              | missing                          |
| Image alt text   | missing on all images                                                                                                                                | missing                          |

Readymag's stored page screenshots can serve as visual references: [home desktop](https://c-p.rmcdn.net/6a71c98c5166f10fab50bdae/6485832/Screenshot-0fd4e153-061c-4ba2-af99-bc6da78837c5_readyscr.jpg), [home phone](https://c-p.rmcdn.net/6a71c98c5166f10fab50bdae/6485832/Screenshot-5b4afcaf-52da-4d38-b01e-48ae886a566a.jpg), [About desktop](https://c-p.rmcdn.net/6a71c98c5166f10fab50bdae/6485832/Screenshot-426ca295-1c29-48ed-b9ea-eeb5af80f8f9_readyscr.jpg), [About tablet](https://c-p.rmcdn.net/6a71c98c5166f10fab50bdae/6485832/Screenshot-2382773f-770a-47da-8450-31db6819bddf.jpg), [About phone](https://c-p.rmcdn.net/6a71c98c5166f10fab50bdae/6485832/Screenshot-287b0e3a-0964-409d-8400-0674d4121e02.jpg). Download them before Readymag is cancelled.

### Local reference captures (2026-12-19)

Full-page captures of the live site, taken in the built-in browser and stitched from scrolled slices, are in `reference/`:

| Page  | 390px (phone)   | 768px           | 1280px           | 1920px           |
| ----- | --------------- | --------------- | ---------------- | ---------------- |
| Home  | `home-390.jpg`  | `home-768.jpg`  | `home-1280.jpg`  | `home-1920.jpg`  |
| About | `about-390.jpg` | `about-768.jpg` | `about-1280.jpg` | `about-1920.jpg` |

- The 1920px captures are a 1920px-wide layout saved at 1512px wide, because the browser pane is narrower than 1920px. Everything else is saved at its CSS width.
- GIF tiles appear on whichever frame was showing when the slice was taken.
- **The phone About page (`about-390.jpg`) has older content than the desktop one.** The bio reads "His type-based practice… Combines intuition…", and the "Worked for" list leaves out Museu Picasso, Fundació Suñol and Centre d'Art La Panera and writes "Futbol" without the accent. The new site should use the desktop text in section 4.

Recordings of the four animations that carry over are in `reference/animations/`: `live-liceu.mp4`, `live-picasso.mp4`, `live-teach.mp4`, `live-lavs.mp4`, and all four in a row in `live-all-animations.mp4`. Each clip is made from timed captures of the tile on the live site (about 3 frames a second for Liceu and Picasso, about 6 to 7 for Teach and Lavs), looped three times. They show the content and order of the frames. They are not frame-accurate, so for timing go by the archive GIFs:

| Animation            | Frames | Timing in the archive GIF                                             |
| -------------------- | ------ | --------------------------------------------------------------------- |
| Liceu                | 4      | 1 s each, 4 s loop                                                    |
| Picasso Convida      | 3      | 1 s each, 3 s loop                                                    |
| Teach younger people | 4      | 0.1 s each, 0.4 s loop (too fast for the captures, which skip frames) |
| Lavs Festival (GIF)  | 4      | 1.3 s loop with frames of 0.1 s and 1 s                               |

## 6. Lighthouse baseline (Readymag)

Measured with PageSpeed Insights (Lighthouse 13.8.0) on 2026-12-19 at about 13:50 CET. One run per page and device, not three: the PageSpeed API had no quota without a key, so these come from the web interface. Mobile is an emulated Moto G Power on slow 4G.

| Page  | Device  | Perf. | Access. | Best pr. | SEO |   FCP |    LCP |    TBT | CLS | Speed Index |
| ----- | ------- | ----: | ------: | -------: | --: | ----: | -----: | -----: | --: | ----------: |
| Home  | Mobile  |    65 |      85 |      100 |  92 | 1.7 s | 23.4 s |  60 ms |   0 |      12.2 s |
| Home  | Desktop |    74 |      85 |      100 |  92 | 0.5 s |  3.6 s |  10 ms |   0 |       2.8 s |
| About | Mobile  |    64 |      82 |      100 |  85 | 1.7 s | 12.5 s | 240 ms |   0 |       6.6 s |
| About | Desktop |    82 |      82 |      100 |  85 | 0.5 s |  1.5 s | 240 ms |   0 |       2.2 s |

The home page on mobile transfers **18,111 KiB**. Lighthouse estimates 14,238 KiB of that could be saved with better images, plus 250 KiB of unused JavaScript. Accessibility loses points for missing `alt` attributes and the missing `lang` attribute.

## 7. DNS and domain

| Item                 | Current value                                                                                        |
| -------------------- | ---------------------------------------------------------------------------------------------------- |
| Registrar            | Namecheap (registered 2019-09-03, **expires 2027-09-03**, transfer lock on)                          |
| Nameservers          | `dns1.registrar-servers.com`, `dns2.registrar-servers.com` (Namecheap BasicDNS)                      |
| DNSSEC               | **Off** (no DS record; `delegationSigned: false`)                                                    |
| Apex `miquelvila.cc` | A `54.194.41.141` (Readymag)                                                                         |
| `www`                | CNAME `domains.readymag.com`                                                                         |
| MX                   | `eforward1–5.registrar-servers.com` (Namecheap email forwarding)                                     |
| TXT                  | `v=spf1 include:spf.efwd.registrar-servers.com ~all`, `rm_verify=6064a50409` (Readymag verification) |
| CAA                  | `issue "sectigo.com"`, `issue "letsencrypt.org"`                                                     |

What this means for Phase 5:

- **DNSSEC:** nothing to remove before the move. Turning it on in Cloudflare afterwards is optional.
- **Email forwarding:** the MX and SPF records belong to Namecheap's free forwarding. Namecheap's forwarding is tied to its own DNS, so it may stop working after the move. Miquel has no `@miquelvila.cc` address (confirmed 2026-12-19), so these records can be dropped at the move.
- **CAA:** Cloudflare adds the CAA records it needs automatically when a zone already has CAA records and uses Universal SSL, so the existing ones can stay.
- **`rm_verify` TXT:** only needed by Readymag. Remove it after Readymag is cancelled.
- **Renewal:** the domain renews in September 2027, so there's no time pressure.

## 8. Questions for Miquel

1. ~~Missing files.~~ Answered 2026-12-19: Miquel added the two Ver Aguas files and dropped tiles 24, 45, 46 and 47. Tile 13 (Peace) is a 9-panel version on the site; Albert chose the 4-panel archive file `lettering-poster-peace.jpg` instead (2026-12-19).
2. ~~Unused files.~~ Answered: archive files that aren't on the site are not used.
3. ~~Tile 11.~~ Answered: use `lettering-poster-taller57-sentir.jpg`.
4. ~~Animations.~~ Answered: use whichever Lavs Festival source performs better, and autoplay the animations. Encoded at 1100px wide (H.264, CRF 26), the MP4 source comes to about 104 KB and the GIF to about 136 KB, so tile 21 uses the MP4. It loops a 0.6-second clip and is a little wider than the live GIF (1982×2304 against 1652×2500). The archive MP4 has an audio track, which the encode drops. Autoplay keeps the reduced-motion and pause behaviour from the plan.
5. ~~Font.~~ Answered: use the trial "For Scenery" files for now; licensed files will replace them later.
6. ~~Crops.~~ Answered: show every image uncropped for now.
7. ~~Alt text.~~ Answered: write placeholder descriptions for now; Miquel will replace them later.
8. ~~Email.~~ Answered: there is no `@miquelvila.cc` address, and the About email becomes a `mailto:` link.
9. ~~Accounts.~~ Answered: Miquel will own the Cloudflare account, and Albert will help him change the nameservers at Namecheap.
10. ~~Readymag.~~ Answered: the renewal date doesn't matter; Readymag is cancelled once the migration is done.
11. ~~Language.~~ Answered: English only for now.

## 9. Phase 0 checklist status

- [x] Live site inventory: tiles, About content, metadata, URLs
- [x] Tiles matched to the archive (all 44 kept tiles; 4 dropped)
- [x] Lighthouse baseline (single run per page and device)
- [x] DNS, registrar and DNSSEC inventory
- [x] Reference screenshots saved locally (`reference/`, 390, 768, 1280 and 1920px, 2026-12-19)
- [x] Recordings of the animations (`reference/animations/`)
- [x] Question 1 answered (missing files)
- [x] Answers to the other questions in section 8 (2026-12-19)
- [ ] Web-licensed font files (deferred: trial files for now)
