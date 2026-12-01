# Module 2 — Forms & Funnels (Deep QA Report)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Module 2 Step A — Real-UI QA (Forms & Funnels) (`codex/gpt-6.2-sol`) + coordinator live Gmail check (`gmail_check.json`)  
**Visual Pixel & Code Audit (Step B):** Module 2 Step B — Visual Pixel & Code Audit (Forms & Funnels) (`antigravity/gemini-4-neon`)  
**Summary Counts:** **24 Scenarios** (`17 PASS`, `6 FAIL`, `1 BLOCKED`) · **43 Screenshots Audited** · **37 Findings** (`11 Bug`, `8 Edge Case`, `11 UI/UX`, `7 Missing Feature` — `4 High`, `19 Medium`, `13 Low`, `1 Nit`) · **6 Hardcoded Branding Entries** (`BR-07`–`BR-12`)

---

## 1. Header & Coverage Scope

- **Routes Audited:** `/forms`, `/forms/:id` (`Build`, `Settings`, `Share`, `Answers` + `Spam` tab, `Results`), `/f/:id` (hosted public form + closed/404 states + custom success page), `/forms/funnels`, `/forms/funnels/:site` (steps, A/B testing, publish, funnel analytics), live `/s/:site/` -> `/s/:site/sign-up` -> `/s/:site/thank-you` multi-step funnel progression, linked CRM record `/crm/contact/:id`, CSV export download (`submissions.csv`), and live email delivery in Gmail (`https://mail.google.com/mail/u/2/#inbox`).
- **Viewports Tested:** Desktop (`1440×900` / `1600×1000`), Tablet (`768×1024`), Mobile (`390×844`).
- **Codebases Inspected:** `FlowgramIO-UI/src/features/forms/*`, `FlowgramIO-UI/src/features/sites/components/Dialog.tsx`, `FlowgramIO-UI/src/features/crm/pages/RecordPage.tsx`, `FlowgramIO-UI/src/features/crm/pages/SchemaPage.tsx`, `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/(api|runtime|shared)/*`, `services/gateway/internal/handler/formsdelivery.go`, and `pkg/mailer/mailer.go`.

---

## 2. Complete 24-Scenario Real-UI Execution Log

| # | Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M2-01 | Forms list | Forms list and seeded rows | **PASS** | Three pre-existing forms visible cleanly on desktop/tablet in `Main`. | [forms-list-desktop.png](../images/m2/forms-list-desktop.png), [forms-list-tablet.png](../images/m2/forms-list-tablet.png), [forms-list-mobile.png](../images/m2/forms-list-mobile.png) |
| M2-02 | Forms list | Forms search, filter, sort and empty state | **FAIL** | Forms list shows no search, status filter, sort controls, bulk selection, or pagination; mobile table clips `Status` badge. | [forms-list-mobile.png](../images/m2/forms-list-mobile.png) |
| M2-03 | New form | Template gallery and blank validation | **FAIL** | Clicking `Create form` with Name empty silently created `'Contact us'` using template default instead of validating. Reused as tagged `[QA-M2-001]` form. | [form-template-options.png](../images/m2/form-template-options.png) |
| M2-04 | Form builder | Build fields, required flags and order | **PASS** | All 12 field types persisted across two steps; required flags and reordering (`Move down`/`Move up`) saved accurately. | [build-field-types.png](../images/m2/build-field-types.png) |
| M2-05 | Form builder | Save and Ctrl+S persistence | **PASS** | Saved via Save button, added Step 2 condition, pressed `Ctrl+S`, hard reloaded; Step 2 visibility rule (`Single choice is Option 1`) persisted. | [build-after-reload.png](../images/m2/build-after-reload.png) |
| M2-06 | Form settings | Settings persistence and CRM mapping | **PASS** | Custom buttons (`Send QA response`, `Continue QA`, `Go back QA`), step-names progress, custom success title/message, notification recipients, auto-reply, and CRM Contact mapping persisted. | [form-notifications-crm.png](../images/m2/form-notifications-crm.png) |
| M2-07 | Share tab | Share link, snippets and copy buttons | **PASS** | Hosted link, `<script>` embed, `<iframe>` embed, UTM hint, and 3 Copy buttons all worked with `Copied` feedback; hardcoded `'On a FlowVerse site or funnel'` observed. | [form-share.png](../images/m2/form-share.png) |
| M2-08 | Hosted form | Hosted required and email validation | **PASS** | Empty required fields and malformed email showed inline validation messages (`This field is required.`, `Enter a valid email address.`). | [hosted-required-errors.png](../images/m2/hosted-required-errors.png), [hosted-invalid-email.png](../images/m2/hosted-invalid-email.png) |
| M2-09 | Hosted form | Hosted conditions, Next/Back & file upload | **PASS** | `Option 1` revealed conditional field and Step 2; `Option 2` hid both; `Go back QA` preserved entered values; Chrome file chooser attached `sample_upload.txt`. | [hosted-condition-on.png](../images/m2/hosted-condition-on.png), [hosted-upload.png](../images/m2/hosted-upload.png) |
| M2-10 | Hosted form | Executable input probe | **BLOCKED** | Used inert angle brackets, ampersand, and quotes on live production; executable XSS payload omitted by safety rule (see code audit below). | [hosted-condition-on.png](../images/m2/hosted-condition-on.png) |
| M2-11 | Answers | Answer drawer and literal input | **PASS** | Drawer showed `[QA-M2-001] Guest`, literal punctuation, `sample_upload.txt`, `utm_source=qa`, `utm_medium`, `utm_campaign`, and `done` badges for CRM/Emails/Workflows. | [answer-detail.png](../images/m2/answer-detail.png) |
| M2-12 | Answers | CSV download and escaping | **FAIL** | Downloaded valid CSV with doubled quotes, but header collided two `utm_source` columns, omitted `utm_medium`, and left `+` formula prefixes unneutralized. | [answers-list.png](../images/m2/answers-list.png) |
| M2-13 | Answers | Spam marking and restore | **FAIL** | Answer drawer exposes only `Delete` with no manual `'Mark as spam'` action; Spam tab UI copy contradicts backend silent honeypot discard. | [answers-spam.png](../images/m2/answers-spam.png) |
| M2-14 | Results | Results metrics across viewports | **FAIL** | Summary tiles, drop-off, daily chart, and sources rendered on desktop, but no per-field charts exist, tab bar shows vertical scrollbar, and tablet/mobile clip title & active tab. | [form-results-desktop.png](../images/m2/form-results-desktop.png), [form-results-tablet.png](../images/m2/form-results-tablet.png), [form-results-mobile.png](../images/m2/form-results-mobile.png) |
| M2-15 | Funnels | Funnel create, steps, A/B and publish | **PASS** | Lead Magnet funnel created; step reorder, add/remove page, Variant B split creation, and Publish succeeded. | [funnel-templates.png](../images/m2/funnel-templates.png), [funnel-ab-config.png](../images/m2/funnel-ab-config.png) |
| M2-16 | Funnels | Funnel live progression and analytics | **PASS** | End-to-end landing -> sign-up form -> thank-you progression counted visitors/completion across 7/30/90d ranges; visual audit flagged blank white hero/thank-you copy (`motion.auto` bug `QA-037`). | [live-funnel-desktop.png](../images/m2/live-funnel-desktop.png), [live-funnel-signup.png](../images/m2/live-funnel-signup.png), [funnel-analytics-after-visit.png](../images/m2/funnel-analytics-after-visit.png) |
| M2-17 | Gmail | Notification and auto-reply delivery | **PASS** | Upgraded from Step A `BLOCKED` after live `/mail/u/2/#inbox` verification: both emails arrived at 12:10 PM with literal punctuation; flagged sender/UTM/filename/branding issues (`QA-061`, `BR-08`). | [gmail-m2-inbox.png](../images/m2/gmail-m2-inbox.png), [gmail-m2-msg-1.png](../images/m2/gmail-m2-msg-1.png), [gmail-m2-notify-2.png](../images/m2/gmail-m2-notify-2.png) |
| M2-18 | Hosted form | Closed and missing public form | **PASS** | Closed toggle persisted; closed page refused inputs (`This form is not taking responses right now.`); unknown ID displayed `Not found` (404). | [hosted-closed.png](../images/m2/hosted-closed.png), [hosted-nonexistent.png](../images/m2/hosted-nonexistent.png) |
| M2-19 | Form editor | Form duplication | **PASS** | `Duplicate` created a distinct editor URL retaining both steps and all 12 fields. | [build-after-reload.png](../images/m2/build-after-reload.png) |
| M2-20 | Hosted form | Hosted success screen and title rendering | **PASS** | Using duplicated form, hosted title rendered literal punctuation and submission displayed custom `QA response received` card. | [hosted-custom-success.png](../images/m2/hosted-custom-success.png) |
| M2-21 | CRM sync | CRM record created and linked | **PASS** | Drawer `Open` link opened synced Contact with Name, Email, Phone, and full submission Note logged in Activity. | [crm-contact-created.png](../images/m2/crm-contact-created.png) |
| M2-22 | Answers | Answers search and date range | **PASS** | Search matched `[QA-M2-001]` and excluded non-matching query; future `From` and prior `To` (`2026-11-25`) filtered accurately. | [answers-search-empty.png](../images/m2/answers-search-empty.png) |
| M2-23 | Dialogs | New form Escape dismissal | **FAIL** | Pressing Escape left `NewFormDialog` open (`Dialog.tsx:13-46` has no Escape listener). | [form-template-options.png](../images/m2/form-template-options.png) |
| M2-24 | Cleanup | Tagged record cleanup after hard reload | **PASS** | Deleted tagged form, duplicate, Lead Magnet funnel, signup form, and both synced Contacts (native `window.confirm()` clicked OK by user); hard reloads showed zero `QA-M2-` leftovers. | [funnel-delete-confirmation.png](../images/m2/funnel-delete-confirmation.png), [cleanup-contact-search.png](../images/m2/cleanup-contact-search.png) |

### Blocked Scenario Code Audit Verdict

- **`M2-10` (Executable input probe):** `SSR/SHADOW DOM XSS SAFE, REDIRECT & CSV VULNERABLE:` On hosted form HTML (`managedforms.ts:427,429-436`), JSON embedded in `#fv-form-data` escapes `<` to `\u003c`, HTML meta attributes escape via `esc()`, hosted responses enforce CSP headers (`managedforms.ts:154-160`), and `runtime/formrender.ts` renders form labels/text inside Shadow DOM via `textContent`. However, **post-submission `redirectUrl`** permits protocol-relative open redirects (`//evil.com`, `QA-038`), and **CSV export** lacks spreadsheet formula-injection neutralization (`QA-040`).

---

## 3. Functional Bugs & Edge Cases (`QA-037`–`QA-055`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-037 | Bug | **High** | Live funnel landing and thank-you pages render blank white / invisible hero copy due to motion.auto opacity:0 hiding | 1. Create a Lead Magnet funnel and publish it. 2. Open `/s/<site>/` on desktop, tablet, or mobile, then advance to `/s/<site>/thank-you`. | **Expected:** Hero eyebrow, H1 heading, lead copy, CTA, and thank-you text render immediately above the fold.<br>**Actual:** Landing page renders blank white above the fold across all 3 viewports; `/thank-you` shows only the bare `'Download the guide'` button on empty white while all heading/body text stays hidden. | GET `/s/qa-m2-002-lead-magnet/thank-you` 200; `rfc-anim.js` not requested on `/thank-you`. | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/api/funnels.ts:335` sets `motion: { auto: true, speed: 'normal' }`; `shared/motion.ts:147-169` injects `EARLY_SCRIPT` + `hideCss` setting `opacity: 0` on `AUTO_SELECTOR` until `rfc-anim.js` loads (`anim.ts:361-373,767-772`) or 4000ms timeout expires. | [live-funnel-desktop.png](../images/m2/live-funnel-desktop.png), [live-funnel-outcome.png](../images/m2/live-funnel-outcome.png) |
| QA-038 | Bug | **High** | `redirectUrl` validation permits protocol-relative open redirect (`//evil.com`) | Set Form Settings -> `Or go to a page instead` to `//evil.com/phish`, save, and submit hosted form. | **Expected:** Protocol-relative URLs starting with `//` are rejected.<br>**Actual:** `//evil.com/phish` passes Zod validation and redirects visitors off-site. | `PUT /v1/admin/forms/:id` accepts `//evil.com/phish`. | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/api/formsrepo.ts:52` (and `runtime/forms.ts:68`) — `/^(https?:\/\/|\/)/` lacks negative lookahead `(?!\/)`. | [form-notifications-crm.png](../images/m2/form-notifications-crm.png) |
| QA-039 | Bug | **High** | CSV export collides duplicate `utm_source` header, omits captured `utm_medium`, and silently caps at 1000 rows | Create hidden field `utm_source`, submit `/f/:id?utm_source=qa&utm_medium=m2`, download CSV. | **Expected:** Disambiguated columns, all captured UTMs (incl. `utm_medium`), complete row export/pagination.<br>**Actual:** CSV header has two `utm_source` columns, omits `utm_medium=m2`, and silently stops at 1000 rows. | GET `/api/forms/y4xqgxcu/submissions.csv` 200. | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/api/managedforms.ts:288-299` hardcodes `limit: 1000` (line 290) and appends `utm_source`/`utm_campaign` without deduplicating or including `utm_medium`. | [answers-list.png](../images/m2/answers-list.png) |
| QA-040 | Edge Case | **High** | CSV export lacks spreadsheet formula injection neutralization (`= + - @ \t \r`) | Submit `+12025550104` or `=1+1` in a text/phone field and download CSV. | **Expected:** Leading formula characters are neutralized before CSV quoting.<br>**Actual:** Emitted verbatim (`+12025550104`) into CSV cells. | GET `/api/forms/:id/submissions.csv` 200. | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/api/managedforms.ts:292-295` `cell()` only escapes `[",\n\r]`. | [answers-list.png](../images/m2/answers-list.png) |
| QA-041 | Bug | **Medium** | Blank form Name in New Form dialog silently creates `'Contact us'` instead of validating | Open `+ New form`, leave Name empty with `'Contact us'` selected, click `Create form`. | **Expected:** Create button disabled or inline validation shown (like `NewFunnelDialog`).<br>**Actual:** Silently creates form named `'Contact us'`. | `POST /api/forms` 200. | `FlowgramIO-UI/src/features/forms/pages/FormsPage.tsx:134,151` — `name.trim() \|\| chosen?.name \|\| "New form"`. | [form-template-options.png](../images/m2/form-template-options.png) |
| QA-042 | Bug | **Medium** | Escape key fails to close shared `<Dialog>` modals across Forms & Funnels | Open `NewFormDialog`, `NewFunnelDialog`, `AddStepDialog`, or delete modal and press Escape. | **Expected:** Escape dismisses dialog (matching `SubmissionDrawer`).<br>**Actual:** Escape does nothing. | Failed M2-23. | `FlowgramIO-UI/src/features/sites/components/Dialog.tsx:13-46` binds backdrop click only, no Escape `keydown` listener. | [form-template-options.png](../images/m2/form-template-options.png) |
| QA-043 | Bug | **Medium** | Honeypot `_hp` spam submissions are silently dropped instead of saved to Spam, contradicting UI copy | Submit form with `_hp` populated and inspect `Answers -> Spam`. | **Expected:** Trap hits either land in Spam (per UI copy) or copy reflects discard.<br>**Actual:** Backend returns `{ ok: true }` without storing, while UI claims trap hits land in Spam. | `POST /s/_/v1/forms/:id/submit` 200 without DB row. | `managedforms.ts:178` returns early vs `FormSubmissions.tsx:103` copy. | [answers-spam.png](../images/m2/answers-spam.png) |
| QA-044 | Bug | **Medium** | Renaming field key orphans CRM mappings and auto-reply `emailField`; `Ctrl+S` while focused races stale state | Map `email` in Settings, rename key in Build, hit `Ctrl+S` before blur. | **Expected:** CRM map and auto-reply follow renamed key; `Ctrl+S` flushes active input.<br>**Actual:** `crm.map` & `autoReply.emailField` stay orphaned; `Ctrl+S` saves stale key. | `PUT /api/forms/:id`. | `FormBuild.tsx:249-256,411` & `FormEditorPage.tsx:82-87`. | [build-after-reload.png](../images/m2/build-after-reload.png) |
| QA-045 | Edge Case | **Medium** | UTM regex `/^utm_[a-z]+$/` drops GA4 underscore/numeric UTM params across forms & funnels | Open `/f/:id?utm_source_platform=meta&utm_ad_1=x` and submit. | **Expected:** Lowercase/digit/underscore `utm_*` params preserved.<br>**Actual:** Silently stripped client-side and server-side. | Filtered in URL/server capture. | `managedforms.ts:222`, `formrender.ts:80`, `forms.ts:38`, `funnel.ts:53`. | [answer-detail.png](../images/m2/answer-detail.png) |
| QA-046 | Edge Case | **Medium** | 300s duplicate check skips `deliver()` and ignores uploaded file content changes | Submit file `sample_upload.txt`, alter file bytes keeping name within 300s, resubmit same fields. | **Expected:** Updated file stored & delivered.<br>**Actual:** Returns `{ ok: true, duplicate: true }` and drops file/delivery. | `POST /s/_/v1/forms/:id/submit` 200 `{ duplicate: true }`. | `managedforms.ts:218,224` & `formsrepo.ts:231-237`. | [hosted-upload.png](../images/m2/hosted-upload.png) |
| QA-047 | Bug | **Medium** | Gateway delivery: 0-mapped-field CRM skip, partial `fmt.Sscan` float parse, and UTF-8 unsafe `truncate()` | Enable CRM w/ 0 mapped values; submit `'123abc'` to number field; submit >8KB UTF-8 text. | **Expected:** Clear CRM error/note fallback, strict float parsing, rune-safe truncation.<br>**Actual:** CRM stays `none`; `'123abc'` -> `123`; `s[:8000]` slices UTF-8 bytes. | `POST /internal/forms/deliver`. | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/handler/formsdelivery.go:130,262,289`. | [crm-contact-created.png](../images/m2/crm-contact-created.png) |
| QA-048 | Bug | **Medium** | Deleting CRM Contact opened from Answer drawer fires post-delete 404 on uncanceled 5s `/activities` poll | Open linked Contact from Answer drawer, click Delete, confirm. | **Expected:** Interval cleans up without orphaned 404 polling.<br>**Actual:** `GET /api/crm/records/:id/activities` returns 404 immediately after `DELETE` 204. | `GET .../activities 404` observed live in Step A. | `FlowgramIO-UI/src/features/crm/pages/RecordPage.tsx:300-305` (cross-ref Module 4). | [crm-contact-created.png](../images/m2/crm-contact-created.png) |
| QA-049 | Bug | **Medium** | Repeated `/favicon.ico` `net::ERR_BLOCKED_BY_ORB` failures on all hosted forms and live funnel pages | Open any `/f/:id` or `/s/:site/` route in Chrome. | **Expected:** Valid favicon served cleanly.<br>**Actual:** Every public load logs `/favicon.ico` `net::ERR_BLOCKED_BY_ORB`. | 7x ORB failures logged in Step A. | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/api/hosting.ts:204` handles `/_host/favicon.ico` only, omitting root `/favicon.ico`. | [hosted-form-desktop.png](../images/m2/hosted-form-desktop.png) |
| QA-050 | Edge Case | **Low** | `maxSizeMb` and `perIpPerHour` inputs lack JS upper-bound clamping before server Zod 400 rejection | Type `50` into max MB or `5000` into per-hour limit and click Save. | **Expected:** Clamped in UI onChange to `10` / `1000`.<br>**Actual:** Allowed in UI until Save returns server Zod 400 error. | `PUT /api/forms/:id` 400. | `FormBuild.tsx:381` & `FormSettings.tsx:216`. | [form-notifications-crm.png](../images/m2/form-notifications-crm.png) |
| QA-051 | Edge Case | **Low** | Answers tab `From`/`To` date pickers lack `min`/`max` cross-constraints permitting inverted ranges | Open Answers tab and pick `From` later than `To`. | **Expected:** `max={to}` and `min={from}` (matching `Stats.tsx:31-33`).<br>**Actual:** Inverted range silently returns 0 rows. | `GET .../submissions` 0 items. | `FormSubmissions.tsx:88-89`. | [answers-list.png](../images/m2/answers-list.png) |
| QA-052 | Bug | **Low** | Results & Funnel `'Where they came from'` sources table ignores active filter; Funnel list runs N+1 stats queries | Filter Results/Funnel by a specific source; list funnels. | **Expected:** Sources query reflects filter; funnel list batches stats.<br>**Actual:** `sources` SQL omits `${src}`; `/funnels` loops 3 SQL queries per funnel. | `GET .../stats?source=qa`. | `formsrepo.ts:382-386,427-431` & `funnels.ts:297,440`. | [form-results-desktop.png](../images/m2/form-results-desktop.png) |
| QA-053 | Edge Case | **Low** | Funnel A/B Variant B client-side `location.replace` causes double-load flicker and leaks `?fv=` visitor ID in URLs | Enable Variant B, visit `/s/<site>/` hashed to B, click CTA. | **Expected:** Server-side split routing and non-URL visitor tracking.<br>**Actual:** Loads Variant A then `location.replace`s to B; appends `?fv=...` to URLs. | Observed `?fv=` in Step A live funnel URLs. | `services/sites/src/runtime/funnel.ts:84,95-98`. | [live-funnel-signup.png](../images/m2/live-funnel-signup.png) |
| QA-054 | Edge Case | **Low** | `FormShare` Copy buttons lack `.catch()` error handling on `navigator.clipboard.writeText` | Click Copy when Clipboard API rejects (denied permission / non-secure). | **Expected:** Promise rejection caught cleanly.<br>**Actual:** Throws unhandled promise rejection. | Code audit finding. | `FlowgramIO-UI/src/features/forms/components/FormShare.tsx:21`. | [form-share.png](../images/m2/form-share.png) |
| QA-055 | Edge Case | **Low** | Analytics default date ranges use UTC date instead of local timezone, shifting dates near midnight | Open Form/Funnel Results between 00:00 and 05:00 local time (UTC+5). | **Expected:** Uses user local calendar date.<br>**Actual:** `toISOString().slice(0,10)` uses UTC, missing today's entries. | Code audit finding. | `FlowgramIO-UI/src/features/forms/components/range.ts:2-3`. | [form-results-desktop.png](../images/m2/form-results-desktop.png) |

---

## 4. Pixel-Level UI/UX Polish Audit (`QA-056`–`QA-066`)

### Key Visual Observations Across Screenshots (43 Inspected)
- **Live Funnel Pages (`live-funnel-desktop.png`, `live-funnel-tablet.png`, `live-funnel-mobile.png`, `live-funnel-outcome.png`):** All 3 landing viewports captured pure white blank pages, and `/thank-you` rendered ONLY `'Download the guide'` floating on white without its eyebrow/H1/confirmation text (`QA-037`). On `/sign-up` (`live-funnel-signup.png`), `.rk-alt` grey section ends ~65% down leaving a white bottom stripe (`QA-063`), and Consent box has `0px` inner padding (`QA-057`).
- **Mobile & Tablet Editor/Lists (`forms-list-mobile.png`, `form-results-tablet.png`, `form-results-mobile.png`, `funnels-list-mobile.png`):** `/forms` mobile table clips right at `'• Open'` leaving `Open` off-screen (`QA-060`); Form Editor title hard-clips (`'Exhaus'` / `'Exhausti\'`), breadcrumbs crush to `'M. > Form...'`, and `Results` tab hides off-screen inside a tab bar showing BOTH horizontal and vertical scrollbars (`QA-058`, `QA-059`); Funnels cards misalign metric numbers when `'Reached the end'` wraps (`QA-064`).
- **Gmail Emails (`gmail-m2-inbox.png`, `gmail-m2-msg-1.png`, `gmail-m2-notify-2.png`):** Bare `saadbandukada@gmail.com` sender, repeated filename (`File upload:` + `Files:`), omitted `utm_medium`/`utm_campaign`, split plus-addressed `mailto` link in plain text, and hardcoded `See it in FlowVerse:` link (`QA-061`, `BR-08`).

| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-056 | **Medium** | CRM record/object/pipeline deletion uses native `window.confirm()` instead of in-app `<Dialog>` | Click red `Delete` on synced Contact in CRM (confirmed live by user during cleanup). | `RecordPage.tsx:97`, `SchemaPage.tsx:116,307` (cross-ref Module 4). | [crm-contact-created.png](../images/m2/crm-contact-created.png) |
| QA-057 | **Medium** | Consent checkbox in hosted and funnel forms has `0px` padding due to CSS specificity override | View Consent checkbox on Step 2 of hosted form or Lead Magnet sign-up. | `formrender.ts:569` `.fvf-field>label { padding:0 }` overrides `.fvf-choice { padding:10px 14px }` (line 286). | [hosted-upload.png](../images/m2/hosted-upload.png), [live-funnel-signup.png](../images/m2/live-funnel-signup.png) |
| QA-058 | **Medium** | Tiny vertical scrollbar on Form Editor tab bar across all viewports; 390px mobile clips active tab off-screen | Open any `/forms/:id` tab at 1440px, 768px, or Results tab at 390px. | `FormEditorPage.tsx:186,196` uses `-mb-px` inside `overflow-x-auto`. | [build-field-types.png](../images/m2/build-field-types.png), [form-results-mobile.png](../images/m2/form-results-mobile.png) |
| QA-059 | **Medium** | Form Editor title clips mid-character on tablet/mobile and Results date-range `'–'` separator wraps orphaned | Open `/forms/:id?tab=results` at 768px and 390px. | `FormEditorPage.tsx:135-142` & `Stats.tsx:31-33`. | [form-results-tablet.png](../images/m2/form-results-tablet.png), [form-results-mobile.png](../images/m2/form-results-mobile.png) |
| QA-060 | **Medium** | Mobile Forms list header lacks `flex-wrap` and `min-w-[640px]` table clips `'Status'` badge and hides `Open` | View `/forms` at `390×844`. | `FormsPage.tsx:36,64-65`. | [forms-list-mobile.png](../images/m2/forms-list-mobile.png) |
| QA-061 | **Medium** | Team notification & auto-reply emails repeat filename twice, omit `utm_medium`/`campaign`, split plus-email links, and show bare sender | Inspect delivered emails in `/mail/u/2/#inbox`. | `managedforms.ts:218,367,374`, `pkg/mailer/mailer.go:121-125`. | [gmail-m2-inbox.png](../images/m2/gmail-m2-inbox.png), [gmail-m2-notify-2.png](../images/m2/gmail-m2-notify-2.png) |
| QA-062 | **Low** | Answers search empty state shows misleading `'Share the form'` subtitle on zero filter matches | Search `'qa-m2-no-such-answer'` on populated form. | `FormSubmissions.tsx:103` ignores active `query \|\| from \|\| to`. | [answers-search-empty.png](../images/m2/answers-search-empty.png) |
| QA-063 | **Low** | Live funnel sign-up page section background stops mid-viewport leaving a white bottom band | View `/s/<site>/sign-up` on `1440×900` desktop. | `funnels.ts:78` lacks `min-height: 100vh`. | [live-funnel-signup.png](../images/m2/live-funnel-signup.png) |
| QA-064 | **Low** | Funnels list card metric numbers misalign vertically on tablet/mobile when `'Reached the end'` wraps | Open `/forms/funnels` at `768×1024` or `390×844`. | `FunnelsPage.tsx:74-87` lacks `flex flex-col justify-between`. | [funnels-list-mobile.png](../images/m2/funnels-list-mobile.png) |
| QA-065 | **Low** | Hardcoded `'FlowVerse'` branding in Share tab, notification emails, hosted HTML meta, public JS globals, and error text | Inspect Share tab, Gmail notification, `/f/:id` source (`BR-07`–`BR-12`). | `FormShare.tsx:81`, `managedforms.ts:374,436`, `formrender.ts:35,532`, `forms.ts:2,80`, `hosting.ts:212`, `formsdelivery.go:147`. | [form-share.png](../images/m2/form-share.png), [gmail-m2-notify-2.png](../images/m2/gmail-m2-notify-2.png) |
| QA-066 | **Nit** | Inconsistent British spelling (`'Colour'`) in Form Settings and New Funnel dialog | Check Form Settings -> Look and New Funnel dialog. | `FormSettings.tsx:222`, `FunnelsPage.tsx:160`. | [funnel-templates.png](../images/m2/funnel-templates.png) |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-067`–`QA-073`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|
| QA-067 | **Medium** | Forms & Funnels list pages lack search, status filtering, sorting, bulk actions, and pagination | Search input, Open/Closed or Live/Draft filters, sortable columns, bulk actions, and server pagination. | `FormsPage.tsx:64-110`, `FunnelsPage.tsx:57-95`, `formsrepo.ts:155-175`, `funnels.ts:283-315` |
| QA-068 | **Medium** | No manual `'Mark as spam'` action or bulk delete/spam actions on normal form submissions | `'Mark as spam'` button in row/drawer (to match `'Not spam'`) plus multi-select bulk delete/spam. | `FormSubmissions.tsx:107-132,286-303`, `managedforms.ts:317-330` |
| QA-069 | **Medium** | Form Results tab lacks per-field answer charts and choice distribution breakdowns | Visual per-question answer charts/counts/percentages for Dropdown, Single choice, and Multiple choice fields. | `FormResults.tsx:41-108`, `formsrepo.ts:359-396` |
| QA-070 | **Medium** | No CAPTCHA / Cloudflare Turnstile bot-protection integration | Toggle + site key support for Turnstile/reCAPTCHA in Spam protection & public form renderer. | `FormSettings.tsx:210-219`, `managedforms.ts` |
| QA-071 | **Low** | Funnels lack inline rename, duplicate, configurable A/B traffic split %, and page delete action for unlinked pages | Inline rename, duplicate funnel, weighted A/B percentages (e.g. 70/30), and Trash button on removed orphan step pills. | `FunnelsPage.tsx:57-95`, `FunnelPage.tsx:210-221`, `runtime/funnel.ts:72` |
| QA-072 | **Low** | No conditional thank-you message or conditional redirect URL routing based on answers | Show tailored confirmation copy or route qualified/disqualified submitters to different thank-you URLs. | `FormSettings.tsx:59-83`, `runtime/formrender.ts` |
| QA-073 | **Low** | No `'Save form as template'` or direct per-form webhook URL configuration | Reuse custom multi-step forms as templates and trigger webhooks directly from Form Settings. | `FormsPage.tsx:118-193`, `FormSettings.tsx` |

---

## 6. Hardcoded Branding Inventory (`BR-07`–`BR-12`)

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-07 | Module 2 (Forms UI) | `On a FlowVerse site or funnel` | `FlowgramIO-UI/src/features/forms/components/FormShare.tsx:81` | [form-share.png](../images/m2/form-share.png) |
| BR-08 | Module 2 (Team Email) | `See it in FlowVerse: https://flowverse.itssaad.dev/...` | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/api/managedforms.ts:374` | [gmail-m2-notify-2.png](../images/m2/gmail-m2-notify-2.png) |
| BR-09 | Module 2 (Hosted Meta) | `<meta name="generator" content="FlowVerse Forms">` | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/api/managedforms.ts:436` | — |
| BR-10 | Module 2 (Public JS API) | `window.FlowVerseForms` | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/runtime/formrender.ts:35,532` | — |
| BR-11 | Module 2 (Embeds & Domain) | `FlowVerse workflow` & `/.well-known/flowverse-site` | `services/sites/src/api/forms.ts:2,80` & `services/sites/src/api/hosting.ts:212` | — |
| BR-12 | Module 2 (Gateway SMTP Err) | `no mail server is set up (FLOWVERSE_SMTP_HOST, FLOWVERSE_SMTP_FROM)` | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/handler/formsdelivery.go:147` | — |

---

## 7. Cleanup & Hygiene Verification

- **Verified Clean (`cleanup.verifiedClean === true`):**
  - Deleted the tagged `[QA-M2-001]` form, its duplicated form, the `[QA-M2-002]` Lead Magnet funnel, and the funnel's separately retained signup form via real UI confirmation dialogs.
  - Deleted both synced `[QA-M2-001]` Contacts via CRM UI (`RecordPage` native `window.confirm()` clicked **OK** by the user for the primary Contact and handled on cleanup).
  - Hard reloaded `/forms`, `/forms/funnels`, and `/crm/contact` — pre-existing seeded records remain intact, and searching `QA-M2-` in CRM returned `0 contacts` ([cleanup-contact-search.png](../images/m2/cleanup-contact-search.png)).
  - Both temporary CDP tabs (`Step A` QA tab and `verify_gmail.mjs` Gmail verification tab) closed cleanly via `Target.closeTarget`. Zero repository files modified.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **37 / 37** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-037 — Live funnel landing and thank-you pages render blank white / invisible hero copy due to motion.auto opacity:0 hiding
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Hero eyebrow, H1, lead copy, CTA, and thank-you copy render immediately above the fold. Actual: Landing page renders blank white across all 3 viewports; /thank-you shows only floating 'Download the guide' button with invisible text.

![QA-037 — live-funnel-desktop.png](../images/m2/live-funnel-desktop.png)
![QA-037 — live-funnel-outcome.png](../images/m2/live-funnel-outcome.png)

### QA-038 — redirectUrl validation permits protocol-relative open redirect (//evil.com)
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Protocol-relative '//' URLs are rejected. Actual: Passes Zod validation and redirects visitors externally to https://evil.com/phish.

![QA-038 — form-notifications-crm.png](../images/m2/form-notifications-crm.png)

### QA-039 — CSV export collides duplicate utm_source header, omits captured utm_medium, and silently caps exports at 1000 rows
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Disambiguated columns, all captured UTMs (incl. utm_medium), complete export or pagination. Actual: CSV has duplicate 'utm_source' headers, omits captured utm_medium, and hard-caps at 1000 rows.

![QA-039 — answers-list.png](../images/m2/answers-list.png)

### QA-040 — CSV export lacks spreadsheet formula injection neutralization for leading = + - @ \t \r characters
**Category:** Edge Case · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Leading formula characters neutralized before quoting. Actual: '+12025550104' exported verbatim into CSV cells.

![QA-040 — answers-list.png](../images/m2/answers-list.png)

### QA-041 — Blank form Name in New Form dialog silently creates 'Contact us' instead of validating
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Create button disabled or inline validation error shown. Actual: Silently creates 'Contact us' form.

![QA-041 — form-template-options.png](../images/m2/form-template-options.png)

### QA-042 — Escape key fails to close shared Dialog modals (NewFormDialog, NewFunnelDialog, AddStepDialog, Delete confirmations)
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Escape dismisses modal dialog. Actual: Dialog stays open.

![QA-042 — form-template-options.png](../images/m2/form-template-options.png)

### QA-043 — Honeypot _hp spam submissions are silently dropped instead of saved to Spam, contradicting Spam tab UI copy
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Saved in Spam per UI copy or copy updated. Actual: Returns { ok: true } without storage while Spam tab says trap hits land there.

![QA-043 — answers-spam.png](../images/m2/answers-spam.png)

### QA-044 — Renaming a field key in FormBuild orphans CRM mappings and auto-reply emailField; Ctrl+S while focused races stale state
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: CRM map & auto-reply follow renamed key; Ctrl+S flushes pending input. Actual: crm.map & autoReply.emailField break; Ctrl+S saves stale pre-edit key.

![QA-044 — build-after-reload.png](../images/m2/build-after-reload.png)

### QA-045 — UTM regex /^utm_[a-z]+$/ drops GA4 underscore/numeric UTM parameters across forms and funnels
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Valid utm_* query params with underscores/digits preserved. Actual: Silently stripped client-side and server-side.

![QA-045 — answer-detail.png](../images/m2/answer-detail.png)

### QA-046 — 300-second duplicate submission check silently skips deliver() and ignores uploaded file content changes
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Changed file stored & delivered. Actual: Returns { ok: true, duplicate: true } and drops upload and delivery.

![QA-046 — hosted-upload.png](../images/m2/hosted-upload.png)

### QA-047 — Gateway delivery: 0-mapped-field CRM skip, partial float parsing via fmt.Sscan, and UTF-8 unsafe byte-slicing in truncate()
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Clear CRM warning/note, strict float parsing, rune-safe truncation. Actual: CRM stays 'none'; '123abc' parses as 123; s[:8000] byte-slices UTF-8.

![QA-047 — crm-contact-created.png](../images/m2/crm-contact-created.png)

### QA-048 — Deleting CRM Contact opened from Answer drawer triggers post-delete 404 on uncanceled 5s /activities poll
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Interval stops cleanly with zero post-delete 404s. Actual: GET /api/crm/records/:id/activities 404 fires after DELETE 204.

![QA-048 — crm-contact-created.png](../images/m2/crm-contact-created.png)

### QA-049 — Repeated /favicon.ico net::ERR_BLOCKED_BY_ORB failures on all hosted forms and live funnel pages
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Valid favicon served cleanly. Actual: 7x GET /favicon.ico failed with net::ERR_BLOCKED_BY_ORB.

![QA-049 — hosted-form-desktop.png](../images/m2/hosted-form-desktop.png)

### QA-050 — maxSizeMb and perIpPerHour numeric inputs lack JS upper-bound clamping before server Zod 400 validation
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Clamped in UI to 10 MB / 1000/hr. Actual: Rejected only on Save with server 400 error.

![QA-050 — form-notifications-crm.png](../images/m2/form-notifications-crm.png)

### QA-051 — Answers tab From/To date pickers lack min/max cross-constraints permitting inverted date ranges
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Enforces max={to} / min={from}. Actual: Silently queries inverted range returning 0 rows.

![QA-051 — answers-list.png](../images/m2/answers-list.png)

### QA-052 — Results & Funnel 'Where they came from' sources table ignores active source filter; Funnel list runs N+1 stats queries
**Category:** Bug · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Sources respects filter; funnel list batches stats. Actual: Sources SQL omits ${src}; /funnels runs 3 queries per funnel in a loop.

![QA-052 — form-results-desktop.png](../images/m2/form-results-desktop.png)

### QA-053 — Funnel A/B Variant B client-side location.replace causes double-load flicker and leaks ?fv= visitor ID in URLs
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Server-side A/B split without URL ?fv= leakage. Actual: Loads A then replaces to B; appends ?fv=... to step URLs.

![QA-053 — live-funnel-signup.png](../images/m2/live-funnel-signup.png)

### QA-054 — FormShare Copy buttons lack .catch() error handling on navigator.clipboard.writeText
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Rejection caught gracefully. Actual: Unhandled promise rejection.

![QA-054 — form-share.png](../images/m2/form-share.png)

### QA-055 — Analytics default date ranges use UTC date instead of local timezone, shifting dates near midnight
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Aligns to local calendar date. Actual: Uses UTC date via toISOString().slice(0,10).

![QA-055 — form-results-desktop.png](../images/m2/form-results-desktop.png)

### QA-056 — CRM record/object/pipeline deletion uses browser-native window.confirm() instead of in-app Dialog
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: In-app confirmation <Dialog>. Actual: Opens blocking Chrome window.confirm().

![QA-056 — crm-contact-created.png](../images/m2/crm-contact-created.png)

### QA-057 — Consent checkbox in hosted and funnel forms has 0px padding due to CSS specificity override
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Comfortable 10px 14px inner card padding. Actual: Checkbox sits flush against top-left rounded border with empty space below.

![QA-057 — hosted-upload.png](../images/m2/hosted-upload.png)
![QA-057 — live-funnel-signup.png](../images/m2/live-funnel-signup.png)

### QA-058 — Tiny vertical scrollbar on Form Editor tab bar across all viewports; 390px mobile clips active tab off-screen
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Clean single-row tabs with active tab visible. Actual: Up/down vertical scrollbar at all widths; 390px mobile hides Results off-screen.

![QA-058 — build-field-types.png](../images/m2/build-field-types.png)
![QA-058 — form-results-mobile.png](../images/m2/form-results-mobile.png)

### QA-059 — Form Editor title clips mid-character on tablet/mobile and Results date-range separator wraps orphaned
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Clean wrapping/ellipsis and grouped From-To pickers. Actual: Title hard-clips ('Exhaus' / 'Exhausti\'), breadcrumb collapses to 'M.', and '–' strands on line 1.

![QA-059 — form-results-tablet.png](../images/m2/form-results-tablet.png)
![QA-059 — form-results-mobile.png](../images/m2/form-results-mobile.png)

### QA-060 — Mobile Forms list header lacks flex-wrap and min-w-[640px] table clips Status badge and hides Open/metrics off-screen
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Responsive stacked cards and wrapped header buttons. Actual: Action group lacks flex-wrap and table clips after '• Open' Status badge.

![QA-060 — forms-list-mobile.png](../images/m2/forms-list-mobile.png)

### QA-061 — Team notification & auto-reply emails repeat filename twice, omit utm_medium/campaign, break plus-email link, and show bare sender
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Friendly sender name, single file line, all UTMs included, HTML formatting. Actual: Bare saadbandukada@gmail.com sender; repeats File upload & Files lines; omits utm_medium; splits +qa-m2-001 link.

![QA-061 — gmail-m2-inbox.png](../images/m2/gmail-m2-inbox.png)
![QA-061 — gmail-m2-notify-2.png](../images/m2/gmail-m2-notify-2.png)

### QA-062 — Answers search empty state shows misleading 'Share the form' subtitle when filter matches 0 items
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Helpful filter-empty subtitle + Clear filters button. Actual: Shows 'Share the form (Share tab) and answers show up here.'

![QA-062 — answers-search-empty.png](../images/m2/answers-search-empty.png)

### QA-063 — Live funnel sign-up page section background stops mid-viewport leaving a white bottom band
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Background fills min-height: 100vh cleanly. Actual: .rk-alt grey surface ends ~65% down, leaving stark white band below.

![QA-063 — live-funnel-signup.png](../images/m2/live-funnel-signup.png)

### QA-064 — Funnels list card metric numbers misalign vertically on tablet/mobile when 'Reached the end' wraps
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Metric values align on a horizontal baseline. Actual: Wrapped 'Reached the end' label pushes middle number down.

![QA-064 — funnels-list-mobile.png](../images/m2/funnels-list-mobile.png)

### QA-065 — Hardcoded 'FlowVerse' branding exposed in Share tab, notification emails, hosted HTML meta, public JS globals, and error text
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Configurable white-label/ClickUp branding. Actual: Hardcoded 'FlowVerse' across admin UI, emails, meta tags, JS globals, and errors.

![QA-065 — form-share.png](../images/m2/form-share.png)
![QA-065 — gmail-m2-notify-2.png](../images/m2/gmail-m2-notify-2.png)

### QA-066 — Inconsistent British spelling ('Colour') in Form Settings and New Funnel dialog
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Consistent locale spelling across app. Actual: Uses 'Colour'.

![QA-066 — funnel-templates.png](../images/m2/funnel-templates.png)

### QA-067 — Forms & Funnels list pages lack search, status filtering, sorting, bulk actions, and pagination
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Search, status filter, sortable columns, bulk actions, and pagination. Actual: Raw unpaginated lists with none of these controls.

![QA-067 — forms-list-desktop.png](../images/m2/forms-list-desktop.png)

### QA-068 — No manual 'Mark as spam' action or bulk delete/spam actions on normal form submissions
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Manual 'Mark as spam' action plus bulk select/delete/spam. Actual: Only single-record Delete available.

![QA-068 — answer-detail.png](../images/m2/answer-detail.png)

### QA-069 — Form Results tab lacks per-field answer charts and choice distribution breakdowns
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Per-field breakdown charts/option percentages. Actual: Aggregate counts, step drop-off, daily chart, and sources only.

![QA-069 — form-results-desktop.png](../images/m2/form-results-desktop.png)

### QA-070 — No CAPTCHA / Cloudflare Turnstile bot-protection integration
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Optional Turnstile/reCAPTCHA protection on public forms. Actual: Relies solely on honeypot, fill-time, link heuristics, and IP rate limit.

![QA-070 — form-notifications-crm.png](../images/m2/form-notifications-crm.png)

### QA-071 — Funnels lack inline rename, duplicate, configurable A/B traffic split %, and delete action for unlinked pages
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Inline rename/duplicate, weighted A/B split %, delete button for unlinked step pages. Actual: Hardcoded 50/50 split; unlinked pages cannot be deleted from FunnelPage.

![QA-071 — funnel-analytics-after-visit.png](../images/m2/funnel-analytics-after-visit.png)

### QA-072 — No conditional thank-you message or conditional redirect URL routing based on submitted answers
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Answer-based thank-you copy and conditional redirect rules. Actual: Single static successTitle, successMessage, and redirectUrl per form.

![QA-072 — hosted-custom-success.png](../images/m2/hosted-custom-success.png)

### QA-073 — No 'Save form as template' or direct per-form webhook URL configuration
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Save custom forms as workspace templates and configure per-form webhook URLs directly. Actual: Hardcoded 6-template list; webhooks require a separate workflow trigger.

![QA-073 — form-template-options.png](../images/m2/form-template-options.png)

<!-- VISUAL_GALLERY_END -->
