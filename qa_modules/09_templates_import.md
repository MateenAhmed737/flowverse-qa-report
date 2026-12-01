# Module 9 — DFY Templates & Custom Import (Deep QA Report)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Act as the test sub-agent for this task. Act as the Real-UI browser ... (`codex/gpt-6.2-sol`)  
**Visual Pixel & Code Audit (Step B):** Act as the review sub-agent for this task. Perform a comprehensive, ... (`antigravity/gemini-4-neon`)  
**Summary Counts:** **12 Scenarios** (`6 PASS`, `6 FAIL`, `0 BLOCKED`) · **28 Screenshots Audited** · **24 Findings** (`6 Bug`, `6 Edge Case`, `8 UI/UX`, `4 Missing Feature` — `2 High`, `10 Med`, `10 Low`, `2 Nit`) · **4 Module 9 Hardcoded Branding Entries (`BR-49`–`BR-52`, excluding duplicate `BR-05`)**

---

## 1. Header & Coverage Scope

- **Routes Audited:** `/templates` (`TemplatesPage`: built-in gallery cards, `Installed` badges, `From a file` JSON upload, `Installed from files`), `/templates/:key` & `/templates/file` (`TemplatePage`: CRM objects diff, pipelines, Workflows, Agents, Credentials, `template-already` banner, `template-needs-license` CE gate, `template-problems` list, `"Outside FlowVerse"`), and `/templates/installs/:id` (`InstallPage` + `StoreWebhooks` + `CredentialPicker`/`CredentialDialog`: progress bar, slot connection, `curl`/`Node.js`/`PHP` webhook snippets, CRM links).
- **Viewports Tested:** Desktop (`1440×900`), Tablet (`768×1024`), Mobile (`390×844`).
- **Codebases Inspected:** `FlowgramIO-UI/src/(features/templates/(api.ts|pages/{TemplatesPage,TemplatePage,InstallPage}.tsx|components/StoreWebhooks.tsx)|features/workflow-builder/credentials/(CredentialPicker,CredentialDialog).tsx|features/sites/components/Dialog.tsx)`, `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/(handler/templates.go|middleware/auth.go|router/router.go|templates/(bundle.go|install.go|library.go|library/*.json))`, and `services/workflow/internal/service/templates.go`.
- **Test Tag Prefix & Retention Policy:** `[QA-M9-001]` custom template install (`0928a33e-f814-45be-8068-404ba7f91171`) and its **Draft** workflow (`471f62f5-5d79-49dd-8bed-67d951388479`, `activate: false`) are **retained** cleanly in `Main` per the retention rule (*"Don't remove QA things from now on."*). Built-in templates were inspected read-only without re-installing.

---

## 2. Complete 12-Scenario Real-UI Execution Log

| # | Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M9-01 | Gallery Baseline | `/templates` 3-column grid, built-in cards, `Installed` badges & `Installed from files` across 3 widths | **PASS** | All 4 built-in cards and `Installed from files` rendered with zero horizontal overflow at `1440px`/`768px`/`390px`. Logged `'1 workflows'` pluralization (`QA-258`), missing version on file rows (`QA-259`), mobile header wrapping (`QA-262`), and owner gating mismatch on `'From a file'` (`QA-254`). | [01-templates-1440.png](../images/m9/01-templates-1440.png), [01-templates-768.png](../images/m9/01-templates-768.png), [01-templates-390.png](../images/m9/01-templates-390.png) |
| M9-02 | Built-in Previews | Inspect `appointments`, `content-planner`, `ecommerce` & `social` / `social-dm` previews | **FAIL** | All 4 gallery links loaded previews cleanly (including `ecommerce` 4 CRM objects & 2 pipelines), **but** direct `/templates/social` returned HTTP `404 'No such template'` because `social.json` uses key `'social-dm'` (`QA-251`); breadcrumb showed `'Social Dm'` (`QA-261`) and empty CRM/`Agents (0)` cards rendered (`QA-257`). | [02-tpl-appointments.png](../images/m9/02-tpl-appointments.png), [03-tpl-content-planner.png](../images/m9/03-tpl-content-planner.png), [04-tpl-ecommerce.png](../images/m9/04-tpl-ecommerce.png), [05-tpl-social.png](../images/m9/05-tpl-social.png) |
| M9-03 | Existing Checklist | Open existing `ecommerce` checklist (`/templates/installs/992543b0-...`) across 3 viewports | **FAIL** | Desktop (`1440px`) and Tablet (`768px`) rendered cleanly (`3 of 9 running`, `2 of 5 accounts connected`), **but** Mobile (`390px`) compressed `CredentialPicker` `<select>` via `pl-8` + inline Connect button to `'Choose a'` with right-detached asterisk and truncated UUID breadcrumb (`QA-256`, `QA-261`). | [06-existing-install-1440.png](../images/m9/06-existing-install-1440.png), [06-existing-install-768.png](../images/m9/06-existing-install-768.png), [06-existing-install-390.png](../images/m9/06-existing-install-390.png) |
| M9-04 | Upload Validation | Upload `.txt`, bad `format` JSON, and schema-invalid bundle via `From a file` | **PASS** | `invalid.txt` rejected client-side, `bad-format.json` returned inline `400` (`unsupported template format "wrong/v0"`), and `bad-schema.json` displayed all 5 `template-problems` with `Install` disabled. Logged dangling `'v · from a file'` header (`QA-260`) and payload size/JSON token gaps (`QA-249`). | [07-file-non-json.png](../images/m9/07-file-non-json.png), [08-file-bad-format.png](../images/m9/08-file-bad-format.png), [09-file-problems.png](../images/m9/09-file-problems.png) |
| M9-05 | File Preview Reload | Hard reload on `/templates/file` vs fresh navigation without state | **PASS** | Browser `Page.reload()` preserved `history.state` preview safely, while fresh navigation to `/templates/file` cleanly displayed `'Choose the template file again on the Templates page.'` recovery link (bare unstyled link polished under `QA-253`). | [10-file-reload-lost.png](../images/m9/10-file-reload-lost.png), [10-file-fresh-navigation-fallback.png](../images/m9/10-file-fresh-navigation-fallback.png) |
| M9-06 | Enterprise Gate | Upload `edition: "enterprise"` custom bundle on Community Edition | **PASS** | `[QA-M9-ENT] Enterprise Gate Check` displayed `template-needs-license` indigo notice (`Organization → License`) and disabled `Install` cleanly on CE (`templates.go:241-244` enforces HTTP `403`). | [11-file-enterprise-gate.png](../images/m9/11-file-enterprise-gate.png) |
| M9-07 | Custom Install E2E | `[QA-M9-001]` preview `<Test> & "Quotes"`, install, connect credential, reload & open Draft workflow | **FAIL** | Preview, install, slot binding (`1 of 1 accounts connected`), reload persistence, Draft workflow (`471f62f5-...`), and builder launch succeeded, **but** checklist displayed broken e-commerce webhook copy + unresolved `'store-secret'` notice (`QA-246`), misleading `'0 of 0 running'` / `'Turns on:'` for `activate: false` (`QA-250`), and empty `'In your CRM'` card (`QA-257`); audit flagged non-transactional partial install risk (`QA-245`). | [12-custom-preview-1440.png](../images/m9/12-custom-preview-1440.png), [12-custom-preview-390.png](../images/m9/12-custom-preview-390.png), [13-custom-install-before-connect.png](../images/m9/13-custom-install-before-connect.png), [14-custom-install-connected.png](../images/m9/14-custom-install-connected.png), [15-custom-workflow-opened.png](../images/m9/15-custom-workflow-opened.png) |
| M9-08 | File Install History | `[QA-M9-001]` persistence in `Installed from files` on `/templates` after hard reload | **PASS** | `[QA-M9-001] Custom Template <Test> & "Quotes"` persisted at top of `Installed from files` with literal escaping and working link to `/templates/installs/0928a33e-...` (missing `version` pill logged in `QA-259`). | [16-templates-installed-from-files.png](../images/m9/16-templates-installed-from-files.png) |
| M9-09 | Webhook Snippets | `StoreWebhooks` `curl` / `Node.js` / `PHP` tabs, `O'Reilly` escaping & Copy audit | **FAIL** | URL & snippet Copy buttons showed green `Check` icons on focused tab (missing `.catch()` logged in `QA-252`), Node.js/PHP escaped `O'Reilly`, **but** `curl` rendered invalid Bash (`BODY='{"event":"qa_test","customer":"O'Reilly <QA>"}'`, `bash -n` exit code `2`) with shell-injection risk (`QA-244`), plus hardcoded store copy/`store-secret` (`QA-246`) and `FLOWVERSE_WEBHOOK_SECRET` (`BR-50`). | [17-store-webhooks-curl.png](../images/m9/17-store-webhooks-curl.png), [18-store-webhooks-node.png](../images/m9/18-store-webhooks-node.png), [19-store-webhooks-php.png](../images/m9/19-store-webhooks-php.png) |
| M9-10 | Invalid Routes | `/templates/nonexistent-qa-m9` & `/templates/installs/00000000-...` | **FAIL** | Both routes returned HTTP `404` without crashing, **but** rendered bare red `<p>` banners (`No such template` vs lowercase `no such template install`) with zero `← Templates` Back link or recovery CTA and raw breadcrumbs (`QA-253`, `QA-261`). | [20-invalid-template-route.png](../images/m9/20-invalid-template-route.png), [21-invalid-install-route.png](../images/m9/21-invalid-install-route.png) |
| M9-11 | Modals & Escape | `CredentialPicker` `New credential` dialog `Escape` test & native dialog check | **FAIL** | Zero native browser dialogs (`alert`/`confirm`/`prompt`) fired and `Cancel` closed the modal without saving credentials, **but** pressing `Escape` left `CredentialDialog` open (`dismissed: false`) on both custom and E-commerce checklists (`QA-247`). | [22-credential-modal-escape.png](../images/m9/22-credential-modal-escape.png) |
| M9-12 | Hygiene & Branding | Network/console audit, branding inventory, retained `[QA-M9-001]` & tab cleanup | **PASS** | Zero application console errors (3 `eppiocemhmnlbhjplcgkofciiegomcon` extension exceptions excluded), `[QA-M9-001]` install + Draft workflow retained, built-in templates untouched, branding documented (`BR-49`–`BR-52`), and QA Chrome tab closed cleanly (`tabClosed: true`, `qaTabsRemaining: []`). | Verified in `ui_findings.json` & code audit |

---

## 3. Functional Bugs & Edge Cases (`QA-244`–`QA-255`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-244 | Bug | **High** | Unescaped single quotes in `StoreWebhooks` `curl` snippet break Bash syntax and enable shell command injection | `M9-09`: Install `[QA-M9-001]` with `"O'Reilly <QA>"` sample payload and inspect `curl` & `PHP` tabs in `StoreWebhooks`. | **Expected:** POSIX `'\''` shell escaping for `curl` and backslash-first key/string escaping in `phpArray()`.<br>**Actual:** `BODY='...'` emits unescaped `O'Reilly`, failing `bash -n` (exit code `2`) and risking command injection on `'; <cmd> #`. | `bash -n` exited `2` on `curl` snippet (`M9-09`) | `FlowgramIO-UI/src/features/templates/components/StoreWebhooks.tsx:111-116,125,128` | [17-store-webhooks-curl.png](../images/m9/17-store-webhooks-curl.png) |
| QA-245 | Bug | **High** | Non-transactional template install leaves orphaned CRM objects, pipelines, and workflows on mid-install failure | `M9-07`: Audit `Installer.Install()` when CRM mutations succeed before a failing workflow/record step. | **Expected:** Compensating rollback or persisted partial-install recovery record.<br>**Actual:** Mutates CRM objects/pipelines then sequential workflows before `RecordTemplateInstall`, orphaning earlier resources on error/`ctx30` timeout. | Code audit verified | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/install.go:267-291` (`templates.go:106`) | — |
| QA-246 | Bug | **Medium** | `StoreWebhooks` hardcodes e-commerce copy, `'store-secret'` slot ref, and HMAC-SHA256 signing for all webhook templates | `M9-07` / `M9-09`: Open checklist for non-ecommerce webhook template `[QA-M9-001]`. | **Expected:** Show generic webhook copy, actual missing slot label (or Draft status), and matching `h.verify` header.<br>**Actual:** Displays `'Webhooks for your store'` & `'Turns on when store-secret is connected above'` even with all slots bound. | Observed on `0928a33e-...` (`M9-07`, `M9-09`) | `FlowgramIO-UI/src/features/templates/components/StoreWebhooks.tsx:27-33,65,81-117` (`InstallPage.tsx:38`) | [13-custom-install-before-connect.png](../images/m9/13-custom-install-before-connect.png), [14-custom-install-connected.png](../images/m9/14-custom-install-connected.png), [17-store-webhooks-curl.png](../images/m9/17-store-webhooks-curl.png) |
| QA-247 | Bug | **Medium** | `CredentialDialog` (and shared `Dialog`) ignores `Escape` key for keyboard dismissal | `M9-11`: Open `New credential` dialog via `CredentialPicker` on checklist and press `Escape`. | **Expected:** `Escape` dismisses modal with focus restoration.<br>**Actual:** Modal stayed open (`dismissed: false`) on both custom and E-commerce checklists. | Trusted `Escape` left `New credential` open (`M9-11`) | `FlowgramIO-UI/src/features/workflow-builder/credentials/CredentialDialog.tsx:72-80` & `Dialog.tsx:23-31` | [22-credential-modal-escape.png](../images/m9/22-credential-modal-escape.png) |
| QA-248 | Bug | **Medium** | `depths()` and `createWorkflow()` misclassify disconnected or cyclic action nodes as triggers | `M9-04` / `M9-07`: Audit `depths()` & `createWorkflow()` in `templates/install.go`. | **Expected:** Derive `NodeType` from node registry `Category == "trigger"` and reject cycles/trigger targets in `Validate()`.<br>**Actual:** Any `depth == 0` / unvisited cyclic node gets saved as `NodeType: "trigger"` at `PositionX: 0`. | Code audit verified | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/install.go:369-373,405-431` | — |
| QA-249 | Edge Case | **Medium** | `readInstallBody()` silently truncates `>2 MiB` payloads as `400` invalid JSON; `Parse()`/`Connect()` ignore trailing JSON tokens | `M9-04`: Audit `handler/templates.go` & `templates/bundle.go` JSON decoding. | **Expected:** Enforce `413 Payload Too Large` on `>2 MiB` and reject trailing JSON tokens.<br>**Actual:** `io.LimitReader(..., 2<<20)` truncates silently into `400 'not valid JSON'`; `Decode()` ignores trailing tokens. | Code audit verified | `handler/templates.go:179-190,282` & `templates/bundle.go:111-115` | — |
| QA-250 | Edge Case | **Medium** | `Validate()` misses graph cycles, CRM key/field validation & credential type matching; `activate:false` progress UI is misleading | `M9-04` / `M9-07`: Validate cycles/CRM schemas in `bundle.go` and inspect `InstallPage` for `activate: false`. | **Expected:** Catch malformed CRM schemas & graph cycles at preview; distinguish Draft (`activate: false`) workflows.<br>**Actual:** Shows `'0 of 0 running'` with 0% bar and `'Turns on: <workflow>'` even though workflow stays Draft. | Observed `'0 of 0 running'` & `'Turns on:'` (`M9-07`) | `templates/bundle.go:182-310` & `InstallPage.tsx:36-37,50,54,182` | [13-custom-install-before-connect.png](../images/m9/13-custom-install-before-connect.png), [14-custom-install-connected.png](../images/m9/14-custom-install-connected.png) |
| QA-251 | Edge Case | **Medium** | Built-in `social.json` filename mismatches its key (`social-dm`), causing `/templates/social` to `404` | `M9-02`: Open `/templates/social` directly vs clicking the gallery card (`/templates/social-dm`). | **Expected:** Consistent key/filename (or alias) so `/templates/social` resolves cleanly.<br>**Actual:** `/templates/social-dm` returns `200`, while `/templates/social` returns `404 'No such template'`. | `GET /api/templates/social 404` (`M9-02`) | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/library/social.json:3` (`library.go:32`) | [05-tpl-social.png](../images/m9/05-tpl-social.png) |
| QA-252 | Bug | **Low** | Unhandled promise rejection on clipboard copy failure in `StoreWebhooks` | `M9-09`: Click Copy button in `StoreWebhooks` when clipboard permission is denied or document lacks focus. | **Expected:** Chain `.catch()` with fallback feedback.<br>**Actual:** `writeText().then(...)` has zero `.catch()` handler. | Code audit verified | `FlowgramIO-UI/src/features/templates/components/StoreWebhooks.tsx:134-138` | — |
| QA-253 | Edge Case | **Low** | Invalid template and install routes render bare error `<p>` with zero Back/recovery CTA and inconsistent error casing | `M9-05` / `M9-10`: Visit `/templates/file` (direct), `/templates/nonexistent-qa-m9`, or `/templates/installs/0000...`. | **Expected:** Sentence-cased error banner with `← Templates` recovery link.<br>**Actual:** Bare dead-end red `<p>` (`No such template` vs lowercase `no such template install`) with no CTA. | `GET /api/templates/nonexistent-qa-m9 404` & `installs/0000... 404` | `TemplatePage.tsx:60`; `InstallPage.tsx:31`; `handler/templates.go:147`; `workflow/service/templates.go:65` | [10-file-fresh-navigation-fallback.png](../images/m9/10-file-fresh-navigation-fallback.png), [20-invalid-template-route.png](../images/m9/20-invalid-template-route.png), [21-invalid-install-route.png](../images/m9/21-invalid-install-route.png) |
| QA-254 | Edge Case | **Low** | Backend allows editors to `POST /templates/preview`, but UI disables `'From a file'` for non-owners | `M9-01` / `M9-04`: Compare RBAC middleware against `TemplatesPage` permission guard. | **Expected:** Allow editors to preview uploaded files with Install disabled.<br>**Actual:** `TemplatesPage.tsx:14,63` hides/disables `'From a file'` behind `template:Install`. | Code audit verified | `gateway/internal/middleware/auth.go:175` vs `TemplatesPage.tsx:14,63` | — |
| QA-255 | Edge Case | **Low** | `Installer.Load()` and `Connect()` perform sequential N+1 gRPC calls under a single 30s timeout | `M9-03` / `M9-07`: Audit `Load()` and `Connect()` in `templates/install.go`. | **Expected:** Batch or parallelize workflow/graph reads/updates.<br>**Actual:** `20–60+` sequential gRPC round-trips inside `ctx30` (`30s`) for larger templates. | Code audit verified | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/install.go:494-561` (`templates.go:106`) | — |

---

## 4. Pixel-Level UI/UX Polish Audit (`QA-256`–`QA-263`)

### Visual Review Highlights Across All 28 Screenshots
- **Mobile (`390×844` — `01-templates-390.png`, `06-existing-install-390.png`, `12-custom-preview-390.png`):** Gallery cards stack cleanly (`scrollWidth === 390`), **but** on `InstallPage` (`06-existing-install-390.png`) `pl-8` indentation plus inline `CredentialPicker` + `Connect` button crushes `<select>` to `~80px` (`'Choose a'`) and detaches the red `*` far right (`QA-256`), while `From a file` compresses the gallery subtitle into 5 narrow lines (`QA-262`).
- **Tablet (`768×1024` — `01-templates-768.png`, `06-existing-install-768.png`):** 2-column grid and checklist slots fit cleanly within `768px` with zero horizontal overflow, sharing only `'1 workflows'` (`QA-258`), missing file versions (`QA-259`), and raw UUID breadcrumbs (`QA-261`).
- **Desktop (`1440×900` — 23 captures):** Built-in cards, Enterprise gate banner, special-character literal rendering (`<Test> & "Quotes"`), and Workflow Builder canvas launch align crisply, marred by unescaped `curl` quotes (`QA-244`), store-specific webhook copy on non-store templates (`QA-246`), empty `CRM objects` / `Agents (0)` / `In your CRM` cards (`QA-257`), dangling `'v · from a file'` on nameless invalid bundles (`QA-260`), bare dead-end `404` banners (`QA-253`), and `FlowVerse` branding (`BR-49`–`BR-52`).

| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-256 | **Medium** | Mobile (`390px`) `InstallPage` credential picker squished and truncated to `'Choose a'` | Open `/templates/installs/:id` at `390×844` with unconnected credential slots. | `InstallPage.tsx:186` & `CredentialPicker.tsx:61-91` | [06-existing-install-390.png](../images/m9/06-existing-install-390.png) |
| QA-257 | **Low** | Empty section cards rendered when CRM objects, Agents, or Credentials lists are empty | Inspect `appointments`, `content-planner`, `social-dm`, and `[QA-M9-001]` previews & checklist. | `TemplatePage.tsx:134-186` & `InstallPage.tsx:59-84,106-117` | [02-tpl-appointments.png](../images/m9/02-tpl-appointments.png), [03-tpl-content-planner.png](../images/m9/03-tpl-content-planner.png), [13-custom-install-before-connect.png](../images/m9/13-custom-install-before-connect.png) |
| QA-258 | **Low** | Pluralization bug on gallery cards (`'1 workflows'`) | Inspect Content planner card on `/templates` across desktop/tablet/mobile. | `FlowgramIO-UI/src/features/templates/pages/TemplatesPage.tsx:103-105` | [01-templates-1440.png](../images/m9/01-templates-1440.png), [01-templates-390.png](../images/m9/01-templates-390.png) |
| QA-259 | **Low** | `'Installed from files'` rows omit template version | Inspect `Installed from files` section on `/templates` (`API` already returns `version`). | `TemplatesPage.tsx:117-124` & `api.ts:113` (`templates.go:130,138`) | [01-templates-1440.png](../images/m9/01-templates-1440.png), [16-templates-installed-from-files.png](../images/m9/16-templates-installed-from-files.png) |
| QA-260 | **Low** | Dangling `'v · from a file'` metadata when invalid file omits name and version | Upload `bad-schema.json` with empty `name`/`version` to `/templates/file`. | `FlowgramIO-UI/src/features/templates/pages/TemplatePage.tsx:93-94` | [09-file-problems.png](../images/m9/09-file-problems.png), [10-file-reload-lost.png](../images/m9/10-file-reload-lost.png) |
| QA-261 | **Nit** | Breadcrumb formatting shows raw UUIDs and improper acronym casing (`'Social Dm'`) | Inspect breadcrumbs across `/templates/social-dm`, `/templates/installs/:id`, and `404` routes. | Global breadcrumb mapping for `/templates/:key` & `/templates/installs/:id` | [05-tpl-social.png](../images/m9/05-tpl-social.png), [06-existing-install-1440.png](../images/m9/06-existing-install-1440.png) |
| QA-262 | **Nit** | Mobile (`390px`) `TemplatesPage` header subtitle wraps into 5 narrow lines beside `'From a file'` button | Open `/templates` at `390×844`. | `FlowgramIO-UI/src/features/templates/pages/TemplatesPage.tsx:53-70` | [01-templates-390.png](../images/m9/01-templates-390.png) |
| QA-263 | **Low** | Hardcoded `FlowVerse` branding in template preview/checklist headings, `StoreWebhooks` env var snippets, and template format constants/bundles (`BR-49`–`BR-52`) | `/templates/file`, `/templates/installs/:id`, `StoreWebhooks`, and `services/gateway/internal/templates` (`BR-05` excl.). | `TemplatePage.tsx:189`; `InstallPage.tsx:121`; `StoreWebhooks.tsx:86,98,112`; `bundle.go:26`; `library/*.json:2` | [08-file-bad-format.png](../images/m9/08-file-bad-format.png), [12-custom-preview-1440.png](../images/m9/12-custom-preview-1440.png), [17-store-webhooks-curl.png](../images/m9/17-store-webhooks-curl.png) |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-264`–`QA-267`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|
| QA-264 | **Medium** | No gallery search, category filter, or tag filter | Keyword search and category/edition filtering in `/templates` (API already returns `category` and `tags` on every `TemplateCard`). | `FlowgramIO-UI/src/features/templates/pages/TemplatesPage.tsx:78-110` |
| QA-265 | **Medium** | No uninstall or delete action for template installs | `DELETE /templates/installs/{id}` and UI control to archive/delete stale install records (especially `Installed from files`) or clean up installed workflows. | `services/gateway/internal/router/router.go:284-292`; `TemplatesPage.tsx`; `InstallPage.tsx` |
| QA-266 | **Medium** | No way to view or swap a connected credential from the install checklist | Show bound credential name on `SlotRow` and allow rotating/reconnecting without opening each workflow node individually. | `FlowgramIO-UI/src/features/templates/pages/InstallPage.tsx:185` |
| QA-267 | **Low** | No drag-and-drop JSON import or template export / starter schema download | Drag-and-drop JSON upload zone and downloadable starter template schema/export button. | `FlowgramIO-UI/src/features/templates/pages/TemplatesPage.tsx:60-70` |

---

## 6. Hardcoded Branding Inventory (`BR-49`–`BR-52`)

*(Note: `flowverse.template/v1` and `"FlowVerse does not know whether the guest attended"` in `appointments.json:2,20` are already logged under `BR-05` and intentionally deduplicated here.)*

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-49 | Module 9 (Preview & Checklist UI Heading) | `<Section title="Outside FlowVerse">` & `<h2>Outside FlowVerse</h2>` | `FlowgramIO-UI/src/features/templates/pages/(TemplatePage.tsx:189|InstallPage.tsx:121)` | [12-custom-preview-1440.png](../images/m9/12-custom-preview-1440.png) |
| BR-50 | Module 9 (`StoreWebhooks` Env Var) | `FLOWVERSE_WEBHOOK_SECRET` (Node.js, PHP & curl snippets) | `FlowgramIO-UI/src/features/templates/components/StoreWebhooks.tsx:86,98,112` | [17-store-webhooks-curl.png](../images/m9/17-store-webhooks-curl.png) |
| BR-51 | Module 9 (Gateway Template Format Constant) | `const Format = "flowverse.template/v1"` (surfaced in `400` upload errors) | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/bundle.go:26` | [08-file-bad-format.png](../images/m9/08-file-bad-format.png) |
| BR-52 | Module 9 (Built-in Bundle JSONs; excl. `BR-05`) | `"format": "flowverse.template/v1"` | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/library/(content-planner.json:2|ecommerce.json:2|social.json:2)` | [01-templates-1440.png](../images/m9/01-templates-1440.png) |

---

## 7. Fixture Retention & Hygiene Verification

- **Retained QA Fixtures (per instruction *"Don't remove QA things from now on."*):**
  - `[QA-M9-001] Custom Template <Test> & "Quotes"` install record (`installId: 0928a33e-f814-45be-8068-404ba7f91171`, `/templates/installs/0928a33e-f814-45be-8068-404ba7f91171`), with `AI Model (QA Slot)` bound cleanly.
  - Draft workflow `[QA-M9-001] Custom Webhook Flow` (`workflowId: 471f62f5-5d79-49dd-8bed-67d951388479`, `activate: false`, safely left in **Draft**).
- **Hygiene & Safety:** Zero built-in templates re-installed or duplicated, zero junk credentials created (`Cancel` dismissed `CredentialDialog`), `nativeDialogs: []`, dedicated Chrome QA tab closed cleanly (`tabClosed: true`, `qaTabsRemaining: []`), and zero repository files modified.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **18 / 24** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-244 — Unescaped single quotes in StoreWebhooks curl snippet break Bash syntax and enable shell command injection
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Generated curl and PHP snippets must safely escape all interpolated values (e.g., POSIX single-quote escaping `'\''` for Bash; escaping `\` then `'` for both PHP keys and string values) so copied commands are always syntactically valid and immune to shell injection. Actual: Sample payload `{"event":"qa_test","customer":"O'Reilly <QA>"}` produces `BODY='{"event":"qa_test","customer":"O'Reilly <QA>"}'`, which fails `bash -n` with exit code 2 (`unexpected EOF while looking for matching '"'`). A crafted template sample containing `'; <cmd> #` executes arbitrary shell commands if pasted.

![QA-244 — 17-store-webhooks-curl.png](../images/m9/17-store-webhooks-curl.png)

### QA-246 — StoreWebhooks hardcodes e-commerce copy, 'store-secret' slot ref, and HMAC-SHA256 signing for all webhook templates
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Webhook checklist UI should adapt to generic templates, reference the workflow's actual missing credential slot (or Draft status when `activate: false`), and match the trigger's configured `h.verify` scheme. Actual: On custom template `[QA-M9-001]` (which has no `store-secret` slot and `activate: false`), the UI renders 'Webhooks for your store' and 'Turns on when store-secret is connected above. Calls before that get 404.' even after all slots are connected.

![QA-246 — 13-custom-install-before-connect.png](../images/m9/13-custom-install-before-connect.png)
![QA-246 — 14-custom-install-connected.png](../images/m9/14-custom-install-connected.png)
![QA-246 — 17-store-webhooks-curl.png](../images/m9/17-store-webhooks-curl.png)
![QA-246 — 18-store-webhooks-node.png](../images/m9/18-store-webhooks-node.png)
![QA-246 — 19-store-webhooks-php.png](../images/m9/19-store-webhooks-php.png)

### QA-247 — CredentialDialog (and shared Dialog) ignores Escape key for keyboard dismissal
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Pressing Escape should dismiss the 'New credential' modal per WAI-ARIA Dialog (Modal) accessibility standards. Actual: Pressing Escape leaves the modal open on both custom and E-commerce install checklists (`dismissed: false`, `openAfterEscape: true`).

![QA-247 — 22-credential-modal-escape.png](../images/m9/22-credential-modal-escape.png)

### QA-250 — Validate() misses graph cycles, CRM object/field key validation, and unused/mismatched credential slots; activate:false progress UI is misleading
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: `Validate()` should catch malformed CRM object/field definitions and invalid graph topologies at preview time; `InstallPage` should clearly distinguish Draft-only (`activate: false`) workflows from auto-activating ones. Actual: Malformed CRM definitions pass preview and fail mid-install; `activate: false` installs permanently show '0 of 0 running' and misleading 'Turns on:' text.

![QA-250 — 13-custom-install-before-connect.png](../images/m9/13-custom-install-before-connect.png)
![QA-250 — 14-custom-install-connected.png](../images/m9/14-custom-install-connected.png)

### QA-251 — Built-in social template filename ('social.json') mismatches its key ('social-dm'), causing /templates/social to 404
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Library filename and template key should be consistent (or aliases/redirects handled) so `/templates/social` does not unexpectedly 404 when inferred from filename. Actual: Gallery links to `/templates/social-dm` (200), while `/templates/social` returns HTTP 404 'No such template'.

![QA-251 — 05-tpl-social.png](../images/m9/05-tpl-social.png)

### QA-253 — Invalid template and install routes render bare error <p> with zero Back/recovery CTA and inconsistent error casing
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Error states on `/templates/:key`, `/templates/file`, and `/templates/installs/:id` should include consistent sentence-cased messages and a clear '← Templates' recovery link. Actual: Users hit a dead-end red `<p>` banner with no in-page navigation CTA.

![QA-253 — 10-file-fresh-navigation-fallback.png](../images/m9/10-file-fresh-navigation-fallback.png)
![QA-253 — 20-invalid-template-route.png](../images/m9/20-invalid-template-route.png)
![QA-253 — 21-invalid-install-route.png](../images/m9/21-invalid-install-route.png)

### QA-256 — Mobile (390px) InstallPage credential picker squished and truncated to 'Choose a'
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: At 390px viewport, CredentialPicker and Connect button should stack vertically (`flex-col sm:flex-row`) without excessive `pl-8` left padding so the select dropdown remains readable. Actual: Select dropdown is compressed to ~80px ('Choose a'), required asterisk detaches to the right, and breadcrumb truncates to 'M.. > Te... > I... > 992543b0-5693-409...'.

![QA-256 — 06-existing-install-390.png](../images/m9/06-existing-install-390.png)

### QA-257 — Empty section cards rendered when CRM objects, Agents, or Credentials lists are empty
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Hide or render a compact empty note instead of empty white cards for 'CRM objects', 'Agents (0)', 'You will connect', 'Connect your accounts', and 'In your CRM' when arrays are empty. Actual: Blank bordered cards with headings/hints occupy vertical space on appointments, content-planner, social-dm, and custom templates.

![QA-257 — 02-tpl-appointments.png](../images/m9/02-tpl-appointments.png)
![QA-257 — 03-tpl-content-planner.png](../images/m9/03-tpl-content-planner.png)
![QA-257 — 05-tpl-social.png](../images/m9/05-tpl-social.png)
![QA-257 — 09-file-problems.png](../images/m9/09-file-problems.png)
![QA-257 — 11-file-enterprise-gate.png](../images/m9/11-file-enterprise-gate.png)
![QA-257 — 12-custom-preview-1440.png](../images/m9/12-custom-preview-1440.png)
![QA-257 — 13-custom-install-before-connect.png](../images/m9/13-custom-install-before-connect.png)
![QA-257 — 14-custom-install-connected.png](../images/m9/14-custom-install-connected.png)

### QA-258 — Pluralization bug on gallery cards ('1 workflows')
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Singularize counts when value is 1 (e.g., '1 workflow', '1 CRM object', '1 agent'). Actual: Content planner card displays '1 workflows'.

![QA-258 — 01-templates-1440.png](../images/m9/01-templates-1440.png)
![QA-258 — 01-templates-768.png](../images/m9/01-templates-768.png)
![QA-258 — 01-templates-390.png](../images/m9/01-templates-390.png)
![QA-258 — 16-templates-installed-from-files.png](../images/m9/16-templates-installed-from-files.png)

### QA-259 — 'Installed from files' rows omit template version
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Display `v{o.version}` alongside name and timestamp (the backend already returns `version` in `installSummaryWithName` at `templates.go:130,138`). Actual: Only template name and install timestamp are shown.

![QA-259 — 01-templates-1440.png](../images/m9/01-templates-1440.png)
![QA-259 — 16-templates-installed-from-files.png](../images/m9/16-templates-installed-from-files.png)

### QA-260 — Dangling 'v · from a file' metadata when invalid file omits name and version
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Show a fallback title (e.g., 'Untitled template') and omit the 'v' prefix when `t.version` is empty. Actual: Header renders empty `<h1>` and 'v · from a file'.

![QA-260 — 09-file-problems.png](../images/m9/09-file-problems.png)
![QA-260 — 10-file-reload-lost.png](../images/m9/10-file-reload-lost.png)

### QA-261 — Breadcrumb formatting shows raw UUIDs and improper acronym casing ('Social Dm')
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Display human-readable template title ('Social DM & Comments', 'E-commerce store') in breadcrumbs. Actual: Breadcrumbs display 'Social Dm', raw UUIDs ('992543b0-5693-409d-92fb-8505c2c53091'), and 'Nonexistent Qa M9'.

![QA-261 — 05-tpl-social.png](../images/m9/05-tpl-social.png)
![QA-261 — 06-existing-install-1440.png](../images/m9/06-existing-install-1440.png)
![QA-261 — 20-invalid-template-route.png](../images/m9/20-invalid-template-route.png)
![QA-261 — 21-invalid-install-route.png](../images/m9/21-invalid-install-route.png)

### QA-262 — Mobile (390px) TemplatesPage header subtitle wraps into 5 narrow lines beside 'From a file' button
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Stack the header action button below the description on small screens (`flex-col sm:flex-row`). Actual: Button stays inline on the right, compressing the description column.

![QA-262 — 01-templates-390.png](../images/m9/01-templates-390.png)

### QA-263 — Hardcoded FlowVerse branding in template preview/checklist headings, StoreWebhooks env var snippets, and template format constants/bundles (BR-49–BR-52)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Brand strings, env var names, and format identifiers are configurable/white-labelable without exposing vendor names. Actual: Hardcodes 'Outside FlowVerse' in TemplatePage & InstallPage, 'FLOWVERSE_WEBHOOK_SECRET' across curl/Node/PHP snippets, and 'flowverse.template/v1' in bundle.go & 3 library JSONs.

![QA-263 — 08-file-bad-format.png](../images/m9/08-file-bad-format.png)
![QA-263 — 12-custom-preview-1440.png](../images/m9/12-custom-preview-1440.png)
![QA-263 — 17-store-webhooks-curl.png](../images/m9/17-store-webhooks-curl.png)

### QA-264 — No gallery search, category filter, or tag filter
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Template galleries should support keyword search and category/edition filtering. Actual: No gallery search, category filter, or tag filter is not available.

![QA-264 — 01-templates-1440.png](../images/m9/01-templates-1440.png)

### QA-265 — No uninstall or delete action for template installs
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Workspace owners should be able to archive/delete stale install records (especially from 'Installed from files') and optionally uninstall associated workflows. Actual: No uninstall or delete action for template installs is not available.

![QA-265 — 06-existing-install-1440.png](../images/m9/06-existing-install-1440.png)

### QA-266 — No way to view or swap a connected credential from the install checklist
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Checklists should display which credential is currently bound to a slot and allow rotating/reconnecting it without editing every workflow node manually. Actual: No way to view or swap a connected credential from the install checklist is not available.

![QA-266 — 14-custom-install-connected.png](../images/m9/14-custom-install-connected.png)

### QA-267 — No drag-and-drop JSON import or template export/sample download
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Custom template import typically supports drag-and-drop JSON upload and downloading a starter schema/template JSON. Actual: No drag-and-drop JSON import or template export/sample download is not available.

![QA-267 — 07-file-non-json.png](../images/m9/07-file-non-json.png)
![QA-267 — 12-custom-preview-1440.png](../images/m9/12-custom-preview-1440.png)

### Code / API Audit Findings (No UI Screenshot)

- **QA-245** (*Bug*, **High**): Non-transactional template install leaves orphaned CRM objects, pipelines, and workflows on mid-install failure
- **QA-248** (*Bug*, **Medium**): depths() and createWorkflow() misclassify disconnected or cyclic action nodes as triggers
- **QA-249** (*Edge Case*, **Medium**): readInstallBody() silently truncates >2 MiB payloads as 400 invalid JSON, and Parse()/Connect() ignore trailing JSON tokens
- **QA-252** (*Bug*, **Low**): Unhandled promise rejection on clipboard copy failure in StoreWebhooks
- **QA-254** (*Edge Case*, **Low**): Backend allows editors to POST /templates/preview, but UI disables 'From a file' for non-owners
- **QA-255** (*Edge Case*, **Low**): Installer.Load() and Connect() perform sequential N+1 gRPC calls under a single 30s timeout

<!-- VISUAL_GALLERY_END -->
