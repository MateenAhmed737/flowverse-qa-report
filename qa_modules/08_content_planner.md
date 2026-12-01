# Module 8 — Content Planner, Posts & Media (Deep QA Report)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Module 8 Step A — Real-UI QA (Content Planner, Posts & Media) (`codex/gpt-6.2-sol`)  
**Visual Pixel & Code Audit (Step B):** Module 8 Step B — Visual Pixel & Code Audit (Content Planner, Posts &... (`antigravity/gemini-4-neon`)  
**Summary Counts:** **14 Scenarios** (`11 PASS`, `3 FAIL`, `0 BLOCKED`) · **29 Screenshots Audited** · **27 Findings** (`9 Bug`, `5 Edge Case`, `7 UI/UX`, `6 Missing Feature` — `6 High`, `11 Med`, `9 Low`, `1 Nit`) · **4 Module 8 Hardcoded Branding Entries (`BR-45`–`BR-48`)**

---

## 1. Header & Coverage Scope

- **Routes Audited:** `/content` (`PlannerPage`: Month & Week views, `No date yet` tray, drag-and-drop rescheduling, `PlanDialog`), `/content/posts` (`PostsListPage`: search, status & channel filters), `/content/posts/new` & `/content/posts/:id` (`PostEditorPage`: channel guard, caption overrides, character/hashtag counters, `MediaPicker`, `GenerateDialog`, live Facebook/Instagram previews, review/approval workflow, duplicate & delete confirmation), and `/content/media` (`MediaPage`: upload validation, JPEG normalization, `media-detail` modal, AI image generation).
- **Viewports Tested:** Desktop (`1440×900`), Tablet (`768×1024`), Mobile (`390×844`).
- **Codebases Inspected:** `FlowgramIO-UI/src/features/content/(pages/{PlannerPage,PostsListPage,PostEditorPage,MediaPage}.tsx|components/{PlanDialog,MediaPicker,bits}.tsx|api.ts|styles.ts)`, `FlowgramIO-UI/src/features/sites/components/Dialog.tsx`, and `Flowgram-Core-GO-Services-Based-Engine/services/content/(main.go|go.mod|internal/{config/config.go,ai/ai.go,service/service.go,store/store.go,scheduler.go})`.
- **Test Tag Prefix & Retention Policy:** `[QA-M8-001]`, `[QA-M8-002]`, `qa-m8-square.jpg`, and AI draft `Coffee Brewing Tips` are **retained** cleanly in `Main` per the retention rule (*"Don't remove QA things from now on."*), while only the designated delete throwaways (`[QA-M8-DEL]` and `qa-m8-wide-del.jpg`) were deleted during Delete UI verification.

---

## 2. Complete 14-Scenario Real-UI Execution Log

| # | Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M8-01 | Planner Baseline | Month/Week views, no-channels banner, `localStorage` view persistence & 3-viewport layout (`/content`) | **PASS** | Planner loaded across `1440×900`/`768×1024`/`390×844` with `planner-no-channels` banner, prev/next/today navigation, and persisted `week` view across hard reload (`flowverse.content.view`). Flagged horizontal grid scroll on tablet/mobile (`QA-233`), wide collapsed rail (`QA-231`), and DST row math (`QA-230`). | [01-planner-1440.png](../images/m8/01-planner-1440.png), [01-planner-768.png](../images/m8/01-planner-768.png), [01-planner-390.png](../images/m8/01-planner-390.png), [02-planner-week.png](../images/m8/02-planner-week.png) |
| M8-02 | Media Library | 3-viewport empty state, non-image rejection & dual PNG upload -> JPEG persistence | **PASS** | Text upload failed `400` cleanly (flagged hardcoded brand error `'that is not an image FlowVerse can use (JPEG, PNG or GIF)'`, `BR-46`). Both PNGs converted/persisted as `qa-m8-square.jpg` (`600×600`) and `qa-m8-wide-del.jpg` (`1000×200`) across reload. Flagged severe `390px` sidebar crush (`QA-231`) and `8000×8000` decompression bomb/EXIF risk (`QA-222`). | [03-media-1440.png](../images/m8/03-media-1440.png), [03-media-768.png](../images/m8/03-media-768.png), [03-media-390.png](../images/m8/03-media-390.png), [04-media-uploaded.png](../images/m8/04-media-uploaded.png) |
| M8-03 | Media Detail | Wide aspect warning (`1000×200`), Copy address & throwaway deletion | **PASS** | `media-detail` showed `'Instagram won't take this shape'`, Copy address succeeded, and `qa-m8-wide-del.jpg` was deleted while `qa-m8-square.jpg` stayed. Flagged unconfirmed immediate deletion stripping scheduled/published posts (`QA-221`) and missing clipboard `.catch()` (`QA-226`). | [05-media-detail-dialog.png](../images/m8/05-media-detail-dialog.png) |
| M8-04 | AI Image Gen | Blank prompt guard, shape picker, crop hint & Square generation | **FAIL** | Blank prompt disabled Generate, Tall `2:3` crop hint displayed properly, **but** submitting Square `1:1` returned HTTP `400`: `"the image API answered 400: The model 'gpt-image-1' does not exist."` due to hardcoded `gpt-image-1` and missing image model config for OpenRouter credentials (`QA-217`). | [06-generate-dialog.png](../images/m8/06-generate-dialog.png), [07-generate-result.png](../images/m8/07-generate-result.png) |
| M8-05 | Post Editor | Create `[QA-M8-001]` with `<Test> & "Quotes"`, FB/IG overrides, live previews & hashtag count | **PASS** | Saved literal chars, platform overrides, schedule `2026-12-02T10:00`, and link cleanly with live FB/IG previews across hard reload. Flagged Instagram `32 / 30 hashtags` staying muted gray (`QA-225`) and severe `390px` horizontal clipping (`QA-231`). | [08-post-editor-1440.png](../images/m8/08-post-editor-1440.png), [08-post-editor-390.png](../images/m8/08-post-editor-390.png), [09-post-previews.png](../images/m8/09-post-previews.png) |
| M8-06 | Media Picker | Attach retained `qa-m8-square.jpg` (`Use 1 image`) & verify previews + reload | **PASS** | `MediaPicker` loaded `qa-m8-square.jpg`, updated both FB and IG previews immediately, and persisted `'Images (1/10)'` cleanly across hard reload. | [10-media-picker.png](../images/m8/10-media-picker.png), [11-post-with-media.png](../images/m8/11-post-with-media.png) |
| M8-07 | Review Lifecycle | `Draft` -> `In review` -> `Approved`, channel guard, edit-revert-to-draft & re-approve | **PASS** | Approval workflow persisted across reloads, `'Choose at least one channel.'` disabled `Publish now` & `Schedule`, editing an approved post reverted it cleanly to `Draft`, and `[QA-M8-001]` was re-approved cleanly (`QA-223` notes scheduler race in backend). | [12-post-in-review.png](../images/m8/12-post-in-review.png), [13-post-approved.png](../images/m8/13-post-approved.png), [14-post-reverted-draft.png](../images/m8/14-post-reverted-draft.png) |
| M8-08 | Duplicate & Delete | Duplicate to `[QA-M8-002]` (`Draft`, blank schedule) & delete throwaway `[QA-M8-DEL]` | **PASS** | Duplicated post opened with `(copy)` suffix and empty schedule (renamed & kept as `[QA-M8-002] Undated QA Copy`); throwaway duplicate `[QA-M8-DEL]` deleted via confirmation dialog while `[QA-M8-002]` remained. | [15-post-delete-confirm.png](../images/m8/15-post-delete-confirm.png) |
| M8-09 | Planner DnD | Calendar chips, `No date yet` tray, 2 drag-and-drop reschedules & day quick-add (`?date=`) | **PASS** | Both DnD drops (`text/plain`) persisted across hard reload (moving `[QA-M8-001]` to `2026-12-03T10:00` and restoring `[QA-M8-002]` to undated), and clicking `+` opened `/content/posts/new?date=2026-12-04` prefilled `10:00`. Verified the 4 CDP exceptions came from external Chrome extension `eppiocemhmnlbhjplcgkofciiegomcon`, not FlowVerse. | [16-planner-with-posts.png](../images/m8/16-planner-with-posts.png), [17-planner-after-drag.png](../images/m8/17-planner-after-drag.png) |
| M8-10 | AI Plan | `Plan with AI` 7-day text-only plan (`1/week`) generating persisted Draft (`Coffee Brewing Tips`) | **PASS** | Blank business brief kept submit disabled; 7-day text-only plan created `'Coffee Brewing Tips'` (`Nov 29, 2026, 10:00 AM`, `Draft`) with clean singular banner `'Planned 1 draft post...'`. Logged weeks-estimate mismatch/inverted-date bug (`QA-227`), empty-channels FB/IG variant drop (`QA-224`), and SSRF risk (`QA-218`). | [18-plan-dialog.png](../images/m8/18-plan-dialog.png), [19-plan-result.png](../images/m8/19-plan-result.png) |
| M8-11 | Posts List | `/content/posts` search, status/channel filters & 3-viewport layout | **PASS** | Search and status filters returned exact subsets and empty-state copy across desktop/tablet/mobile. Logged full-width vertical stacking of `<select>` controls (`QA-234`), non-URL-persisted filters reset on reload (`QA-235`), and `500`-item cap (`QA-240`). | [20-posts-list-1440.png](../images/m8/20-posts-list-1440.png), [20-posts-list-768.png](../images/m8/20-posts-list-768.png), [20-posts-list-390.png](../images/m8/20-posts-list-390.png), [21-posts-filtered.png](../images/m8/21-posts-filtered.png) |
| M8-12 | Navigation & 404 | Unsaved Post Editor navigation guard & invalid post UUID error UI | **FAIL** | Editing `[QA-M8-001]` title and clicking `Posts` navigated away with zero warning and silently discarded unsaved edits (`QA-219`), while `/content/posts/0000...` showed raw lowercase `'not found'` with no recovery CTA (`QA-232`). | [22-invalid-post-route.png](../images/m8/22-invalid-post-route.png) |
| M8-13 | Modals & Escape | `Escape` dismissal across all 5 Content dialogs & native dialog check | **FAIL** | Zero native browser dialogs (`alert`/`confirm`/`prompt`) fired, **but** trusted `Escape` events failed to close all 5 focused dialogs (`PlanDialog`, `MediaPicker`, `post-delete-confirm`, `GenerateDialog`, `media-detail`) because `Dialog.tsx` lacks a `keydown` handler (`QA-220`). | Verified in `ui_findings.json` & `Dialog.tsx` |
| M8-14 | Hygiene & Branding | Console/network audit, branding inventory, retained fixtures & tab cleanup | **PASS** | Verified retained `[QA-M8-001]`, `[QA-M8-002]`, `qa-m8-square.jpg`, and AI draft `Coffee Brewing Tips`; confirmed throwaways deleted; zero posts published (`fixturesPublished: 0`); dedicated Chrome QA tab closed (`tabClosed: true`). | Verified in `ui_findings.json` & code audit |

---

## 3. Functional Bugs & Edge Cases (`QA-217`–`QA-230`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-217 | Bug | **High** | AI Image Generation Fails with HTTP 400 Due to Hardcoded `gpt-image-1` Model and Non-Image OpenAI-Compatible Credentials | `M8-04`: Open `/content/media` -> `Generate` -> enter prompt -> `Square 1:1` -> `Generate`. | **Expected:** Allows selecting a compatible image model/provider or filters credentials to image-capable ones.<br>**Actual:** Returns HTTP `400`: `"the image API answered 400: The model 'gpt-image-1' does not exist."` | `POST /api/content/media/generate 400` | `services/content/internal/config/config.go:56`; `service.go:706-710,747-749,936`; `ai.go:201-213`; `bits.tsx:111-205` | [06-generate-dialog.png](../images/m8/06-generate-dialog.png), [07-generate-result.png](../images/m8/07-generate-result.png) |
| QA-218 | Bug | **High** | Unrestricted SSRF in Content Service AI/Store HTTP Client (Store Sync, AI Base URLs, and Product/Generated Image Fetch) | `M8-04` / `M8-10`: Code audit of `services/content/internal/ai/ai.go`. | **Expected:** Outbound fetches & redirects resolve DNS and block loopback, private, link-local, and internal IPs.<br>**Actual:** Raw `http.Client` only checks `http`/`https` scheme and non-empty host on `shopUrl`, `siteUrl`, `baseUrl`, `resp.Data[0].URL`, and `prod.ImageURL`. | Code audit verified | `services/content/internal/ai/ai.go:104-167,211-212,226-227,329,345,409-414,448-450,480-486` (`service.go:939`) | — |
| QA-219 | Bug | **High** | Unsaved Post Editor Changes Are Silently Discarded on Navigation | `M8-12`: Open `[QA-M8-001]`, modify title without saving, and click `Posts` sidebar link. | **Expected:** Prompt confirmation before discarding unsaved edits.<br>**Actual:** Navigates immediately with no warning and loses unsaved changes. | `beforeunload` / `useBlocker` absent | `FlowgramIO-UI/src/features/content/pages/PostEditorPage.tsx:138` | — |
| QA-220 | Bug | **Medium** | `Escape` Key Ignored Across All Five Content Dialogs (Missing Keyboard Dismissal & Modal Accessibility) | `M8-13`: Focus `PlanDialog`, `MediaPicker`, `post-delete-confirm`, `GenerateDialog`, or `media-detail` and press `Escape`. | **Expected:** `Escape` closes the open dialog and restores focus.<br>**Actual:** All 5 dialogs ignored trusted `Escape` events; zero `aria-modal` or focus trap. | Verified in `M8-13` | `FlowgramIO-UI/src/features/sites/components/Dialog.tsx:13-46` | [05-media-detail-dialog.png](../images/m8/05-media-detail-dialog.png), [18-plan-dialog.png](../images/m8/18-plan-dialog.png) |
| QA-221 | Bug | **Medium** | Media Delete Executes Immediately Without Confirmation and Silently Strips Images from Scheduled/Published Posts | `M8-03`: Open media detail modal and click red `Delete`. | **Expected:** Require confirmation showing post usage count and guard scheduled/published posts.<br>**Actual:** Immediately deletes asset and executes `array_remove(media_ids, $2)` across all post states. | `DELETE /api/content/media/:id 200` (no prompt) | `FlowgramIO-UI/src/features/content/pages/MediaPage.tsx:106` & `services/content/internal/store/store.go:118-138` | [05-media-detail-dialog.png](../images/m8/05-media-detail-dialog.png) |
| QA-222 | Bug | **High** | Image Upload Decompression Bomb / Memory DoS in `PrepareImage()` (`512MB+` RAM per `50KB` PNG) & Unstripped JPEG EXIF | `M8-02`: Audit `PrepareImage()` in `services/content/internal/ai/ai.go`. | **Expected:** Enforce safe pixel budget before decode and strip EXIF/GPS metadata on JPEGs.<br>**Actual:** `8000×8000` (`64MP`) allocates `~512MB+` across `Decode` + `NewRGBA`, and raw JPEGs retain EXIF/GPS publicly at `/media/{key}/{name}`. | Code audit verified | `services/content/internal/ai/ai.go:64-82` | — |
| QA-223 | Bug | **Medium** | Multi-Replica Scheduler Race in `DuePosts()` Can Reset Active Publication Leases; Missing `srv.Wait()` Orphans `generating=true` Jobs | `M8-07` / `M8-09`: Audit scheduler & shutdown lifecycle in content service. | **Expected:** Atomic `scheduled -> publishing` transition (`FOR UPDATE SKIP LOCKED` / `WHERE status='scheduled'`) and drain in-flight jobs on shutdown.<br>**Actual:** Concurrent ticks can reset `ClaimJobs` leases via `ON CONFLICT DO UPDATE`; omitted `srv.Wait()` leaves `generating=true` stuck. | Code audit verified | `services/content/internal/store/store.go:441-463`; `main.go:83-86`; `service.go:920-952` | — |
| QA-224 | Bug | **Medium** | AI `PlanPosts` Silently Discards Facebook and Instagram Caption Variants When No Channels Are Connected | `M8-10`: Run `Plan with AI` before connecting channels. | **Expected:** Save both generated FB and IG variants onto draft posts.<br>**Actual:** `platforms` map remains empty when `channelIds` is empty, dropping `pl.Facebook` & `pl.Instagram`. | `POST /api/content/plan 200` dropped variants | `services/content/internal/service/service.go:795-811,867-872` | [19-plan-result.png](../images/m8/19-plan-result.png) |
| QA-225 | Bug | **Medium** | Instagram Hashtag Over-Limit Counter Does Not Turn Red When Exceeding 30 Hashtags | `M8-05`: Enter `32` hashtags in Instagram caption tab. | **Expected:** Counter turns red when hashtag count > `30`.<br>**Actual:** `181 / 2,200 · 32 / 30 hashtags` stayed muted gray (`rgb(98, 107, 120)`). | Computed color `rgb(98, 107, 120)` | `FlowgramIO-UI/src/features/content/pages/PostEditorPage.tsx:363-369` | — |
| QA-226 | Edge Case | **Low** | Unhandled Clipboard Promise Rejection & Stale `copied` State in `MediaPage` Copy Address | `M8-03`: Click Copy address in insecure/denied clipboard context or switch items. | **Expected:** Catch promise failures cleanly and reset `copied` on item switch.<br>**Actual:** `writeText().then(...)` has no `.catch()` and shares `copied` across items. | Code audit verified | `FlowgramIO-UI/src/features/content/pages/MediaPage.tsx:122` | [05-media-detail-dialog.png](../images/m8/05-media-detail-dialog.png) |
| QA-227 | Edge Case | **Low** | `PlanDialog` Weeks Estimate Mismatches Backend Formula, Lacks Client `end < start` Check & Pluralization (`'About 1 posts'`) | `M8-10`: Inspect footer estimate for `12/01–12/31` (`About 15 posts`) and `end < start`. | **Expected:** Match backend truncating division, guard `end >= start` inline, and singularize `1 post`.<br>**Actual:** `Math.round()` over-counts by up to 1 week, clamps inverted dates to `1`, and shows `'About 1 posts'`. | Observed in `M8-10` | `FlowgramIO-UI/src/features/content/components/PlanDialog.tsx:54,81` vs `ai.go:263` | [18-plan-dialog.png](../images/m8/18-plan-dialog.png) |
| QA-228 | Edge Case | **Low** | Read-Only Users See Clickable `'Duplicate'` Button on Published/Publishing Posts | `M8-08`: Code audit of `PostEditorPage.tsx` `edit.allowed` checks. | **Expected:** Hide/disable `Duplicate` when `!edit.allowed` even if `locked`.<br>**Actual:** Line `283-285` renders `Duplicate` whenever `post && locked` without `edit.allowed`. | Code audit verified | `FlowgramIO-UI/src/features/content/pages/PostEditorPage.tsx:283-285` | — |
| QA-229 | Edge Case | **Low** | Raw Anchor Links (`<a href>`) Trigger Full-Page Reloads in `PlanDialog`, `GenerateDialog`, and `ChannelPicker` | `M8-04` / `M8-10`: Click credentials or channels links inside modals/editor. | **Expected:** SPA `<Link>` navigation (or new tab) preserving app state.<br>**Actual:** Raw `<a href>` wipes unsaved post/modal state. | Code audit verified | `PlanDialog.tsx:92`; `bits.tsx:28,157` | [08-post-editor-1440.png](../images/m8/08-post-editor-1440.png), [18-plan-dialog.png](../images/m8/18-plan-dialog.png) |
| QA-230 | Edge Case | **Low** | DST Fall-Back Off-by-One Row Calculation in Planner Month Grid | `M8-01`: Open Month view spanning a 25-hour DST fall-back day. | **Expected:** `Math.round()` day delta avoids spurious 6th calendar week.<br>**Actual:** `Math.ceil((35.0416)/7)*7` yields `42` days unnecessarily. | Code audit verified | `FlowgramIO-UI/src/features/content/pages/PlannerPage.tsx:61` | — |

---

## 4. Pixel-Level UI/UX Polish Audit (`QA-231`–`QA-237`)

### Visual Review Highlights Across All 29 Screenshots
- **Mobile (`390×844` — `01-planner-390.png`, `03-media-390.png`, `08-post-editor-390.png`, `20-posts-list-390.png`):** `PostsListPage` renders cleanly with a compact `~56px` rail, **but** on `MediaPage` and `PostEditorPage` the collapsed icon rail stayed `~190px` wide (~49% of the `390px` viewport), crushing empty-state text to 1–2 words per line and clipping Post Editor tabs/inputs horizontally with a scrollbar (`QA-231`). Month view toolbar wrapped across rows and clipped Thu–Sun into internal scroll (`QA-233`).
- **Tablet (`768×1024` — `01-planner-768.png`, `03-media-768.png`, `20-posts-list-768.png`):** Month calendar (`min-w-[42rem]`) overflowed container width with post chips crushed to `~32px` (`QA-233`), and the collapsed sidebar occupied `~190px`–`220px` (`QA-231`).
- **Desktop (`1440×900` & modals — 22 captures):** Editor previews, `MediaPicker`, approval badges, confirmation dialog, and planner chips align cleanly at `1440px`, marred by full-width vertically stacked `<select>` filters (`QA-234`), unpersisted list filters (`QA-235`), raw lowercase `'not found'` + UUID breadcrumb on invalid posts (`QA-232`), temporary sidebar label clipping after resizes (`QA-236`), `'that is not an image FlowVerse can use...'` (`BR-46`), and hardcoded `flowverse.content.view` (`BR-45`).

| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-231 | **High** | Mobile/Tablet Sidebar Retains `~190px` Width on Media and Post Editor, Causing Severe Horizontal Clipping at `390px` | `MediaPage` & `PostEditorPage` at `390×844` and Planner/Posts at `768×1024`. | `PostEditorPage.tsx:261,315`; `MediaPage.tsx:46` & shared sidebar shell | [03-media-390.png](../images/m8/03-media-390.png), [08-post-editor-390.png](../images/m8/08-post-editor-390.png), [01-planner-768.png](../images/m8/01-planner-768.png) |
| QA-232 | **Medium** | Invalid Post UUID Route Shows Raw Lowercase `'not found'` Error Without Recovery CTA | Navigate to `/content/posts/00000000-0000-0000-0000-000000000000`. | `PostEditorPage.tsx:243` (`services/content/internal/store/store.go:20`, `service.go:87`) | [22-invalid-post-route.png](../images/m8/22-invalid-post-route.png) |
| QA-233 | **Medium** | Planner Calendar Requires Horizontal Scrolling on Tablet/Mobile and Offers No Non-Drag Reschedule Affordance | Open `/content` at `768×1024` / `390×844` or via keyboard/touch. | `FlowgramIO-UI/src/features/content/pages/PlannerPage.tsx:179-180,272` | [01-planner-768.png](../images/m8/01-planner-768.png), [01-planner-390.png](../images/m8/01-planner-390.png) |
| QA-234 | **Low** | Posts List Filter Dropdowns Stack Vertically at Full Width Due to Tailwind Class Conflict | Open `/content/posts` at `1440×900` / `768×1024`. | `PostsListPage.tsx:57-74` & `styles.ts:4` (`w-full` overrides `w-auto`) | [20-posts-list-1440.png](../images/m8/20-posts-list-1440.png), [21-posts-filtered.png](../images/m8/21-posts-filtered.png) |
| QA-235 | **Low** | Posts List Filters Are Not Synced to URL Query Params and Reset on Reload | Filter `/content/posts` by status/search and hard reload. | `FlowgramIO-UI/src/features/content/pages/PostsListPage.tsx:18-21` | [21-posts-filtered.png](../images/m8/21-posts-filtered.png) |
| QA-236 | **Nit** | Sidebar Label Clipping During/After Viewport Resize | Restore `1440×900` immediately after `390×844` capture. | Shared sidebar transition (`Con...`, `Planr`, `Medi`) | [02-planner-week.png](../images/m8/02-planner-week.png), [09-post-previews.png](../images/m8/09-post-previews.png) |
| QA-237 | **Low** | Hardcoded `FlowVerse` / `Flowgram` branding across Content storage key, image-validation error, env config & Go module path (`BR-45`–`BR-48`) | Non-image upload on `/content/media`, `localStorage`, and `services/content` source. | `PlannerPage.tsx:21`; `ai.go:62`; `config.go:18-19,52`; `go.mod:1` | [01-planner-1440.png](../images/m8/01-planner-1440.png), [03-media-1440.png](../images/m8/03-media-1440.png) |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-238`–`QA-243`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|
| QA-238 | **High** | Media Library Search, Filtering, Rename, Usage Tracking (`'Used in N Posts'`), and Bulk Delete | Search by filename/prompt, filter Uploaded vs AI, rename assets, warn/list referencing posts before deletion, and multi-select bulk delete. | `FlowgramIO-UI/src/features/content/pages/MediaPage.tsx:16-133` & `services/content/internal/store/store.go:63-81` |
| QA-239 | **Medium** | Carousel Image Reordering in Post Editor | Drag-and-drop or move left/right controls to reorder attached carousel images (`1..10`) without removing and re-picking them. | `FlowgramIO-UI/src/features/content/pages/PostEditorPage.tsx:399-417` |
| QA-240 | **Medium** | Posts List Pagination, Sorting, Quick Actions (Duplicate/Delete/Status), and Bulk Operations | Server pagination beyond the silent `500` limit, sort options, row-level quick actions, and bulk status/delete controls. | `PostsListPage.tsx:33,84-109` & `services/content/internal/store/store.go:269-275` |
| QA-241 | **Medium** | Video / Reels / Stories Support and Additional Social Platforms | Short-form video uploads (`MP4`/`MOV`), first-comment scheduling, and additional platforms beyond FB/IG (LinkedIn, X, TikTok). | `FlowgramIO-UI/src/features/content/api.ts:12,133` & `services/content/internal/ai/ai.go:50-83` |
| QA-242 | **Medium** | Collaborative Review Comments, Rejection Feedback, and Approval History | Reviewer comments, rejection reasons (`In review` -> `Draft`), and full submission/approval audit history. | `PostEditorPage.tsx:246-252` & `services/content/db/schema/000001_content.up.sql:25-49` |
| QA-243 | **Low** | Configurable AI Image Model Selection and Provider Capability Detection | Per-request/per-credential image model selection and provider capability detection instead of hardcoded `gpt-image-1`. | `FlowgramIO-UI/src/features/content/components/bits.tsx:111-205` & `service.go:706-710,733-758` |

---

## 6. Hardcoded Branding Inventory (`BR-45`–`BR-48`)

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-45 | Module 8 (`localStorage` Key) | `const VIEW_KEY = "flowverse.content.view";` | `FlowgramIO-UI/src/features/content/pages/PlannerPage.tsx:21` | [01-planner-1440.png](../images/m8/01-planner-1440.png) |
| BR-46 | Module 8 (Media Upload Validation Error) | `return Prepared{}, fail("that is not an image FlowVerse can use (JPEG, PNG or GIF)")` | `Flowgram-Core-GO-Services-Based-Engine/services/content/internal/ai/ai.go:62` | [03-media-1440.png](../images/m8/03-media-1440.png) |
| BR-47 | Module 8 (Content Service Config) | `FlowverseURL string \`mapstructure:"FLOWVERSE_URL"\`` | `Flowgram-Core-GO-Services-Based-Engine/services/content/internal/config/config.go:18,19,52` | — |
| BR-48 | Module 8 (Content Go Module Path) | `module github.com/RedFC/Flowgram-Core-GO-Services-Based-Engine/services/content` | `Flowgram-Core-GO-Services-Based-Engine/services/content/go.mod:1` | — |

---

## 7. Fixture Retention & Hygiene Verification

- **Retained QA Fixtures (per instruction *"Don't remove QA things from now on."*):**
  - `[QA-M8-001] Launch Post <Test> & "Quotes"` (`/content/posts/fcd1f691-c9e0-4bc5-a188-5667d49f30ee`, **Approved**, `2026-12-03T10:00`, with attached `qa-m8-square.jpg`).
  - `[QA-M8-002] Undated QA Copy` (`/content/posts/a0a52260-4dfa-4dce-bf52-a506095d4614`, **Draft**, undated).
  - `qa-m8-square.jpg` retained in Media Library (`/content/media`).
  - AI-generated draft `Coffee Brewing Tips` (`/content/posts/931d0eb8-cf03-47d3-81ce-c2a13623b34c`, **Draft**, `Nov 29, 2026, 10:00 AM`).
- **Deleted Throwaways & Tab Hygiene:** Only the two designated delete throwaways (`[QA-M8-DEL]` post duplicate and `qa-m8-wide-del.jpg` wide upload) were deleted; zero posts published (`fixturesPublished: 0`), dedicated Chrome QA tab closed cleanly (`tabClosed: true`, `qaTabsRemaining: []`), and zero repository files modified.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **21 / 27** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-217 — AI Image Generation Fails with HTTP 400 Due to Hardcoded 'gpt-image-1' Model and Non-Image OpenAI-Compatible Credentials
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Image generation either allows selecting a compatible image model/provider or filters credentials to those supporting /images/generations, resolving cleanly without a 400 model-not-found error. Actual: POST /api/content/media/generate returns HTTP 400 with "the image API answered 400: The model 'gpt-image-1' does not exist." when using the workspace's OpenRouter OpenAI-compatible credential.

![QA-217 — 06-generate-dialog.png](../images/m8/06-generate-dialog.png)
![QA-217 — 07-generate-result.png](../images/m8/07-generate-result.png)

### QA-220 — Escape Key Ignored Across All Five Content Dialogs (Missing Keyboard Dismissal & Modal Accessibility)
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Pressing Escape dismisses the topmost open dialog and returns focus to the triggering control. Actual: Trusted Escape key events reached all five focused dialogs and none dismissed.

![QA-220 — 05-media-detail-dialog.png](../images/m8/05-media-detail-dialog.png)
![QA-220 — 06-generate-dialog.png](../images/m8/06-generate-dialog.png)
![QA-220 — 10-media-picker.png](../images/m8/10-media-picker.png)
![QA-220 — 15-post-delete-confirm.png](../images/m8/15-post-delete-confirm.png)
![QA-220 — 18-plan-dialog.png](../images/m8/18-plan-dialog.png)

### QA-221 — Media Delete Executes Immediately Without Confirmation and Silently Strips Images from Scheduled/Published Posts
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Deleting a media asset requires explicit confirmation (warning how many posts reference it) and prevents or guards against breaking scheduled/publishing/published posts. Actual: One click immediately deletes the media item and strips it from every post in the workspace, potentially causing scheduled Instagram posts to fail at publish time or altering published post records.

![QA-221 — 05-media-detail-dialog.png](../images/m8/05-media-detail-dialog.png)

### QA-224 — AI PlanPosts Silently Discards Facebook and Instagram Caption Variants When No Channels Are Connected
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: When planning before connecting channels (empty `channelIds`), both Facebook and Instagram variants generated by the AI should be saved on the draft posts. Actual: Only the generic `caption` is saved; `facebookCaption` and `instagramCaption` generated by the model are silently discarded.

![QA-224 — 19-plan-result.png](../images/m8/19-plan-result.png)

### QA-226 — Unhandled Clipboard Promise Rejection in MediaPage Copy Address Button
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Handle clipboard errors gracefully (`.catch()`) with fallback feedback and reset `copied` state when `open` changes. Actual: Missing `.catch()` allows unhandled rejection on clipboard failure.

![QA-226 — 05-media-detail-dialog.png](../images/m8/05-media-detail-dialog.png)

### QA-227 — PlanDialog Weeks Estimate Mismatches Backend Formula and Lacks Client-Side End < Start Date Validation
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: UI and backend use the same week/post calculation, validate `end >= start` inline before submission, and pluralize 'post'/'posts' properly. Actual: UI over-estimates post count by up to 1 week and allows submitting inverted date ranges.

![QA-227 — 18-plan-dialog.png](../images/m8/18-plan-dialog.png)

### QA-228 — Read-Only Users See Clickable 'Duplicate' Button on Published/Publishing Posts
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Hide or disable 'Duplicate' when `!edit.allowed` regardless of whether the post is locked/published. Actual: Viewers without `content:Update` permission see an enabled Duplicate button on published posts that fails on click.

![QA-228 — 16-post-publish-result.png](../images/live_meta/16-post-publish-result.png)

### QA-229 — Raw Anchor Links (<a href>) Trigger Full-Page Reloads in PlanDialog, GenerateDialog, and ChannelPicker
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Use SPA `<Link>` navigation (or open in new tab) to avoid full-page reloads and state loss. Actual: Clicking these links reloads the entire SPA, wiping any in-progress post or modal state.

![QA-229 — 08-post-editor-1440.png](../images/m8/08-post-editor-1440.png)
![QA-229 — 18-plan-dialog.png](../images/m8/18-plan-dialog.png)

### QA-231 — Mobile/Tablet Sidebar Retains ~190px Width on Media and Post Editor, Causing Severe Horizontal Clipping at 390px
**Category:** UI/UX · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: At 390px/768px, the module sidebar collapses to a compact ~56px rail or slide-over drawer so the Post Editor and Media page have full usable width with zero horizontal overflow. Actual: In 03-media-390.png and 08-post-editor-390.png, the icon-only sidebar occupies ~190px (~49% of the screen), clipping Post Editor inputs/tabs off-screen with a horizontal scrollbar and crushing Media empty-state text to 1-2 words per line.

![QA-231 — 01-planner-768.png](../images/m8/01-planner-768.png)
![QA-231 — 03-media-390.png](../images/m8/03-media-390.png)
![QA-231 — 08-post-editor-390.png](../images/m8/08-post-editor-390.png)
![QA-231 — 20-posts-list-768.png](../images/m8/20-posts-list-768.png)

### QA-232 — Invalid Post UUID Route Shows Raw Lowercase 'not found' Error Without Recovery CTA
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Display a styled 404 empty state ('Post not found', brief explanation, and a 'Back to Posts' / 'Back to Planner' button) and a friendly breadcrumb label instead of the raw UUID. Actual: Page renders only a red box with lowercase 'not found' and the raw UUID '00000000-0000-0000-0000-000000000000' in the breadcrumb.

![QA-232 — 22-invalid-post-route.png](../images/m8/22-invalid-post-route.png)

### QA-233 — Planner Calendar Requires Horizontal Scrolling on Tablet/Mobile and Offers No Non-Drag Reschedule Affordance
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Provide a responsive agenda/list or 3-day view on mobile/tablet viewports and a keyboard/touch-accessible way to move posts between days. Actual: Fixed `min-w-[42rem]` (Month) and `min-w-[56rem]` (Week) force horizontal scrolling at 768px and 390px, and HTML5 drag-and-drop cannot be operated via keyboard or mobile touch.

![QA-233 — 01-planner-768.png](../images/m8/01-planner-768.png)
![QA-233 — 01-planner-390.png](../images/m8/01-planner-390.png)

### QA-234 — Posts List Filter Dropdowns Stack Vertically at Full Width Due to Tailwind Class Conflict
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Search input, Status dropdown, and Channel dropdown sit inline on one horizontal toolbar row on desktop. Actual: `field` includes `w-full` (from `inputCls`), which overrides `w-auto` on both `<select>` elements, forcing them to stretch full-width and stack into three rows.

![QA-234 — 20-posts-list-1440.png](../images/m8/20-posts-list-1440.png)
![QA-234 — 20-posts-list-768.png](../images/m8/20-posts-list-768.png)
![QA-234 — 21-posts-filtered.png](../images/m8/21-posts-filtered.png)

### QA-235 — Posts List Filters Are Not Synced to URL Query Params and Reset on Reload
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Persist search query, status, and channel filters in URL search params (`useSearchParams`) so reloads, back-navigation from a post, and shared links preserve active filters. Actual: Filters live only in local `useState` and reset to blank on reload or navigation.

![QA-235 — 21-posts-filtered.png](../images/m8/21-posts-filtered.png)

### QA-236 — Sidebar Label Clipping During/After Viewport Resize
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Sidebar cleanly restores full width and text labels when returning to desktop width. Actual: Labels appear clipped ('Con...', 'Planr', 'Medi') in 02-planner-week.png and 09-post-previews.png.

![QA-236 — 02-planner-week.png](../images/m8/02-planner-week.png)
![QA-236 — 09-post-previews.png](../images/m8/09-post-previews.png)

### QA-237 — Hardcoded FlowVerse / Flowgram branding in Content Planner storage key, image-validation error, env config, and Go module path (BR-45–BR-48)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Brand strings, storage prefixes, error messages, and config keys are white-labelable/configurable without hardcoded FlowVerse/Flowgram names. Actual: End-user error returns 'that is not an image FlowVerse can use (JPEG, PNG or GIF)', PlannerPage stores 'flowverse.content.view', config uses FLOWVERSE_URL, and go.mod uses Flowgram module path.

![QA-237 — 01-planner-1440.png](../images/m8/01-planner-1440.png)
![QA-237 — 03-media-1440.png](../images/m8/03-media-1440.png)

### QA-238 — Media Library Search, Filtering, Rename, Usage Tracking ('Used in N Posts'), and Bulk Delete
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Content media libraries should allow searching by filename/prompt, filtering by source (Uploaded vs AI), renaming assets, seeing which posts reference an asset before deletion, and multi-selecting for bulk deletion. Actual: Media Library Search, Filtering, Rename, Usage Tracking ('Used in N Posts'), and Bulk Delete is not available.

![QA-238 — 03-media-1440.png](../images/m8/03-media-1440.png)
![QA-238 — 05-media-detail-dialog.png](../images/m8/05-media-detail-dialog.png)

### QA-239 — Carousel Image Reordering in Post Editor
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Posts support up to 10 images with numbered badges (1..10), but users cannot drag or move images left/right to change carousel order without removing and re-picking them. Actual: Carousel Image Reordering in Post Editor is not available.

![QA-239 — 11-post-with-media.png](../images/m8/11-post-with-media.png)

### QA-240 — Posts List Pagination, Sorting, Quick Actions (Duplicate/Delete/Status), and Bulk Operations
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: PostsListPage silently caps results at `limit: 500` with no pagination/load-more indicator, no sort selector (e.g. newest/scheduled/status), no row-level Delete/Duplicate actions, and no bulk status/delete operations. Actual: Posts List Pagination, Sorting, Quick Actions (Duplicate/Delete/Status), and Bulk Operations is not available.

![QA-240 — 20-posts-list-1440.png](../images/m8/20-posts-list-1440.png)

### QA-241 — Video / Reels / Stories Support and Additional Social Platforms
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Modern social content planners support short-form video (MP4/MOV for Reels/Stories), first-comment scheduling, and major networks beyond Facebook/Instagram (e.g., LinkedIn, X, TikTok). Actual: Video / Reels / Stories Support and Additional Social Platforms is not available.

![QA-241 — 08-post-editor-1440.png](../images/m8/08-post-editor-1440.png)

### QA-242 — Collaborative Review Comments, Rejection Feedback, and Approval History
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Approval workflows ('In review' -> 'Approved' or 'Back to draft') should record reviewer comments/rejection reasons and an audit timeline of who submitted, edited, or approved a post. Actual: Collaborative Review Comments, Rejection Feedback, and Approval History is not available.

![QA-242 — 12-post-in-review.png](../images/m8/12-post-in-review.png)
![QA-242 — 13-post-approved.png](../images/m8/13-post-approved.png)

### QA-243 — Configurable AI Image Model Selection and Provider Capability Detection
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Workspaces using OpenAI-compatible gateways (OpenRouter, Azure, Together, etc.) need a configurable image model field (or per-credential model setting) rather than a hardcoded 'gpt-image-1' default. Actual: Configurable AI Image Model Selection and Provider Capability Detection is not available.

![QA-243 — 06-generate-dialog.png](../images/m8/06-generate-dialog.png)

### Code / API Audit Findings (No UI Screenshot)

- **QA-218** (*Bug*, **High**): Unrestricted SSRF in Content Service AI/Store HTTP Client (Store Sync, AI Base URLs, and Product/Generated Image Fetch)
- **QA-219** (*Bug*, **High**): Unsaved Post Editor Changes Are Silently Discarded on Navigation
- **QA-222** (*Bug*, **High**): Image Upload Decompression Bomb / Memory DoS in PrepareImage() (512MB+ RAM per 50KB PNG)
- **QA-223** (*Bug*, **Medium**): Multi-Replica Scheduler Race in DuePosts() Can Reset Active Publication Leases and Cause Duplicate Publishing
- **QA-225** (*Bug*, **Medium**): Instagram Hashtag Over-Limit Counter Does Not Turn Red When Exceeding 30 Hashtags
- **QA-230** (*Edge Case*, **Low**): DST Fall-Back Off-by-One Row Calculation in Planner Month Grid

<!-- VISUAL_GALLERY_END -->
