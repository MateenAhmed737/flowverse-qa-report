# Module 3 — Sites & Site Builder (Deep QA Report)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Module 3 Step A — Real-UI QA (Sites & Site Builder) (`codex/gpt-6.2-sol`)  
**Visual Pixel & Code Audit (Step B):** Module 3 Step B — Visual Pixel & Code Audit (Sites & Site Builder) (`antigravity/gemini-4-neon`)  
**Summary Counts:** **10 Scenarios** (`5 PASS`, `5 FAIL`, `0 BLOCKED`) · **45 Screenshots Audited** · **33 Findings** (`10 Bug`, `2 Edge Case`, `13 UI/UX`, `8 Missing Feature` — `8 High`, `14 Medium`, `10 Low`, `1 Nit`) · **10 Hardcoded Branding Groups (`BR-13`–`BR-22`, 28 occurrences)**

---

## 1. Header & Coverage Scope

- **Routes Audited:** `/sites`, `/sites` `+ New site` & `Import` dialogs (`.json`, `.html`, `.txt` error validation), `/sites/:site` (`Pages`, `Forms` + `Spam` + `Save to CRM` modal, `Versions` + rollback, `Settings` — domains/sharing/custom 404/noindex/tracking codes/export/copy/delete), `/sites/:site/edit` embedded iframe Builder (`Content`, `Style`, `Animate`, `Advanced`, `Theme`, `Pages`, `Layers`, `Menu`, `Media` PNG upload, `Section code`, `Site CSS & JS`, `Undo`/`Redo`, `Desktop`/`Tablet`/`Mobile` preview + `Preview` mode), and live published `/s/:site/`, `/s/:site/faq`, `/s/:site/contact`, `/s/:site/nonexistent-qa-slug` (custom 404), `/s/:site/robots.txt`, `/s/:site/sitemap.xml`.
- **Viewports Tested:** Desktop (`1440×900` / `1600×1000` CSS px at 90% browser zoom), Tablet (`768×1024` / `853×1138`), Mobile (`390×844` / `433×938`).
- **Codebases Inspected:** `FlowgramIO-UI/src/features/sites/*`, `FlowgramIO-UI/public/site-builder/(index.html|builder.css|core.js|panels.js|styles.js|dnd.js|animate.js)`, `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/(api|runtime|shared)/*`, and `services/gateway/internal/handler/sites.go`.

---

## 2. Complete 10-Scenario Real-UI Execution Log

| # | Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M3-01 | Sites list | Sites list responsive layout and controls | **PASS** | List renders cleanly at desktop/tablet/mobile (`0px` horizontal overflow), though mobile header wraps description into a narrow column (`QA-089`) and lacks search/filter/sort/pagination/bulk actions (`QA-099`). | [01-sites-1440.png](../images/m3/01-sites-1440.png), [01-sites-768.png](../images/m3/01-sites-768.png), [01-sites-390.png](../images/m3/01-sites-390.png) |
| M3-02 | New site | Site creation: gallery, preview, validation and creation | **FAIL** | Blank/short/symbol/duplicate (`test`) slug validation worked and Simple template published `v1`, but website thumbnails stalled on spinners/blank gray boxes, fullscreen Clinic `Preview` stayed blank (`QA-077`), and `Escape` failed to dismiss preview (`QA-084`). | [02-template-gallery.png](../images/m3/02-template-gallery.png), [04-template-websites.png](../images/m3/04-template-websites.png), [05-template-preview.png](../images/m3/05-template-preview.png), [08-validation.png](../images/m3/08-validation.png) |
| M3-03 | Site overview | Site overview: pages and header state | **PASS** | Hard-reloaded overview displayed `Live · v1`, public URL `/s/qa-m3-001-site/`, disabled `Publish`, and Home (`7`), About (`5`), Contact (`3`), Pricing (`5`) pages. Breadcrumb showed title-cased slug (`QA-095`). | [09-site-overview.png](../images/m3/09-site-overview.png) |
| M3-04 | Builder | Builder: canvas editing, tabs, responsive preview, upload and publish | **FAIL** | Forest theme accent (`#1f7a4d`), `/faq` creation, tablet/mobile preview modes, and Publish (`v2`) worked, but Content editor stripped raw `<Hero>` via `innerHTML` (`QA-074`), FAQ image upload never persisted onto published FAQ (`QA-081`), `#rfc-tb` stayed visible below footer (`QA-079`), Layers showed stale text (`QA-082`), and `#zoom` overlapped `.toast` & cards (`QA-086`). | [16-style.png](../images/m3/16-style.png), [22-media-uploaded.png](../images/m3/22-media-uploaded.png), [23-theme.png](../images/m3/23-theme.png), [24-faq-builder-content.png](../images/m3/24-faq-builder-content.png) |
| M3-05 | Settings | Settings: domains, sharing, custom 404 and export | **PASS** | Domain check/add/disconnect, name/sharing image/favicon/custom 404 (`faq`)/head & body tracking codes/noindex, and `.flowverse-site.json` export persisted through hard reload & Publish (`v3`). Polish gaps: `+ Add domain` wraps (`QA-090`), native `confirm()` (`QA-087`), hardcoded branding (`BR-15`–`BR-16`). | [28-domains.png](../images/m3/28-domains.png), [29-settings-saved.png](../images/m3/29-settings-saved.png) |
| M3-06 | Live site | Published site: live responsive routes, embedded contact form & CRM dialog | **FAIL** | Live home/faq/contact/404, `robots.txt`, empty `sitemap.xml`, form validation/submission, Forms tab, and CRM modal functioned, **but** `og:url` & `og:image` emitted `http://` over HTTPS (`QA-078`), `/faq` & custom 404 painted blank top hero banners before JS animation settled (`QA-076`), tablet navbar wrapped onto 2 lines (`QA-091`), home H1 dropped `<Hero>` (`QA-074`), and `/favicon.ico` logged `ERR_BLOCKED_BY_ORB` (`QA-085`). | [31-live-1440.png](../images/m3/31-live-1440.png), [31-live-768.png](../images/m3/31-live-768.png), [32-live-faq.png](../images/m3/32-live-faq.png), [33-custom-404.png](../images/m3/33-custom-404.png), [37-form-submission.png](../images/m3/37-form-submission.png), [39-crm-config.png](../images/m3/39-crm-config.png) |
| M3-07 | Versions & Import | Versions, v1 rollback, draft copy, JSON import & deletion | **PASS** | Rollback to `v1` retained `/faq` in draft (`Unpublished changes`), Copy created unpublished `/s/qa-m3-002-copy/`, invalid `.txt`/`.json` imports were rejected, JSON import published `/s/qa-m3-003-imp/`, and wrong-slug deletion guard stayed disabled until exact slug match (flagged `'1 images'` pluralization bug `QA-083`). | [41-versions.png](../images/m3/41-versions.png), [42-rollback.png](../images/m3/42-rollback.png), [44-import-summary.png](../images/m3/44-import-summary.png), [45-delete-confirm.png](../images/m3/45-delete-confirm.png) |
| M3-08 | HTML import | Standalone HTML import and summary | **FAIL** | Imported single HTML page with shared header/section/form/footer and published cleanly at `/s/qa-m3-004-html/`, but summary printed ungrammatical `'1 form(s) now send to FlowVerse'` (`QA-083`, `BR-22`). | [47-html-import-summary.png](../images/m3/47-html-import-summary.png), [48-html-import-live.png](../images/m3/48-html-import-live.png) |
| M3-09 | Builder deep QA | Phone layout, Layers, code modals, undo/redo, menu & Studio live heading | **FAIL** | Layers move up/down, menu link persistence, Site CSS/JS save, and toolbar Undo/keyboard Redo on committed text worked, **but** 390px phone builder collapsed canvas to 11% zoom (`141px` wide) with hidden inspector (`QA-075`), `duplicateSection` omitted Undo & `deleteSection` pushed empty `[]` (`QA-080`), Section code was unwrapped (`QA-088`), `Escape` didn't close Site CSS/JS (`QA-084`), and Studio `/faq` initial frame was solid black (`QA-076`). | [49-builder-phone-layout.png](../images/m3/49-builder-phone-layout.png), [50-layers-duplicate.png](../images/m3/50-layers-duplicate.png), [51-section-code.png](../images/m3/51-section-code.png), [52-site-code.png](../images/m3/52-site-code.png), [53-menu-link.png](../images/m3/53-menu-link.png), [54-builder-undo.png](../images/m3/54-builder-undo.png), [55-faq-heading-live.png](../images/m3/55-faq-heading-live.png) |
| M3-10 | Forms & Spam | Spam hold, Not spam restore and CRM dialog | **PASS** | 4-link submission held under `Spam` with reason `4 links in the message`, `Not spam` restored it to `Latest submissions` (`1 submission`), and CRM field-mapping dialog loaded cleanly. Long message truncated without expansion (`QA-096`). | [56-spam-hold.png](../images/m3/56-spam-hold.png), [57-spam-restored.png](../images/m3/57-spam-restored.png) |

---

## 3. Functional Bugs & Edge Cases (`QA-074`–`QA-085`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-074 | Bug | **High** | Unsanitized `innerHTML` assignment in Builder Content text editor strips `<tags>` and allows arbitrary HTML/XSS injection | Open site in builder, select hero H1, enter `[QA-M3-001] <Hero> & "Quotes"` into Content Text textarea, blur, and publish. | **Expected:** Literal text preserved or only safe `<b>, <i>, <br>` allowed while escaping other tags.<br>**Actual:** `<Hero>` parsed as `<hero>` HTML element and disappears visually (`[QA-M3-001] & "Quotes"`). Arbitrary HTML/event handlers accepted. | `PUT .../sections/hero-words` 200; JSON export contains `<hero>`. | `FlowgramIO-UI/public/site-builder/panels.js:502` (`el.innerHTML = v`) and `core.js:302` (`cleanHtml` only strips `data-rfc-*`). | [16-style.png](../images/m3/16-style.png) |
| QA-075 | Bug | **High** | Site builder layout is unusable on mobile/phone viewports (`390px`) | Open `/sites/<slug>/edit` at `390×844`. | **Expected:** Sidebars collapse into toggleable drawers.<br>**Actual:** Left sidebar stays pinned at `260px`, crushing canvas to `141px` at `11%` zoom; right inspector is `display:none` with no toggle or drawer close button. | DOM confirmed `433px` viewport, `141px` canvas. | `FlowgramIO-UI/public/site-builder/builder.css:174`, `index.html:45-53`, `core.js:292`. | [49-builder-phone-layout.png](../images/m3/49-builder-phone-layout.png) |
| QA-076 | Bug | **High** | Published pages with `motion.auto` or `curtain` intro paint blank/black above-the-fold content on initial load | Publish Simple (`motion.auto`) or Studio (`intro: 'curtain'`) site and load `/s/<site>/faq` or custom 404. | **Expected:** Above-the-fold title & hero paint immediately.<br>**Actual:** Simple `/faq` & 404 top banner paint blank; Studio `/faq` paints solid black until `rfc.js` + `rfc-anim.js` initialize. | GET `/faq` 200; early DOM sample `opacity: 0`. | `services/sites/src/api/build.ts:207-215`, `shared/motion.ts:160-169`, `runtime/index.ts:102,271-276`, `runtime/anim.ts:773`. | [55-faq-heading-live.png](../images/m3/55-faq-heading-live.png), [32-live-faq.png](../images/m3/32-live-faq.png) |
| QA-077 | Bug | **High** | Template gallery website thumbnails and Clinic preview render blank or stuck on spinners | Open `+ New site`, view `All` / `Websites`, click `Preview` on Clinic. | **Expected:** Rendered thumbnails and full preview.<br>**Actual:** Website cards spin or render blank gray rectangles; Clinic fullscreen preview stays blank. | None; silent `setHtml("")` fallback. | `FlowgramIO-UI/src/features/sites/components/NewSiteDialog.tsx:22-46,159-177`. | [05-template-preview.png](../images/m3/05-template-preview.png), [02-template-gallery.png](../images/m3/02-template-gallery.png) |
| QA-078 | Bug | **High** | `canonical`, `og:url`, and `og:image` emit `http://` instead of `https://` on HTTPS published sites | Open `https://flowverse.itssaad.dev/s/<site>/` with sharing image set and inspect `<head>`. | **Expected:** `https://` scheme matching public URL.<br>**Actual:** Emits `http://flowverse.itssaad.dev/...` in `og:url` and `og:image`. | Inspected live `<meta>` tags over HTTPS. | `services/sites/src/api/hosting.ts:50-53,75-87` & `services/gateway/internal/handler/sites.go:84-87` (`pr.SetXForwarded()`). | [31-live-1440.png](../images/m3/31-live-1440.png) |
| QA-079 | Bug | **Medium** | Stranded empty blue floating element toolbar (`#rfc-tb`) stays visible below footer when nothing is selected | Open page in Builder with no selection. | **Expected:** Hidden when nothing is selected.<br>**Actual:** Empty blue grip/action bar persists below footer. | N/A (iframe CSS specificity). | `FlowgramIO-UI/public/site-builder/dnd.js:13,28,47,60` (`display:flex` overrides `[hidden]` without `[hidden]{display:none!important}`). | [22-media-uploaded.png](../images/m3/22-media-uploaded.png) |
| QA-080 | Bug | **Medium** | Section duplicate never pushes undo stack and section delete pushes an empty no-op undo entry | Duplicate section in Layers (Undo disabled), delete section, click Undo. | **Expected:** Both operations restorable via Undo.<br>**Actual:** Duplicate leaves Undo disabled; delete pushes `[]` so Undo toasts `Undone` as a no-op. | `PUT/DELETE .../sections/sx-statement-3` 200. | `FlowgramIO-UI/public/site-builder/core.js:480-490,493`. | [50-layers-duplicate.png](../images/m3/50-layers-duplicate.png) |
| QA-081 | Bug | **Medium** | Uploaded image replacement on FAQ lost / not persisted on published page despite `'Image replaced'` toast | Upload PNG on FAQ, replace image, edit text/theme, reload & publish. | **Expected:** Uploaded media URL persists on FAQ `<img>`.<br>**Actual:** Export & published `/faq` reverted to `placehold.co/...` despite toast. | `POST .../media` 200; live FAQ `images: []`. | `FlowgramIO-UI/public/site-builder/panels.js:385,400-404` & `core.js:401`. | [24-faq-builder-content.png](../images/m3/24-faq-builder-content.png) |
| QA-082 | Bug | **Medium** | Layers tree shows stale element text labels after editing text in Content tab | Edit heading text in Content tab with Layers panel open. | **Expected:** Layers tree snippet updates live.<br>**Actual:** Layers keeps old snippet (`Websites that move the way`). | `PUT .../sections/hero-words` 200. | `FlowgramIO-UI/public/site-builder/panels.js:498-505` never invokes `RB.renderLeft()`. | [16-style.png](../images/m3/16-style.png) |
| QA-083 | Bug | **Low** | Pluralization bugs in JSON (`1 images`) and HTML (`1 form(s)`) import summary messages | Import `.json` with 1 image; import `.html` with 1 form. | **Expected:** `1 image` and `1 form now sends`.<br>**Actual:** `1 images` and `1 form(s) now send`. | `POST .../import` & `/import-html` 200. | `ImportDialog.tsx:73` & `services/sites/src/api/htmlimport.ts:323,357,370`. | [44-import-summary.png](../images/m3/44-import-summary.png), [47-html-import-summary.png](../images/m3/47-html-import-summary.png) |
| QA-084 | Edge Case | **Medium** | `Escape` key does not dismiss React dialogs, template preview overlay, or Builder modals | Open template preview, Site CSS & JS modal, Section Code modal, or Import dialog and press `Escape`. | **Expected:** Closes topmost modal.<br>**Actual:** `Escape` does nothing across all modals/overlays. | N/A | `Dialog.tsx:13-45`, `NewSiteDialog.tsx:129-153`, `core.js:557-567`. | [52-site-code.png](../images/m3/52-site-code.png) |
| QA-085 | Edge Case | **Low** | Public `/s/<site>/` pages without a custom favicon trigger `net::ERR_BLOCKED_BY_ORB` for `/favicon.ico` | Open published site without favicon set. | **Expected:** `<link rel="icon" href="data:,">` fallback.<br>**Actual:** Requests `/favicon.ico` from sandboxed opaque origin -> `ERR_BLOCKED_BY_ORB`. | 6x `net::ERR_BLOCKED_BY_ORB` on live routes. | `services/sites/src/api/hosting.ts:88,129`. | [48-html-import-live.png](../images/m3/48-html-import-live.png) |

---

## 4. Pixel-Level UI/UX Polish Audit (`QA-086`–`QA-098`)

### Key Visual Observations Across Screenshots (45 Inspected)
- **Builder Canvas vs Fixed Chrome (`12`, `13`, `16`, `17`, `18`, `22`, `23`, `24`, `50`, `52`, `53`, `54`):** The bottom-center `#zoom` badge (`1280px at 76%`, `390px`) collides directly with bottom canvas cards/logos AND sits directly behind every bottom-center `.toast` notification (`Uploaded`, `Duplicated`, `Redone`, `Menu saved`). Meanwhile, `#rfc-tb` remains stranded below the footer on deselected pages, and selecting an element tightly below a paragraph obscures the line above (`54-builder-undo.png`).
- **Phone Builder Collapse (`49-builder-phone-layout.png`):** On `390px` width, top toolbar wraps to 3 rows, pinned `260px` left panel leaves only `141px` for a desktop-width canvas (`11%` zoom), `#zoom` collides into `Scroll`, and the right inspector stays completely hidden (`display:none`) with no toggle.
- **Public & Admin Typography / Wrapping (`01-sites-390.png`, `28-domains.png`, `31-live-768.png`, `51-section-code.png`):** `/sites` mobile header squeezes description across 6 lines; `+ Add domain` wraps onto 2 lines; published site header links wrap awkwardly at `768px`; Section Code modal renders minified HTML on one infinite horizontal line.

| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-086 | **High** | Builder `#zoom` indicator overlaps canvas content and collides with `.toast` notifications | Builder bottom-center badge & any toast. | `builder.css:66` (`#zoom`) and `builder.css:171` (`.toast`) overlap at bottom-center. | [22-media-uploaded.png](../images/m3/22-media-uploaded.png), [54-builder-undo.png](../images/m3/54-builder-undo.png) |
| QA-087 | **Medium** | Native browser `window.confirm()` and `window.prompt()` used for destructive actions and menu links | Disconnect domain, Put live, Delete section/page/media, Menu `+ Link`. | `SitePage.tsx:218`, `SiteSettings.tsx:203`, `core.js:492`, `panels.js:34,211,212,277,381,386`. | [53-menu-link.png](../images/m3/53-menu-link.png) |
| QA-088 | **Medium** | Section Code HTML textarea renders minified HTML on a single unwrapped horizontal line | Builder > Layers > `</>` Section code modal. | `builder.css:30` (`white-space:pre`) + unformatted string in `core.js:576`. | [51-section-code.png](../images/m3/51-section-code.png) |
| QA-089 | **Medium** | `/sites` header squeezes title and description into a narrow column on `390px` mobile | `/sites` at `390×844`. | `SitesPage.tsx:34,41` missing `flex-wrap`. | [01-sites-390.png](../images/m3/01-sites-390.png) |
| QA-090 | **Medium** | Settings `+ Add domain` button wraps text onto two lines | Site > Settings > Domains. | `SiteSettings.tsx:272` lacks `shrink-0 whitespace-nowrap`. | [28-domains.png](../images/m3/28-domains.png) |
| QA-091 | **Medium** | Published site header brand, nav links, and CTA button wrap onto 2 lines at tablet width (`768px`) | Live `/s/<site>/` at `768×1024`. | `kit.ts:198-204,283-287` (`max-width:767px` + no `white-space:nowrap`). | [31-live-768.png](../images/m3/31-live-768.png) |
| QA-092 | **Low** | Template gallery cards have uneven vertical button alignment across rows | `+ New site` gallery grid. | `NewSiteDialog.tsx:91-110` lacks `flex flex-col` + `mt-auto`. | [03-template-funnels.png](../images/m3/03-template-funnels.png) |
| QA-093 | **Low** | Floating element toolbar overlaps tight preceding paragraph text in Builder | Select Heading 2 below paragraph on `/faq`. | `dnd.js:55-57` lacks offset/collision avoidance above selection. | [54-builder-undo.png](../images/m3/54-builder-undo.png) |
| QA-094 | **Low** | `SitePage` tablist lacks horizontal scroll fallback on narrow screens | `/sites/<slug>` on narrow viewport. | `SitePage.tsx:150` lacks `overflow-x-auto`. | [09-site-overview.png](../images/m3/09-site-overview.png) |
| QA-095 | **Low** | Site overview breadcrumb shows title-cased slug instead of the site display name | `/sites/qa-m3-001-site` -> `Qa M3 001 Site`. | Console breadcrumb uses URL `:site` slug instead of `row.name`. | [09-site-overview.png](../images/m3/09-site-overview.png) |
| QA-096 | **Low** | Form submissions truncate long field values with no way to view the full message | Site > Forms > `Spam` / `Latest submissions`. | `FormsPanel.tsx:214` (`max-w-md truncate`, no modal/tooltip). | [56-spam-hold.png](../images/m3/56-spam-hold.png) |
| QA-097 | **Low** | Hardcoded `'FlowVerse'` / `'FlowVerse Sites'` branding across Sites UI, Builder, and backend (28 occurrences, `BR-13`–`BR-22`) | Inspect tooltips, `ImportDialog`, `SiteSettings`, builder chrome, export files, domain checks, and meta tags. | See `BR-13`–`BR-22` below (`SitesPage.tsx`, `ImportDialog.tsx`, `SiteSettings.tsx`, `index.html`, `core.js`, `panels.js`, `app.ts`, `hosting.ts`, `domains.ts`, `build.ts`, `transfer.ts`, `htmlimport.ts`, `schema.ts`). | [28-domains.png](../images/m3/28-domains.png) |
| QA-098 | **Nit** | Mixed British and US English spelling across Sites UI, Builder, and templates | `'Brand colour'`, `'Colours'`, `'appetising'`, `'neighbourhood'`, `'favourite'` vs `'Capitalize'`, `'Center'`. | `NewSiteDialog.tsx:251`, `index.html:34`, `panels.js:303,310`, `styles.js:240,251,258`, `templates.ts:59,69,90,111,142`, `schema.ts:58`. | [08-validation.png](../images/m3/08-validation.png) |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-099`–`QA-106`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|
| QA-099 | **High** | Sites list lacks search, status filter (Live/Draft/Unpublished), sorting, pagination, and bulk delete | Search by name/slug, filter by publish status, sort columns, paginate, and bulk delete. | `SitesPage.tsx:33-111` |
| QA-100 | **High** | No unsaved changes navigation warning in Site Builder or Site Settings | Warn on route transition/tab close when Settings `dirty` or builder `S.saving > 0` / menu/theme drafts are unsaved. | `SiteSettings.tsx:72,152-158`, `SiteBuilderPage.tsx:10-40`, `core.js` |
| QA-101 | **Medium** | No close button or toggle for mobile/tablet right inspector drawer | Visible close/toggle control inside `.side.right.open` at `<=1100px`. | `public/site-builder/index.html:45-53`, `builder.css:174` |
| QA-102 | **Medium** | No live font preview in Builder Theme panel | Load selected heading/body Google fonts dynamically on canvas before `Save theme`. | `public/site-builder/panels.js:310,312-318,325` |
| QA-103 | **Medium** | Per-site Forms panel lacks CSV export, search/filter, and delete submission actions | Search/filter submissions, download CSV, and delete individual/spam entries per site. | `FormsPanel.tsx:165-241`, `services/sites/src/api/app.ts:471-516` |
| QA-104 | **Medium** | No keyboard focus traps or `aria-modal` attributes in Sites and Builder modals | Trap `Tab` focus inside open modals, set `aria-modal="true"`, and restore trigger focus on close. | `Dialog.tsx:25-31`, `public/site-builder/core.js:557-567` |
| QA-105 | **Low** | No loading indicator while `SiteBuilderPage` iframe initializes | Display skeleton/spinner until builder iframe finishes loading data. | `SiteBuilderPage.tsx:31-38`, `public/site-builder/index.html:11,28` |
| QA-106 | **Low** | No warning in Settings when site-wide `noindex` empties `/sitemap.xml` | Show clear notice that hiding the site from search engines empties `sitemap.xml`. | `SiteSettings.tsx:127-136` vs `hosting.ts:143-144` |

---

## 6. Hardcoded Branding Inventory (`BR-13`–`BR-22` — 28 Occurrences)

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-13 | Module 3 (Sites List & API) | `FlowVerse site file` & `${site}.flowverse-site.json` | `FlowgramIO-UI/src/features/sites/pages/SitesPage.tsx:46` & `api.ts:251` | [01-sites-1440.png](../images/m3/01-sites-1440.png) |
| BR-14 | Module 3 (ImportDialog UI) | `${f.name} is not a FlowVerse site file...`, `FlowVerse site file (.json)`, `forms start sending to FlowVerse.` | `FlowgramIO-UI/src/features/sites/components/ImportDialog.tsx:34,42,113,114` | [44-import-summary.png](../images/m3/44-import-summary.png) |
| BR-15 | Module 3 (Settings SEO & Domains) | `on FlowVerse's address`, `the proxy in front of FlowVerse must accept this domain (see Docs → Sites → Custom domains)`, `at its FlowVerse address` | `FlowgramIO-UI/src/features/sites/components/SiteSettings.tsx:135,255,276` | [28-domains.png](../images/m3/28-domains.png) |
| BR-16 | Module 3 (Settings Export UI) | `Import it on any FlowVerse (Sites → Import)...` & `Download ${site}.flowverse-site.json` | `FlowgramIO-UI/src/features/sites/components/SiteSettings.tsx:302,304` | [29-settings-saved.png](../images/m3/29-settings-saved.png) |
| BR-17 | Module 3 (Builder Shell & Core) | `<title>Site builder · FlowVerse</title>`, `Open the builder from FlowVerse`, `site Settings in FlowVerse` | `FlowgramIO-UI/public/site-builder/index.html:6` & `core.js:50,604` | [11-builder-tablet.png](../images/m3/11-builder-tablet.png) |
| BR-18 | Module 3 (Builder Panels) | `Make and edit forms in FlowVerse: Forms & funnels → Forms.` & `(the site's Forms tab in FlowVerse)` | `FlowgramIO-UI/public/site-builder/panels.js:458,467` | — |
| BR-19 | Module 3 (Backend Domains & Verification) | `FlowVerse's own address`, `/_host/.well-known/flowverse-site`, `FlowVerse is on a private address...`, `${domain} points at FlowVerse...` | `services/sites/src/api/app.ts:569`, `hosting.ts:212`, `domains.ts:61,62` | — |
| BR-20 | Module 3 (Backend HTML & Export Headers) | `${s}.flowverse-site.json`, `<meta name="generator" content="FlowVerse Sites">`, `FlowVerse Sites: edit in the builder, not here` | `services/sites/src/api/app.ts:628`, `hosting.ts:89`, `build.ts:212` | — |
| BR-21 | Module 3 (Backend Site File Format) | `SITE_FILE_FORMAT = 'flowverse-site'`, `this is not a FlowVerse site file`, `from a newer FlowVerse` | `services/sites/src/api/transfer.ts:12,53,54` | — |
| BR-22 | Module 3 (Backend HTML Import & Schema) | `${count} form(s) now send to FlowVerse` & `a FlowVerse webhook path: /webhook/<node id>` | `services/sites/src/api/htmlimport.ts:357` & `schema.ts:170` | [47-html-import-summary.png](../images/m3/47-html-import-summary.png) |

---

## 7. Cleanup & Hygiene Verification

- **Verified Clean (`cleanup.verifiedClean === true`):**
  - All 5 QA sites (`qa-m3-001-site`, `qa-m3-002-copy`, `qa-m3-003-imp`, `qa-m3-004-html`, `qa-m3-005-builder`) deleted through Settings UI slug-confirmation modals (`wrongSlugDisabled: true`, `DELETE /api/sites/<slug>` HTTP `200`).
  - Hard-reloaded `/sites` retains only pre-existing `Test` (`/s/test/`) and `[QA-TEST-006] Clinic Site` ([46-cleanup.png](../images/m3/46-cleanup.png)).
  - Verified HTTP `404` on `/s/qa-m3-001-site/`, `/s/qa-m3-004-html/`, `/s/qa-m3-005-builder/`, and uploaded PNG asset `/s/_/v1/sites/qa-m3-001-site/media/ypbGhAKXLyQ.png` (`{"error":"not found"}`). No CRM workflow was created.
  - Dedicated CDP QA tab closed cleanly (`tabClosed: true`, `qaTabsRemaining: []`). Zero repository files modified.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **33 / 33** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-074 — Unsanitized innerHTML assignment in Builder Content text editor strips &lt;tags&gt; and allows arbitrary HTML/XSS injection
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Literal text '[QA-M3-001] &lt;Hero&gt; &amp; "Quotes"' is preserved (or only explicitly allowed &lt;b&gt;, &lt;i&gt;, &lt;br&gt; tags are permitted while all other angle-bracketed text is escaped). Actual: '&lt;Hero&gt;' is parsed by the browser as an HTML element (`<hero> &amp; "Quotes"</hero>` in exported JSON), disappearing from visible text on both canvas and live site ('[QA-M3-001] &amp; "Quotes"'). Entering `&lt;Hero&gt;` renders literal angle brackets. Arbitrary HTML/event handlers can be injected into saved section markup.

![QA-074 — 16-style.png](../images/m3/16-style.png)

### QA-075 — Site builder layout is unusable on mobile/phone viewports (390px)
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Left and right panels collapse into toggleable drawers so the canvas remains usable on narrow screens. Actual: The left sidebar remains permanently pinned at 260px (~60% of screen width), crushing the canvas into a ~140px strip zoomed to 11%. The right inspector is hidden with no toggle button, and when opened on selection (.side.right.open) it has no close button and overlaps the 3-row wrapped top toolbar (top: 46px). The zoom indicator collides with sidebar cards.

![QA-075 — 49-builder-phone-layout.png](../images/m3/49-builder-phone-layout.png)

### QA-076 — Published pages with motion.auto or curtain intro paint blank/black above-the-fold content on initial load
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Above-the-fold page title and primary content paint visibly without an extended blank or solid-black screen. Actual: On Simple sites, the entire page-title banner (eyebrow, H1, lead) renders blank (opacity: 0) until rfc.js fetches the page bundle, dynamically loads rfc-anim.js, and IntersectionObserver triggers entrances. On Studio/Showcase sites, the entire viewport is solid black until the curtain lifts.

![QA-076 — 55-faq-heading-live.png](../images/m3/55-faq-heading-live.png)

### QA-077 — Template gallery website thumbnails and Clinic preview render blank or stuck on spinners
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: All template cards display rendered page thumbnails promptly and the Clinic preview renders the full Clinic Home page. Actual: On the All tab all 6 website thumbnails show persistent spinners; after switching to Websites all 6 website thumbnails render as solid blank gray rectangles; clicking Preview on Clinic opens a completely blank preview frame (while Funnel cards rendered).

![QA-077 — 05-template-preview.png](../images/m3/05-template-preview.png)

### QA-078 — Canonical, og:url, and og:image emit http:// instead of https:// on HTTPS published sites
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: canonical, og:url, and og:image use https:// matching the public HTTPS origin. Actual: Emits `<meta property="og:url" content="http://flowverse.itssaad.dev/s/qa-m3-001-site/">` and `<meta property="og:image" content="http://flowverse.itssaad.dev/s/_/v1/sites/qa-m3-001-site/media/ypbGhAKXLyQ.png">`.

![QA-078 — 31-live-1440.png](../images/m3/31-live-1440.png)

### QA-079 — Stranded empty blue floating element toolbar (#rfc-tb) stays visible below footer when nothing is selected
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: The floating element toolbar (#rfc-tb) is completely hidden when no element is selected. Actual: An empty blue toolbar bar (drag grip + action buttons, no label) sits stranded at the bottom-left below the footer.

![QA-079 — 22-media-uploaded.png](../images/m3/22-media-uploaded.png)

### QA-080 — Section duplicate never pushes undo stack and section delete pushes an empty no-op undo entry
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Duplicating or deleting a section pushes a restorable undo entry and enables Undo. Actual: Duplicating a section leaves the Undo button disabled. Deleting a section pushes an empty array `[]` onto the undo stack, so clicking Undo runs a no-op and toasts 'Undone' without restoring the deleted section.

![QA-080 — 50-layers-duplicate.png](../images/m3/50-layers-duplicate.png)

### QA-081 — Uploaded image replacement on FAQ lost / not persisted on published page despite 'Image replaced' toast
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: The uploaded media URL (/s/_/v1/sites/&lt;site&gt;/media/&lt;id&gt;.png) persists on the &lt;img&gt; element in the draft, export, and published page. Actual: Despite the 'Image replaced' toast, the exported and published FAQ `text` section still contained `<img class="rk-img" src="https://placehold.co/960x640/e8eefc/2f5bea?text=Your+image">` with no reference to the uploaded image (though the asset itself existed in Settings and export media).

![QA-081 — 24-faq-builder-content.png](../images/m3/24-faq-builder-content.png)

### QA-082 — Layers tree shows stale element text labels after editing text in Content tab
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: The Layers tree immediately updates the heading preview snippet to reflect the new text. Actual: The Layers tree continues to display the original text ('Heading 1 Websites that move the way') while the canvas displays '[QA-M3-001] &amp; "Quotes"'.

![QA-082 — 16-style.png](../images/m3/16-style.png)

### QA-083 — Pluralization bugs in JSON and HTML site import summary messages
**Category:** Bug · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Singular nouns and verbs are used for count 1: 'Imported 5 pages and 1 image.' and '1 form now sends to...'. Actual: JSON import shows 'Imported 5 pages and 1 images.'; HTML import shows '1 form(s) now send to FlowVerse: see the site's Forms tab.'

![QA-083 — 44-import-summary.png](../images/m3/44-import-summary.png)

### QA-084 — Escape key does not dismiss React dialogs, template preview overlay, or Builder modals
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Pressing Escape dismisses the topmost modal or overlay. Actual: Escape has no effect on any of these modals/overlays.

![QA-084 — 52-site-code.png](../images/m3/52-site-code.png)

### QA-085 — Public /s/&lt;site&gt;/ pages without a custom favicon trigger net::ERR_BLOCKED_BY_ORB for /favicon.ico
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: No failed network request for /favicon.ico (e.g., emit `<link rel="icon" href="data:,">` fallback). Actual: Browser requests /favicon.ico from the opaque sandbox origin, resulting in net::ERR_BLOCKED_BY_ORB.

![QA-085 — 48-html-import-live.png](../images/m3/48-html-import-live.png)

### QA-086 — Builder #zoom indicator overlaps canvas content and collides with .toast notifications
**Category:** UI/UX · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Zoom indicator sits cleanly in a dedicated status bar/corner without overlapping page content or toasts. Actual: #zoom ('1280px at 76%', '390px', '1280px at 11%') overlaps bottom canvas cards/logos, collides with left sidebar cards on phone width, and sits directly behind every bottom-center .toast pill.

![QA-086 — 22-media-uploaded.png](../images/m3/22-media-uploaded.png)

### QA-087 — Native browser window.confirm() and window.prompt() used for destructive actions and menu links
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Styled in-app confirmation and form dialogs matching the console/builder design system. Actual: Browser-native confirm() and sequential prompt() popups interrupt the UI.

![QA-087 — 53-menu-link.png](../images/m3/53-menu-link.png)

### QA-088 — Section Code HTML textarea renders minified HTML on a single unwrapped horizontal line
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: HTML is formatted/indented or wrapped so users can read and edit it without endless horizontal scrolling. Actual: Entire section HTML renders on line 1 extending far off-screen horizontally.

![QA-088 — 51-section-code.png](../images/m3/51-section-code.png)

### QA-089 — /sites header squeezes title and description into a narrow column on 390px mobile
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Header wraps action buttons below the title/description on narrow screens. Actual: Description wraps across 6 narrow lines beside the Import and + New site buttons.

![QA-089 — 01-sites-390.png](../images/m3/01-sites-390.png)

### QA-090 — Settings '+ Add domain' button wraps text onto two lines
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: '+ Add domain' renders on a single horizontal line. Actual: Button text wraps onto two lines ('Add' / 'domain') beside the w-full domain input.

![QA-090 — 28-domains.png](../images/m3/28-domains.png)

### QA-091 — Published site header brand, nav links, and CTA button wrap onto 2 lines at tablet width (768px)
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Header items stay on a single line or collapse to the mobile menu before wrapping. Actual: Brand name, '[QA-M3-001] FAQ' link, and 'Get in touch' pill button all wrap onto 2 lines.

![QA-091 — 31-live-768.png](../images/m3/31-live-768.png)

### QA-092 — Template gallery cards have uneven vertical button alignment across rows
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: 'Use this' and 'Preview' buttons align horizontally across all cards in the same row. Actual: Cards with shorter 'Good for' lines place buttons higher than neighboring cards.

![QA-092 — 03-template-funnels.png](../images/m3/03-template-funnels.png)

### QA-093 — Floating element toolbar overlaps tight preceding paragraph text in Builder
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Selection toolbar does not obscure adjacent editable text. Actual: Blue 'Heading 2' toolbar covers the left half of 'Short paragraphs are easier to read on phones.'

![QA-093 — 54-builder-undo.png](../images/m3/54-builder-undo.png)

### QA-094 — SitePage tablist lacks horizontal scroll fallback on narrow screens
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Tab bar scrolls horizontally cleanly if tabs exceed viewport width. Actual: Tab bar has no overflow-x-auto or shrink-0 on tabs.

![QA-094 — 09-site-overview.png](../images/m3/09-site-overview.png)

### QA-095 — Site overview breadcrumb shows title-cased slug instead of the site display name
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Breadcrumb displays '[QA-M3-001] QA Site Edited'. Actual: Breadcrumb displays 'Main > Sites > Qa M3 001 Site'.

![QA-095 — 09-site-overview.png](../images/m3/09-site-overview.png)

### QA-096 — Form submissions truncate long field values with no way to view the full message
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Users can click or expand a row to read the full submission payload. Actual: Message is hard-truncated with ellipsis ('https://b.com htt...') and cannot be expanded.

![QA-096 — 56-spam-hold.png](../images/m3/56-spam-hold.png)

### QA-097 — Hardcoded 'FlowVerse' / 'FlowVerse Sites' branding across Sites UI, Builder iframe, domain helper copy, templates/export, and backend responses (28 occurrences, BR-13 to BR-22)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Workspace/product name, well-known domain check path, generator meta tag, export file suffix, and error/helper messages are white-labeled/configurable rather than hardcoding 'FlowVerse'. Actual: 28 hardcoded branding strings/identifiers emitted across UI, builder, and backend (BR-13..BR-22).

![QA-097 — 28-domains.png](../images/m3/28-domains.png)

### QA-098 — Mixed British and US English spelling across Sites UI, Builder, and templates
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Consistent locale spelling throughout the product (US English matching 'Capitalize', 'Center', 'Color'). Actual: British spellings ('Brand colour', 'Colours', 'Colour', 'appetising', 'neighbourhood', 'favourite') appear alongside US spellings ('Capitalize', 'Center').

![QA-098 — 08-validation.png](../images/m3/08-validation.png)

### QA-099 — Sites list lacks search, status filter (Live/Draft/Unpublished), sorting, pagination, and bulk delete
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Workspace site directory provides search by name/slug, status filter pills, sort order, pagination for large workspaces, and bulk actions. Actual: Flat unpaginated list with only Import and + New site buttons.

![QA-099 — 01-sites-1440.png](../images/m3/01-sites-1440.png)

### QA-100 — No unsaved changes navigation warning in Site Builder or Site Settings
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Navigating away or closing the tab while a save is in-flight, menu/theme edits are unsaved, or Site Settings is dirty prompts the user to confirm. Actual: Switching tabs, clicking Back, or closing the tab silently discards unsaved Settings, Theme, or Menu drafts without warning.

![QA-100 — 29-settings-saved.png](../images/m3/29-settings-saved.png)

### QA-101 — No close button or toggle for mobile/tablet right inspector drawer
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: When the right inspector opens as a fixed overlay at &lt;=1100px, a visible Close button lets users dismiss it and return to the canvas. Actual: `.side.right.open` has no close button or toggle control in the header.

![QA-101 — 49-builder-phone-layout.png](../images/m3/49-builder-phone-layout.png)

### QA-102 — No live font preview in Builder Theme panel
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Selecting a heading or body font previews immediately on the canvas before clicking Save theme. Actual: Changing font dropdowns does not update the canvas until Save theme reloads the full kit and canvas.

![QA-102 — 23-theme.png](../images/m3/23-theme.png)

### QA-103 — Per-site Forms panel lacks CSV export, search/filter, and delete submission actions
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Site owners can search/filter submissions by form/date/text, export submissions to CSV, and delete individual or spam submissions. Actual: Only a flat latest-100 table with a Spam toggle and 'Not spam' button is provided.

![QA-103 — 38-forms-overview.png](../images/m3/38-forms-overview.png)

### QA-104 — No keyboard focus traps or aria-modal attributes in Sites and Builder modals
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Open dialogs trap Tab focus inside the modal, set aria-modal='true', and restore focus to the trigger on close. Actual: Tabbing escapes behind the modal backdrop and aria-modal is omitted.

![QA-104 — 39-crm-config.png](../images/m3/39-crm-config.png)

### QA-105 — No loading indicator while SiteBuilderPage iframe initializes
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: A loading spinner or skeleton displays until the embedded builder iframe finishes loading. Actual: A blank white/gray flash appears while `/site-builder/index.html` boots and fetches site data.

![QA-105 — 11-builder-tablet.png](../images/m3/11-builder-tablet.png)

### QA-106 — No warning in Settings when site-wide noindex empties sitemap.xml
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Enabling 'Hide the whole site from search engines' clearly notes that /sitemap.xml will be empty. Actual: The sitemap hint right below the checkbox still implies the sitemap lists pages without indicating noindex empties it.

![QA-106 — 29-settings-saved.png](../images/m3/29-settings-saved.png)

<!-- VISUAL_GALLERY_END -->
