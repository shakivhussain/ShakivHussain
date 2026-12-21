# Design Specification — Shakiv Husain GitHub Profile README

> **Phase 1 deliverable** — Audit & Design Specification based on the supplied Google Stitch source files located in `source/` (no `design-reference/` directory exists in this workspace).  
> **Scope:** Documentation only. `README.md` has **not** been modified in Phase 1.

---

## 1. Source Inventory & Discrepancies

| Path | Role | Status / Notes |
|---|---|---|
| `README.md` | Current live profile README (62 lines) | Audited — legacy emoji/shields.io/Vercel stats layout. |
| `source/final_readme_light_theme/code.html` | Stitch HTML/CSS + inline SVG reference (Light Theme, 755 lines) | Audited — primary light-mode token source. |
| `source/final_readme_dark_theme/code.html` | Stitch HTML/CSS + inline SVG reference (Dark Theme, 755 lines) | Audited — primary dark-mode token source. Diff vs. light file is CSS `:root` variables, `body` background, and one HTML comment. |
| `source/github_profile_readme.md_ready_to_paste.md` | Draft GitHub-ready Markdown template (208 lines) | Audited — contains placeholder URLs (`YOUR_*`) and references 7 uncreated SVGs under `./assets/`. |
| `Resource/banner.png` | Legacy raster banner (`13616 × 5440` RGBA PNG, 451 KB disk / ~282.6 MB decoded) | Broken reference in `README.md` (`Shakiv_Hussain/blob/master/Resource/banner.png` — wrong repo name and branch). Oversized for web/memory; replace with vector hero SVG. |
| `Resource/anotherimg.png` | Legacy raster graphic (`960 × 540` RGB PNG, 46 KB) | Generic `"Developer."` laptop graphic; unused in `README.md` and superseded by Stitch design. |
| `assets/` | Target local asset folder | Exists, currently **empty**. |
| `design-reference/` | Mentioned in brief | **Does not exist** — Stitch files live in `source/`. No exported Stitch PNG/JPEG screenshots are present in the repo. |

---

## 2. Audit of Existing `README.md`

### Key Issues Identified
1. **Positioning mismatch:** Describes Shakiv as an "energetic and curiosity-driven Android Engineer" with basic Dagger 2 / MVVM / Retrofit / Firebase mentions — under-positions a **Senior Android Engineer (5+ years)** specializing in Jetpack Compose, Coroutines & Flow, Clean Architecture, MVI, offline-first systems, mobile system design, performance, and testing/CI-CD.
2. **Broken & unreliable external dependencies:**
   - Broken banner URL pointing to `github.com/shakivhussain/Shakiv_Hussain/blob/master/Resource/banner.png` (actual remote is `shakivhussain/ShakivHussain`, default branch `main`).
   - Animated GIF hosted on `user-images.githubusercontent.com` inside invalid `<h1>` + `<div style="width:100px;height:100px;">` (GitHub strips inline `style`).
   - Third-party dynamic widgets (`img.shields.io`, `github-readme-stats.vercel.app`, `github-readme-streak-stats.herokuapp.com`) — prone to downtime, rate-limiting, theme mismatches, and clutter.
   - External icon hotlinks (`raw.githubusercontent.com/github/explore/...`, `raw.githubusercontent.com/gilbarbara/logos/...`, `vectorlogo.zone`), plus one incorrect GitHub blob URL (`github.com/gilbarbara/logos/blob/master/logos/python.svg` — renders HTML, not an image).
3. **Copy, brand & accessibility defects:**
   - Inconsistent spelling: `"Shakiv Hussain!"` (double `s`) vs. `alt="Shakiv Husain"` (single `s`) and Stitch HTML `"Shakiv Husain"` (single `s`).
   - Duplicate/copy-pasted `alt` attributes (`alt="Android"` on Figma icon; `alt="C++"` on Git icon).
   - Missing `alt` attributes on language `<code><img>` icons.
   - Excessive emojis and casual bullet copy ("Talking about Personal Stuffs", "looking to opportunities", "hardening my android development").
   - Irrelevant/dated tech icons (C, C++, Python, Bash, Figma, GCP) dilute focus from Senior Android Engineering.
   - No links to portfolio projects (**SyncNote**, **Finora**), commercial work (**HiDubai**, **Hood**), resume, or structured contact bar.
4. **Verified links/info preserved from current `README.md`:**
   - LinkedIn: `https://www.linkedin.com/in/shakivhussain/`
   - GitHub: `https://www.github.com/shakivhussain` (remote: `git@github.com:shakivhussain/ShakivHussain.git`)
   - X/Twitter: `https://www.twitter.com/Shakiv_Husain` (present in current README, omitted in Stitch nav — optional)
   - Email: `shakibraza436@gmail.com`

---

## 3. Exact Design Tokens (Extracted from Stitch HTML)

### 3.1 Page-Level Color Palette (Light & Dark Themes)

| Token | Light Theme (`final_readme_light_theme`) | Dark Theme (`final_readme_dark_theme`) | Role |
|---|---|---|---|
| `body` background | `#f6f8fa` | `#010409` | Outer GitHub page frame |
| `--bg-canvas` | `#ffffff` | `#0d1117` | README article surface |
| `--bg-subtle` | `#f8fafc` | `#111827` | Card background (experience, spotlight, expertise, specs) |
| `--border-default` | `#d0d7de` | `#263142` | Outer container, cards, default status pill border |
| `--border-muted` | `#e2e8f0` | `#1e293b` | `nav-bar`, `h2`, and `footer-bar` hairline rules |
| `--text-primary` | `#0f172a` | `#f1f5f9` | Headings, card titles, strong copy, `code` text |
| `--text-secondary` | `#334155` | `#cbd5e1` | Body paragraphs, bullet lists, default pill text |
| `--text-muted` | `#64748b` | `#94a3b8` | Nav metadata, footer attribution |
| `--accent` | `#059669` | `#34d399` | Role labels, section tags, action links, hover links, `▪` prefix |
| `--accent-soft` | `#ecfdf5` | `rgba(52, 211, 153, 0.12)` | Mint status pill background |
| `--accent-border` | `#a7f3d0` | `rgba(52, 211, 153, 0.35)` | Mint status pill border |
| `--code-bg` | `#f1f5f9` | `rgba(148, 163, 184, 0.14)` | Inline `<code>` technology tag background |
| `--link-color` | `#0f172a` | `#f1f5f9` | Nav bar & footer link text |

### 3.2 Embedded SVG Internal Palette

In **both** Light and Dark Stitch HTML files, all embedded SVGs share the same high-contrast dark navy palette:

| Usage | Hex / Opacity | Applied Elements |
|---|---|---|
| Primary Canvas | `#07101F` | Hero Banner background, App Spotlight backdrop, Core Technologies container |
| Outer Container Stroke | `#182946` | Hero Banner & Core Technologies `1px` border |
| Elevated Card / Strip | `#0B1526` | Impact Metrics strip, phone device body, Core Technology tiles |
| Secondary Inset Fill | `#0E1B30` | App logo square badge (`HB`/`HD`/`SN`/`FN`), phone screen placeholder |
| Internal Divider / Tile Stroke | `#1A2B49` | Impact strip border & vertical dividers, Core Technology tile borders |
| Device / Badge Stroke | `#243B61` | Phone bezel (`1.5px`), `SN`/`FN` logo badge border |
| Speaker Slot | `#1E3254` | Phone earpiece notch |
| Concentric Rings (Hero) | `#10223D` (r=118), `#152C4E` (r=82), `#34D399` @ `0.3` (r=46) | Geometric right-side orbital motif centered at `(748, 116)` |
| Primary Accent | `#34D399` | Hero bar, orbital dot (r=5), subtitle, metric #1, action hints, stroke icons |
| In-Dev Pill Fill / Stroke | `#0B2E2B` / `#34D399` @ `0.45` | Finora `IN DEVELOPMENT` tag inside preview phone |
| SVG Text Primary | `#F8FAFC` | Hero name, metrics 2 & 3, phone titles, tile labels, `SN`/`FN` |
| SVG Text Secondary | `#94A3B8` | Hero tagline, metric sublabels, secondary icon strokes |
| SVG Text Muted | `#64748B` | Hero monospace metadata, `LOGO` micro-label, CI connector line |
| Brand Mark Accents | Kotlin: `#7F52FF`, `#C711E1` (`0.65`), `#34D399` (`0.85`); Compose: `#4285F4`, `#34D399`; Android: `#3DDC84` | Minimal geometric vector marks inside `Core Technologies` SVG |

> **Light-theme behavior note:** Stitch intentionally keeps the dark-navy SVG bands in Light Mode to anchor visual hierarchy. If desired in Phase 2, `<picture>` with `prefers-color-scheme: light` / `dark` can swap light-surface SVG variants, **however** preserving the dark-navy SVGs in both themes yields the closest fidelity to the supplied Stitch files.

### 3.3 Gradients & Backgrounds
- **None used.** Zero CSS gradients (`linear-gradient` / `radial-gradient`) and zero SVG `<defs>` gradients exist in either Stitch file.
- Visual depth comes strictly from layered flat surfaces, `1px` borders, concentric vector circles, and subtle alpha-opacity strokes/fills.

### 3.4 Typography & Font Weights

| Element | Font Stack | Size | Weight | Line Height / Tracking |
|---|---|---|---|---|
| Base `body` | `-apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans", Helvetica, Arial, sans-serif` | `15.5px` | `400` | `1.65` |
| Hero Name (SVG) | System sans | `42px` | `700` | `letter-spacing: -1` |
| Hero Role (SVG) | System sans | `18px` | `600` | `letter-spacing: 0.2` |
| Hero Tagline (SVG) | System sans | `14.5px` | `400` | — |
| Hero Meta (SVG) | `ui-monospace, SFMono-Regular, Menlo, monospace` | `11.5px` | `400` | — |
| Nav Links / Meta | System sans | `14px` / `13px` | `600` / `500` | — |
| Impact Value / Label (SVG) | System sans | `16px` / `12px` | `700` / `400` | — |
| Section `h2` | System sans | `18.5px` | `700` | `letter-spacing: -0.015em` |
| Section Tag (`.section-tag`) | Monospace | `11px` | `600` | Uppercase, `letter-spacing: 0.06em` |
| Summary Copy | System sans | `15.5px` | `400` (`strong`: `600`) | `1.7` |
| Experience Company / Role | System sans | `16.5px` / `12.5px` | `700` / `600` | — |
| Experience Bullets | System sans | `13.5px` | `400` | `1.6` |
| Spotlight Project Name | System sans | `19px` | `700` | `letter-spacing: -0.015em` |
| Status Pill | Monospace | `11px` | `600` | — |
| Action Link (`Google Play →`) | System sans | `13px` | `600` | `white-space: nowrap` |
| Spotlight Copy / Bullets | System sans | `14px` / `13.5px` | `400` | `1.6` / `1.55` |
| Inline `<code>` Tag | Monospace | `11.5px` | `400` | — |
| Core Tech Tile Label (SVG) | System sans | `13.5px` | `600` | — |
| Expertise Card Title | System sans | `13px` | `700` | Prefixed with emerald `▪ ` |
| Specialization Title / Desc | System sans | `14.5px` / `13.5px` | `700` / `400` | `line-height: 1.55` (desc) |
| Footer Bar | System sans | `13.5px` | `400` (links: `600`) | — |
| Spotlight SVG Micro-copy | Sans / Monospace | `10.5px` title, `11px` monogram, `7.5px` label, `6.5px` pill, `6px` `LOGO` | `600–700` | — |

### 3.5 Dimensions, Spacing, Borders & Corner Radii

| Component | Dimensions / Aspect | Padding / Margin | Border & Radius |
|---|---|---|---|
| `.readme-container` | `max-width: 896px` (inner `824px`) | `36px` desktop (`20px 16px` ≤640px) | `1px solid`, `radius: 8px` |
| Hero Banner SVG | `824 × 232` (`~3.55:1`) | Left accent bar at `(40, 44)`, `4 × 144`, `rx="2"`; text `x=64` | `1px` stroke `#182946`, `rx="8"` |
| Nav Bar | Full width (`824px`) | `padding: 16px 4px`, `margin: 8px 0 22px 0`, gap `12px`, link `mr: 20px` | Bottom `1px solid --border-muted` |
| Impact Metrics Strip SVG | `824 × 68` (`~12.1:1`) | 3 equal columns (dividers at `x=274`, `x=549`, `y=14..54`); text `x=28, 302, 577` | `1px` stroke `#1A2B49`, `rx="6"` |
| Section `h2` | Full width | `margin: 40px 0 16px 0`, `padding-bottom: 10px` | Bottom `1px solid --border-muted` |
| 2-Column Card Grid | `50%` / `50%` | `border-spacing: 14px`, cell `padding: 18px 20px` | `1px solid --border-default`, `rx: 8px` |
| Spotlight Horizontal Card | `34%` visual / `66%` text | `border-spacing: 0 18px`; left cell `12px`, right cell `20px 24px` | `1px solid --border-default`, outer `radius: 8px` |
| Spotlight Preview SVG | `256 × 188` (`~1.36:1`) | Logo badge `(14,14)` `42×42` `rx="10"`; phone `(74,12)` `114×164` `rx="14"`; screen `(82,29)` `98×138` `rx="6"` dashed `4 3` | Outer `rx="6"`; phone stroke `1.5px` `#243B61` |
| Status Pill | Auto | `padding: 2px 8px` | `1px solid`, `radius: 4px` |
| Inline `<code>` Tag | Auto | `padding: 2px 7px`, `margin: 0 5px 5px 0` | None, `radius: 4px` |
| Core Tech Grid SVG | `824 × 136` (`~6.06:1`) | 4×2 tiles (`186 × 46`, `rx="6"`), outer pad `16px`, col gap `16px`, row gap `12px` | `1px` stroke `#182946`, `rx="8"` |
| Footer Bar | Full width | `margin-top: 38px`, `padding-top: 18px`, gap `10px` | Top `1px solid --border-muted` |

### 3.6 Icon Styles & Visual Hierarchy
- **Iconography:** Single-weight (`1.5–2.2px` rounded-cap) minimal geometric SVG icons inside `Core Technologies` (`16–22px` footprint), monochrome emerald `#34D399` with selective official brand colors only for Kotlin, Jetpack Compose, and Android.
- **No emojis** anywhere in the Stitch layout.
- **Visual hierarchy (top-to-bottom):**
  1. Hero anchor (dark navy `#07101F`, bold `42px` name, emerald role & bar)
  2. Minimal utility navigation bar (clickable text links)
  3. Compact 3-column Impact Metrics strip (dark navy `#0B1526`)
  4. Concise Professional Summary prose
  5. 2-column Work Experience cards
  6. Commercial Production Applications (horizontal spotlight cards — `34%` visual / `66%` copy)
  7. Personal Engineering Projects (horizontal spotlight cards — visually distinguished from production apps)
  8. Core Technologies 4×2 vector icon grid (dark navy `#07101F` anchor)
  9. Categorized Technical Expertise (10 categories in 5×2 compact grid)
  10. Engineering Specializations (2×2 capability cards)
  11. Minimal Footer link bar

### 3.7 Responsive Layout Behavior (Stitch HTML vs. GitHub)
- Stitch HTML uses two breakpoints:
  - `≤ 680px`: `.grid-2col` and `.spotlight-row` table cells stack vertically (`display: block; width: 100%`) with adapted borders/corner radii.
  - `≤ 640px`: `.readme-container` padding tightens from `36px` to `20px 16px`.
- SVGs scale fluidly via `width="100%"` and explicit `viewBox`. Note that at `375px` mobile viewport width, `824px`-wide SVG text scales to `~45%` size (`11.5px` monospace → `~5.2px` effective px — small! Consider slightly larger/cleaner font sizes or responsive `<picture>` consideration when finalizing SVGs in Phase 2).

---

## 4. GitHub Rendering Limitations & Sanitizer Matrix

GitHub renders README files through a strict Markdown/HTML sanitizer (`html-pipeline` / `github/markup`):

| Feature Used in Stitch HTML | GitHub Support | Impact & Mitigation |
|---|---|---|
| `<style>`, CSS custom properties, `@media` queries | **Stripped** | Cannot ship custom theme stylesheets or mobile table stacking rules. |
| Inline `style="..."`, `class="..."`, `id="..."` | **Stripped** | All custom borders, padding, radii, colors, flex/grid, hover states, and emerald `▪` prefixes are stripped. |
| `<svg>` inline in Markdown | **Stripped** | Must save SVGs as local files (`./assets/*.svg`) and embed via `<img>` or `<picture>`. |
| `<script>`, `<iframe>`, external web fonts | **Stripped** | Not needed; Stitch uses system sans/monospace stacks natively available on GitHub. |
| `<p align="center">`, `<a href>`, `<strong>`, `<em>`, `<ul>`, `<li>`, `<code>`, `<br />`, `<hr>` | **Supported** | Core semantic Markdown/HTML building blocks work cleanly in Light & Dark themes. |
| HTML `<table>`, `<tr>`, `<td width="…" valign="…">` | **Supported (styled by GitHub)** | Renders columns side-by-side, **but** applies GitHub's native cell borders, padding, square corners, zebra striping (`tr:nth-child(2n)`), and horizontal overflow scroll on narrow mobile screens. |
| `<picture>` with `prefers-color-scheme` | **Supported** | Enables automatic Light/Dark asset swapping for local `.svg`/`.png` files without JS. |
| External `<svg>` loaded via `<img>` | **Supported (sandboxed)** | Crisp vector scaling, local storage, zero external uptime risk. GitHub prevents JS and external image/font fetches inside SVGs; text uses the viewer's OS fonts (add generous box slack). |
| Clickable image links (`<a href="..."><img ...></a>`) | **Supported** | Optional for app preview cards linking directly to Play Store / GitHub repos. |

---

## 5. Component-by-Component Reproduction Strategy

| # | Stitch Section | Reproduction Method | Light/Dark Behavior | Notes & Fidelity Strategy |
|---|---|---|---|---|
| 1 | **Hero Banner** | Local SVG `./assets/hero-banner.svg` (`824×232`) | Identical dark-navy `#07101F` (matches Stitch); optional `<picture>` light variant | Remove any unverified tagline claims; add meaningful `alt` text. |
| 2 | **Contact / Nav Bar** | Semantic HTML `<p align="center">` + bold `<a>` links separated by `&nbsp;·&nbsp;` | Native GitHub theme colors | Real links only (LinkedIn, Email, GitHub; Portfolio/Resume once provided). No fake `#` anchors. |
| 3 | **Impact Metrics Strip** | Local SVG `./assets/impact-strip.svg` (`824×68`) | Identical dark-navy `#0B1526` | **Verify `"1M+ Downloads"` before rendering**; keep text large enough for mobile legibility. |
| 4 | **Professional Summary** | Native Markdown `## Professional Summary` + concise prose | Native GitHub theme colors | Accessible, selectable, SEO-friendly; aligns with Senior Android Engineer positioning. |
| 5 | **Work Experience** | HTML `<table>` (`50%` / `50%`), `<strong>`, `<em>`, `<ul>` | Native GitHub theme colors | Clean 2-column desktop layout; concise bullets to limit horizontal mobile scroll. |
| 6 | **Production Applications** | Markdown `## Production Applications` + HTML `<table>` (`34%` visual / `66%` copy) + local SVGs `./assets/app-hidubai-business.svg` & `./assets/app-hood.svg` | Native table/text + dark-navy SVG card frames | Replace placeholders with real app logos/screenshots once supplied; include clickable Google Play links once confirmed; inline `<code>` tags for stack. |
| 7 | **Personal Engineering Projects** | Markdown `## Personal Engineering Projects` + HTML `<table>` (`34%` / `66%`) + local SVGs `./assets/app-syncnote.svg` & `./assets/app-finora.svg` | Native table/text + dark-navy SVG card frames | Strictly distinguish **Personal/Open-Source** from **Commercial**. Only list verified SyncNote & Finora features and real GitHub repo URLs. |
| 8 | **Core Technologies Grid** | Local SVG `./assets/core-technologies.svg` (`824×136`, 4×2 tiles) | Identical dark-navy `#07101F` | Zero third-party hotlinks; self-contained vector marks matching Stitch geometry & colors. Verify exact 8 tiles reflect confirmed stack. |
| 9 | **Technical Expertise (10 categories)** | HTML `<table>` (5 rows × 2 cols, `50%`/`50%`), `<strong>` + inline `<code>` pills | Native GitHub theme colors | GitHub renders `<code>` pills cleanly in both Light/Dark themes. Audit every skill tag against verified experience before shipping. |
| 10 | **Engineering Specializations** | HTML `<table>` (2 rows × 2 cols, `50%`/`50%`), `<strong>` + concise prose | Native GitHub theme colors | Crisp scannable 2×2 summary of architectural depth. |
| 11 | **Footer Bar** | Horizontal rule `---` + `<p align="center">` links | Native GitHub theme colors | Mirrors top nav links cleanly with zero clutter. |

> **Optional enhancement decision (Phase 2):** Right-aligned monospace section tags (`Commercial · Google Play`, `Open Source · Architecture`) and emerald status pills (`Production`, `In Development`) are lost in raw Markdown. Two options:
> - **Recommended (clean & accessible):** Use native `##` headings + italic/subdued context line (or `<code>` pills as in `source/github_profile_readme.md_ready_to_paste.md`). High accessibility, easy maintenance, native theme support.
> - **High-fidelity optional:** Tiny local `<picture>` emerald SVG status pills (`./assets/badge-production.svg`, etc.) — adds visual fidelity to the Stitch mint pills without third-party dependencies, at the cost of extra SVG files.

---

## 6. Section-by-Section Implementation Plan (Phase 2 — Awaiting Approval)

1. **Resolve verification items** (see Section 7 below): confirm name spelling, exact verified links, metrics (`1M+ Downloads`), job dates/titles/bullets, real SyncNote/Finora status & features, skill list, and whether real logos/screenshots are available.
2. **Design & generate local SVG assets** under `./assets/` (replacing legacy `Resource/` usage, keeping `Resource/` untouched until user approves removal):
   - `assets/hero-banner.svg` (`824×232`) — verify font-size balance & mobile readability
   - `assets/impact-strip.svg` (`824×68`) — **verified metrics only**
   - `assets/app-hidubai-business.svg` (`256×188`) — real logo/screenshot if provided, else refined Stitch frame
   - `assets/app-hood.svg` (`256×188`) — real logo/screenshot if provided, else refined Stitch frame
   - `assets/app-syncnote.svg` (`256×188`) — real logo/screenshot if provided, else refined Stitch frame
   - `assets/app-finora.svg` (`256×188`) — real logo/screenshot if provided, else refined Stitch frame
   - `assets/core-technologies.svg` (`824×136`) — exact 4×2 vector grid with verified core tech stack
   - *(Optional, if approved)*: tiny theme-aware status pill SVGs (`Production`, `In Development`, `Offline-First`) via `<picture>`.
3. **Assemble `README.md`** using clean GitHub-supported Markdown + minimal structural HTML tables, verified URLs, meaningful `alt` text on every image, zero emojis/third-party trackers/broken links.
4. **Validate locally & cross-check:**
   - Verify all relative `./assets/*.svg` paths exist and parse as valid XML/SVG.
   - Check zero `<style>`, inline `style=`, `class=`, `<script>`, broken URLs, or placeholder strings (`YOUR_*`, `#`).
   - Verify visual appearance by rendering SVGs / checking layout preview in light and dark modes (note: true GitHub sanitizer parity can only be confirmed after viewing on GitHub or a GFM previewer).
5. **Update `docs/IMPLEMENTATION_STATUS.md`** with exact verification evidence and present diff for user review **before** any commit/push.

---

## 7. Missing Information, Unverified Claims & Assets Required

> **Strict accuracy rule:** Per project requirements, **none** of the items below will be fabricated or silently assumed in `README.md`.

### 7.1 Identity & Links
- **Name spelling:** Confirm **`Shakiv Husain`** (Stitch files & current README `alt`) vs. **`Shakiv Hussain`** (current README `<h1>` & LinkedIn slug).
- **Portfolio URL:** Placeholder `YOUR_PORTFOLIO_URL` — provide URL or confirm omitting Portfolio link.
- **Resume URL:** Placeholder `YOUR_RESUME_URL` — provide public PDF/link or confirm omitting Resume link.
- **X / Twitter link:** Present in current `README.md` (`https://www.twitter.com/Shakiv_Husain`), absent from Stitch design — keep or drop?
- **HiDubai Business Google Play URL:** Placeholder `YOUR_HIDUBAI_PACKAGE`.
- **Hood Google Play URL:** Placeholder `YOUR_HOOD_PACKAGE`.
- **SyncNote repository URL:** Placeholder `YOUR_USERNAME/SyncNote` (confirm exact casing/visibility: public vs. private).
- **Finora repository URL:** Placeholder `YOUR_USERNAME/Finora` (confirm exact casing/visibility: public vs. private).
- **Email confirmation:** Confirm `shakibraza436@gmail.com` from existing `README.md` is still the preferred contact email.

### 7.2 Unverified Metrics, Experience & Feature Claims
- **`1M+ Downloads` metric:** Appears in Stitch files, **not** in existing `README.md` or user prompt. Please confirm accuracy and whether it applies to **Hood** specifically or combined production apps.
- **HiDubai & Hood employment details:** Confirm exact job titles (`Senior Android Engineer` vs `Android Engineer`), optional employment dates/tenures, and whether every bullet point in the Stitch HTML accurately reflects your real contributions.
- **SyncNote details:** Confirm current status (`Offline-First` / completed / in progress) and verify which features are actually implemented vs. planned (Room, WorkManager delta sync, conflict resolution).
- **Finora details:** Confirm current status (`In Development`), exact modules/architecture implemented, and whether encrypted local storage is implemented or planned.
- **Technical Expertise audit:** Stitch lists several tools **not** mentioned in existing `README.md` or the prompt — confirm which you want kept vs. removed:
  - `Material 3`, `XML / Views`, `Multi-Module Gradle`, `Hilt / Koin`, `SOLID`, `OkHttp`, `Ktor`, `FCM`, `SQLite`, `DataStore`, `EncryptedSharedPreferences`, `Android Keystore`, `ProGuard / R8`, `Token Auth`, `Baseline Profiles`, `Startup Profiling`, `Memory Profiling`, `LeakCanary`, `Crashlytics`, `JUnit 5`, `MockK`, `Turbine`, `Compose UI Tests`, `Espresso`, `Gradle KTS`, `GitHub Actions CI`, `Fastlane`, `Agile / Scrum`, `Play Console Releases`.
  - Also confirm whether legacy skills from current `README.md` (`Dagger 2`, `GraphQL`, `SQL`, `Bash`, `Figma`, etc.) should be dropped or retained in a focused Android profile.

### 7.3 Missing Visual Assets
- **No Stitch PNG/JPEG screenshots** were supplied (only HTML/CSS + inline SVG in `source/`). If reference screenshots exist, place them in `design-reference/` for pixel-diff verification.
- **App logos (4):** HiDubai Business, Hood, SyncNote, Finora (SVG/PNG). Current Stitch SVGs contain monogram placeholders (`HB`, `HD`, `SN`, `FN`).
- **App screenshots (4):** Real Android screenshots for HiDubai Business, Hood, SyncNote, Finora. Current Stitch SVGs contain dashed `"APP SCREENSHOT"` placeholder boxes.
- **Core Technologies asset decision:** Confirm whether the 8 tiles (`Kotlin`, `Jetpack Compose`, `Android SDK`, `Coroutines & Flow`, `Room & WorkManager`, `Hilt / Clean Arch`, `Gradle Multi-Module`, `GitHub Actions CI`) are final.
- **Legacy `Resource/` files:** Confirm whether `Resource/banner.png` and `Resource/anotherimg.png` should be archived/ignored or left untouched.

---

## 8. Visual Fidelity Assessment

| Section | Expected Fidelity on GitHub | Primary Limiting Factor |
|---|---|---|
| Hero Banner (`hero-banner.svg`) | **Very High (~95–98%)** | Minor OS font metric variance (`Segoe UI` vs `SF Pro` vs `DejaVu Sans`). |
| Impact Metrics Strip (`impact-strip.svg`) | **Very High (~95–98%)** | Scales down cleanly on desktop; `12px` sublabel shrinks on `375px` mobile (can bump slightly if approved). |
| Core Technologies Grid (`core-technologies.svg`) | **Very High (~95–98%)** | Exact `824×136` 4×2 geometry, vector icons, and palette preserved natively. |
| Spotlight Preview Frames (`app-*.svg`) | **Very High (~95%)** *(or real imagery once supplied)* | Exact `256×188` vector frame; fidelity depends on replacing placeholders with real app logos/screenshots. |
| Top & Bottom Nav Bars | **Medium–High (~80%)** | No flex `space-between` or hover emerald transition; centered/inline link bar is clean and idiomatic. |
| Professional Summary | **High (~90%)** | GitHub native body font/size closely matches Stitch (`15.5px` / `1.65`). |
| Work Experience (2-col table) | **Medium–High (~75–80%)** | GitHub applies native table border/padding/square corners and no emerald role text; no responsive CSS stacking on narrow phones. |
| Production Apps & Personal Projects rows | **Medium–High (~75–82%)** | Structure (`34%`/`66%`), `<code>` pills, and links match well; loses rounded joined card border, `#f8fafc`/`#111827` surface tint, mint status pill colors, and mobile vertical stacking. |
| Technical Expertise (5×2 table) | **Medium–High (~78%)** | Native `<code>` pills match Stitch closely in both themes; loses `border-spacing` card gaps, rounded corners, and emerald `▪` bullet prefix. |
| Engineering Specializations (2×2 table) | **Medium–High (~75–80%)** | Clear 2×2 hierarchy preserved; GitHub table styling governs border radius, background fill, and zebra striping. |
| **Overall Estimated Fidelity** | **~82–88% (Desktop) / ~72–80% (Mobile)** | Maximum fidelity achievable while keeping content **accessible, selectable, maintainable, theme-native, and free of third-party services**. |

### Key Trade-off Note
Converting text-heavy sections (Experience, Project Copy, Expertise, Specializations) into full-width SVGs would raise desktop visual fidelity to **~95%**, but would **break text selection, copy-pasting, search indexing, clickable inline links, screen-reader accessibility, and mobile legibility** (tiny zoomed-out text on phones). Keeping them as clean semantic Markdown/HTML tables paired with high-craft SVG anchor banners and spotlight preview cards is the recommended Senior Engineering standard.
