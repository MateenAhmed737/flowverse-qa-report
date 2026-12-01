# Module 4 — CRM (Deep QA Report)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Module 4 Step A — Real-UI QA (CRM) (`codex/gpt-6.2-sol`)  
**Visual Pixel & Code Audit (Step B):** Module 4 Step B — Visual Pixel & Code Audit (CRM) (`antigravity/gemini-4-neon`)  
**Summary Counts:** **16 Scenarios** (`10 PASS`, `6 FAIL`, `0 BLOCKED`) · **34 Screenshots Audited** · **32 Findings** (`9 Bug`, `5 Edge Case`, `10 UI/UX`, `8 Missing Feature` — `6 High`, `14 Medium`, `11 Low`, `1 Nit`) · **3 CRM-Specific Hardcoded Branding Entries (`BR-23`–`BR-25`)**

---

## 1. Header & Coverage Scope

- **Routes Audited:** `/crm` (Overview, pipeline summaries, recent records), `/crm/company`, `/crm/contact`, `/crm/deal` (`Table` + `Board` views, search, filters, sorting, column customization, quick-create), `/crm/customer`, `/crm/order`, `/crm/cart`, `/crm/ticket`, `/crm/test`, `/crm/:object/:id` (record detail inline editing, stage bar, related records, activities timeline, Phone consent / Conversations panels, deletion), `/crm/settings` (Schema Editor: custom object creation, field creation/reordering/options/validation, pipeline stage editor/colors/reordering/deletion), `/crm/qa_m4_asset` (custom object table, board, and records), and error routes `/crm/nonexistent_qa_obj` and `/crm/contact/00000000-0000-0000-0000-000000000000`.
- **Viewports Tested:** Desktop (`1440×900` & `1200×900` CSS px), Tablet (`768×1024`), Mobile (`390×844`).
- **Codebases Inspected:** `FlowgramIO-UI/src/features/crm/(api.ts|format.ts|starter.ts|useCrmObjects.ts|components/FieldInput.tsx|components/RecordDialog.tsx|components/ObjectIcon.tsx|pages/CrmHome.tsx|pages/ObjectPage.tsx|pages/RecordPage.tsx|pages/SchemaPage.tsx)`, `FlowgramIO-UI/src/features/conversations/components/(RecordConversations.tsx|Consent.tsx)`, `FlowgramIO-UI/src/shared/(components/shell/ModuleNav.tsx|components/common/ConfirmationDialog.tsx|utils/date.ts)`, `Flowgram-Core-GO-Services-Based-Engine/services/crm/(internal/service/service.go|internal/store/store.go|internal/store/validate.go|db/schema/000001_crm.up.sql|go.mod)`, and `services/gateway/internal/handler/crm.go`.
- **Test Tag Prefix:** `[QA-M4-001]`–`[QA-M4-003]`, `[QA-M4-OBJ]`, `[QA-M4-PIPE]`, `qa_m4_asset`.

---

## 2. Complete 16-Scenario Real-UI Execution Log

| # | Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M4-01 | Overview | Overview shows object and record counts, Sales stages and recent records at desktop, tablet and mobile breakpoints | **PASS** | Overview displays `12 records across 8 objects`, Sales/Orders/Tickets pipeline counts, and recently updated records cleanly on desktop & tablet; `390px` mobile shows an inner horizontal scrollbar and a locked `60px` icon-only rail (`QA-123`), while triggering 31+ concurrent HTTP calls on mount (`QA-119`). | [01-crm-overview-1440.png](../images/m4/01-crm-overview-1440.png), [01-crm-overview-768.png](../images/m4/01-crm-overview-768.png), [01-crm-overview-390.png](../images/m4/01-crm-overview-390.png) |
| M4-02 | Companies | Empty company name and invalid URL rejected; valid company persists & displays special characters literally | **PASS** | Blank Name returned HTTP `400` (`Name is required on Company`), invalid Website triggered URL validation, and `[QA-M4-001] Acme & <Co> "Test"` persisted and rendered literally after hard reload. Stale error banner stayed visible during subsequent edits (`QA-114`). | [02-company-validation.png](../images/m4/02-company-validation.png), [03-company-created.png](../images/m4/03-company-created.png) |
| M4-03 | Contacts & Relation Lookup | Contact form validates email, supports company lookup and persists email & linked company | **FAIL** | Email validation (`400`) and final persisted company relation passed after reload, **but** searching `"Acme"` in the Company `RelationPicker` immediately showed false `"No matches"` while `"QA-M4"` found the same record because `RelationPicker` lacks a loading state during its 200ms debounce + ~250ms XHR window (`QA-110`). | [04-contact-dialog.png](../images/m4/04-contact-dialog.png), [05-contact-list.png](../images/m4/05-contact-list.png) |
| M4-04 | Deals | Both named deals persist with specified amounts and Enterprise Deal retains both relations | **PASS** | `[QA-M4-001] Enterprise Deal` (`12,500`, linked to Contact & Company) and `[QA-M4-002] Followup Deal` (`4,500`) both persisted cleanly across hard reloads. | Verified via `/crm/deal` & Detail pages (`09-board-1440.png`) |
| M4-05 | Table Controls | Search, stage & choice filters, two-direction sort and column preferences work; audit CSV and bulk controls | **PASS** | Search, stage filter, choice filter (`Status`), asc/desc `Name` sorting, and column hide/persist/restore via `Show the columns with data` all persisted across reload. CSV import/export & bulk actions are absent (`QA-133`). | [06-table-filters-columns.png](../images/m4/06-table-filters-columns.png), [07-table-tablet.png](../images/m4/07-table-tablet.png), [08-table-mobile.png](../images/m4/08-table-mobile.png) |
| M4-06 | Kanban Board | Board shows per-stage counts & sums, supports drag and quick-create, and scrolls horizontally at tablet/mobile | **FAIL** | Per-stage counts, quick-create (`+ New in New`), and tablet/mobile horizontal scrolling worked, **but** pointer drag-and-drop repeatedly failed to move cards (`New -> Qualified`, `Proposal -> Won`, zero `PATCH` calls fired) due to fragile HTML5-only DnD with no pointer/touch/keyboard/menu fallback (`QA-109`), plus silent 500-record truncation (`QA-116`) and raw `29,323 amount` subtotals (`QA-127`). | [09-board-1440.png](../images/m4/09-board-1440.png), [10-board-drag-after.png](../images/m4/10-board-drag-after.png), [11-board-768.png](../images/m4/11-board-768.png), [12-board-390.png](../images/m4/12-board-390.png) |
| M4-07 | Record Detail & Relations | Detail stage changes, field edits & clears survive reload; audit empty-field toggles and reverse relation links | **PASS** | Stage update (`Proposal`), Amount edit/clear, and reverse relation links (`Company -> Contact/Deal`, `Contact -> Deal`) persisted and navigated cleanly. `RelatedRecords` flashed `0 / None` on initial render (`QA-117`), `clear` overlapped relation text (`QA-112`), and `Hide empty fields` was absent (`QA-128`). | [13-detail-desktop.png](../images/m4/13-detail-desktop.png), [14-detail-768.png](../images/m4/14-detail-768.png), [15-detail-390.png](../images/m4/15-detail-390.png), [16-company-related.png](../images/m4/16-company-related.png) |
| M4-08 | Activities & Conversations | All 4 activity types, task completion & due date persist; audit time, activity controls & Conversations | **FAIL** | Note, Task, Call, and Email persisted with task completion, **but** `Phone consent` rendered an empty white card shell (`QA-113`), `Conversations` vanished on 0 threads (`QA-136`), activity Edit/Delete/Filter UI is missing despite existing APIs (`QA-131`), task `dueAt` uses UTC midnight (`QA-118`), and relation `clear` overlapped Contact's company text (`QA-112`). | [17-activities.png](../images/m4/17-activities.png), [18-contact-conversations.png](../images/m4/18-contact-conversations.png) |
| M4-09 | Schema Objects | Settings responds at 3 CSS widths; invalid & duplicate keys rejected and custom object persists | **PASS** | Invalid key (`123bad` -> `400`) and duplicate key (`company` -> `409`) were rejected cleanly, and `[QA-M4-OBJ] Asset` persisted across Schema, Overview, and left nav. Mobile header lacked gap/wrap (`QA-123`) and `Save` stayed active when clean (`QA-129`). | [19-settings-objects.png](../images/m4/19-settings-objects.png), [20-object-validation.png](../images/m4/20-object-validation.png), [21-settings-mobile.png](../images/m4/21-settings-mobile.png) |
| M4-10 | Schema Fields | Field types, comma input, repositioning, Required & contact relation configuration via Schema | **FAIL** | Reordering, `Required` toggle, and paste worked, **but** typing `Alpha, Beta, Gamma` character-by-character erased commas and spaces immediately (`AlphaBetaGamma`, `QA-108`) and backend `user` field type was absent from the UI picker (`QA-115`). | [23-select-options-typing.png](../images/m4/23-select-options-typing.png), [22-custom-fields.png](../images/m4/22-custom-fields.png) |
| M4-11 | Custom Record | Custom record validates fields, retains submitted values after reload and preserves local date & time | **FAIL** | Server validation rejected bad values (`400`) and scalar/choice/relation fields persisted, **but** entering `2026-12-01T14:30` (`Asia/Karachi`) immediately shifted 5 hours back to `09:30 AM` and reloaded as `09:30 AM` (`QA-107`). Asset detail also showed empty `Phone consent` card (`QA-113`) & relation `clear` overlap (`QA-112`). | [24-custom-record-form.png](../images/m4/24-custom-record-form.png), [25-custom-record-detail.png](../images/m4/25-custom-record-detail.png) |
| M4-12 | Custom Pipeline | Custom pipeline & stage edits, reorder and deletion persist and reflect on custom board | **PASS** | `[QA-M4-PIPE] Asset Lifecycle` creation, stage edits/reordering (`In Service`, `Intake`), `Retired` removal, and custom Board columns (`In Service`, `Intake`, `No stage`) persisted across hard reload. Mixed British `"Colour"` / `"Stage colour"` with `"Gray"` (`QA-122`). | [26-custom-pipeline.png](../images/m4/26-custom-pipeline.png), [27-custom-board.png](../images/m4/27-custom-board.png) |
| M4-13 | Modals & Confirmations | Escape behavior across record/object/field/pipeline editors & verbatim native destructive dialog audit | **FAIL** | Pressing `Escape` left `RecordDialog` open with background focus ring still active (`QA-111`); all 3 delete flows (record, pipeline, object) triggered blocking native `window.confirm()` prompts instead of `ConfirmationDialog` (`QA-121`), while field/stage deletes had no confirmation. | [28-modal-escape.png](../images/m4/28-modal-escape.png) |
| M4-14 | Error Routes | Invalid object and missing record show recoverable states with verified HTTP statuses | **PASS** | `/crm/nonexistent_qa_obj` rendered clear recoverable state + `Back to the CRM`; `/crm/contact/00000000-0000-0000-0000-000000000000` returned API `404` without crashing, though bare lowercase `'no such record'` lacked a recovery link (`QA-124`). | [29-invalid-object.png](../images/m4/29-invalid-object.png), [30-missing-record.png](../images/m4/30-missing-record.png) |
| M4-15 | Runtime & Post-Delete | Delete record and observe post-delete network/console for 4s; aggregate all 4xx/5xx & pageerrors | **PASS** | Deleting `[QA-M4-001] Laptop #1` returned `204` with zero follow-up `/activities` `404` polling errors during 4s observation; all 9 HTTP 4xx events (`6× 400`, `2× 404`, `1× 409`) were intentional negative tests and 3 pageerrors came from a browser extension. | Verified in `ui_findings.json` network/console capture |
| M4-16 | Cleanup | Delete all `[QA-M4-*]` fixtures via UI, compare post-cleanup inventory with baseline, close CDP tab | **PASS** | Removed all QA records, `[QA-M4-PIPE]` pipeline, and `[QA-M4-OBJ]` object cleanly via UI; hard reloads across all 10 CRM routes matched exact pre-test baseline (`12 records across 8 objects`); CDP tab closed (`qaTabsRemaining: []`). | [31-cleanup-crm.png](../images/m4/31-cleanup-crm.png), [32-cleanup-settings.png](../images/m4/32-cleanup-settings.png) |

---

## 3. Functional Bugs & Edge Cases (`QA-107`–`QA-120`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-107 | Bug | **High** | Datetime field shifts backward by local UTC offset (5 hours in Asia/Karachi) immediately on entry and reload | Create a custom datetime field on a CRM object, open `+ New record`, enter `2026-12-01T14:30` (Asia/Karachi UTC+5), submit, and hard reload detail. | **Expected:** Entering `2026-12-01T14:30` displays `12/01/2026 02:30 PM` during entry and after save/reload.<br>**Actual:** Immediately jumped to `09:30 AM` in the form and persisted/reloaded as `2026-12-01T09:30`. | `POST /api/crm/objects/qa_m4_asset/records` -> `200` (persisted `2026-12-01T09:30:00.000Z`). | `FlowgramIO-UI/src/features/crm/components/FieldInput.tsx:34-38` converts local `datetime-local` to UTC ISO via `new Date(e.target.value).toISOString()` and feeds `String(value).slice(0, 16)` back without local conversion. | [24-custom-record-form.png](../images/m4/24-custom-record-form.png), [25-custom-record-detail.png](../images/m4/25-custom-record-detail.png) |
| QA-108 | Bug | **High** | Choice and Multiple choice schema options input strips commas and spaces on every keystroke | Open Schema (`/crm/settings`), add a Choice or Multiple choice field, and type `Alpha, Beta, Gamma` character-by-character into Options. | **Expected:** Delimiters preserved cleanly while typing multiple options.<br>**Actual:** Erased every comma and space immediately, collapsing into single option `AlphaBetaGamma`. | None | `FlowgramIO-UI/src/features/crm/pages/SchemaPage.tsx:203-205` parses `e.target.value.split(",").map(s => s.trim()).filter(Boolean)` directly into array state on every keystroke. | [23-select-options-typing.png](../images/m4/23-select-options-typing.png) |
| QA-109 | Bug | **High** | Kanban board drag-and-drop fails to move cards under pointer drag and lacks keyboard, touch, or menu fallback | Open `/crm/deal?view=board` and drag `[QA-M4-001] Enterprise Deal` from `New` onto `Qualified` (or next column). | **Expected:** Dragging across stages moves the card, fires `PATCH /crm/records/{id}`, and persists on reload.<br>**Actual:** Repeated verified pointer drags left card in original column with zero `PATCH` requests. | Zero `PATCH /crm/records/{id}` emitted during verified pointer drags. | `FlowgramIO-UI/src/features/crm/pages/ObjectPage.tsx:384-427` relies solely on HTML5 DnD on clickable `<div>` cards (no pointer/touch/keyboard/menu fallback; `onDragLeave` child flicker). | [10-board-drag-after.png](../images/m4/10-board-drag-after.png) |
| QA-110 | Bug | **Medium** | `RelationPicker` renders false `"No matches"` while debouncing/fetching and lacks loading state, label association, and keyboard navigation | Open `+ New contact`, focus Company lookup, type `Acme`, and observe dropdown immediately. | **Expected:** Loading indicator while querying; displays matching companies for any title substring.<br>**Actual:** Rendered false `"No matches"` during the debounce/fetch window while `"QA-M4"` succeeded. | 200ms debounce + ~250ms XHR RTT on `GET /api/crm/objects/company/records?q=Acme`. | `FieldInput.tsx:83-128` initializes `options` to `[]` with no `loading` state; backend `store.go:357-359` supports `ILIKE`; `FieldInput` also lacks `id` for `<label htmlFor>`, has racy `onBlur` timer (`150ms`), and no Arrow/Enter/Escape keys. | [04-contact-dialog.png](../images/m4/04-contact-dialog.png) |
| QA-111 | Bug | **Medium** | `RecordDialog` ignores `Escape` key, lacks ARIA dialog semantics, and fails to trap or move keyboard focus | Open `RecordDialog` and press `Escape`; inspect focus ring & ARIA attributes. | **Expected:** Pressing `Escape` dismisses modal; focus moves into and traps inside dialog.<br>**Actual:** Dialog remained open while background `+ New ...` button kept its focus ring. | None | `FlowgramIO-UI/src/features/crm/components/RecordDialog.tsx:44-105` uses a raw `<div>` modal with no `keydown` `Escape` handler, no `role="dialog"` / `aria-modal="true"`, and no focus management. | [28-modal-escape.png](../images/m4/28-modal-escape.png) |
| QA-112 | Bug | **Medium** | `RelationPicker` `clear` button visually overlaps selected record titles at desktop (`1200px`) and mobile (`390px`) | Open Contact, Deal, or custom Asset detail with a linked record name >20 chars. | **Expected:** Right padding or flex layout prevents selected title text from hitting `clear`.<br>**Actual:** Selected record names collide directly over the `clear` button text. | None (CSS layout overlap). | `FieldInput.tsx:109,120` applies `px-3` (`12px` right padding) while overlaying `clear` at `right-2 top-2`. | [15-detail-390.png](../images/m4/15-detail-390.png), [25-custom-record-detail.png](../images/m4/25-custom-record-detail.png) |
| QA-113 | Bug | **Medium** | Empty `"Phone consent"` card shell renders on Contact and non-person custom objects when consent data fails or is unavailable | Open Contact detail or non-person `[QA-M4-OBJ] Asset` detail with a filled phone field and 0 threads. | **Expected:** Show loading/status content inside card (or omit card) and scope consent appropriately.<br>**Actual:** Renders a blank white card shell containing only the `Phone consent` heading. | `RecordConversations` renders card wrapper around `null` `ConsentStrip`. | `RecordPage.tsx:214` mounts `<RecordConversations>` on all objects with phone values; `RecordConversations.tsx:45-50` unconditionally mounts card when `Consent.tsx:58` returns `null`. | [18-contact-conversations.png](../images/m4/18-contact-conversations.png), [25-custom-record-detail.png](../images/m4/25-custom-record-detail.png) |
| QA-114 | Bug | **Medium** | Stale server validation error stays visible in `RecordDialog` after the user edits fields | Submit invalid input in `RecordDialog` (e.g., blank Name or bad Email), then edit the field without clicking Create again. | **Expected:** Editing clears or revalidates the stale error banner.<br>**Actual:** Red error banner remains onscreen contradicting edited input. | Prior `POST .../records -> 400`. | `RecordDialog.tsx:70` updates state (`setData`) without calling `setError(null)`. | [02-company-validation.png](../images/m4/02-company-validation.png), [04-contact-dialog.png](../images/m4/04-contact-dialog.png) |
| QA-115 | Edge Case | **Medium** | Backend/TS `"user"` field type is missing from CRM schema UI picker, `FieldInput`, and formatter | Open `/crm/settings` -> `Add field` -> inspect Type `<select>`. | **Expected:** `User` field type selectable and rendered as member picker/display name.<br>**Actual:** Dropdown stops at 13 types and omits `User`. | Backend `validate.go` supports `user`; UI hides it. | `services/crm/internal/store/validate.go:35,207` and `crm/api.ts:10` define `"user"`, but `api.ts:12-26` (`FIELD_TYPES`), `FieldInput.tsx:23-79`, and `format.ts:7-24` omit it. | [22-custom-fields.png](../images/m4/22-custom-fields.png) |
| QA-116 | Edge Case | **Medium** | Board silently truncates at 500 records without warning, pagination, or accurate column totals | Open `/crm/<obj>?view=board` on >500 records. | **Expected:** Server-side stage totals / per-column pagination or visible truncation notice.<br>**Actual:** Silently caps loaded board records at 500 and ignores `r.total`. | `GET .../records?limit=500&sort=updated_at&desc=true`. | `ObjectPage.tsx:325-330` fetches `limit: 500` (matching `store.go:395-397` ceiling) and discards `r.total`. | [09-board-1440.png](../images/m4/09-board-1440.png) |
| QA-117 | Bug | **Low** | `RelatedRecords` flashes false `"0 / None"` state while loading and silently swallows fetch errors | Navigate to a Company detail page with linked Contacts/Deals. | **Expected:** Loading state until relation queries resolve; inline error on failure.<br>**Actual:** Flashes `Contacts · 0 / None` & `Deals · 0 / None` before linked records appear. | Silent `.catch(() => undefined)` while relation queries run. | `RecordPage.tsx:237-266` initializes `lists` as `{}` with no loading flag and swallows errors at line 245. | [03-company-created.png](../images/m4/03-company-created.png), [16-company-related.png](../images/m4/16-company-related.png) |
| QA-118 | Edge Case | **Low** | Task due date serialization uses UTC midnight (`new Date('YYYY-MM-DD').toISOString()`), shifting dates backward 1 day in negative UTC offsets | Create a Task activity with a Due date in a UTC- timezone client. | **Expected:** Calendar day preserved across all client timezones.<br>**Actual:** Stored as `YYYY-MM-DDT00:00:00.000Z` and formatted via local timezone (`-1 day` in Americas). | `POST /crm/records/:id/activities` (`dueAt` UTC midnight). | `RecordPage.tsx:312` (`new Date(due).toISOString()`) + `shared/utils/date.ts:75-78` local `toLocaleDateString`. | [17-activities.png](../images/m4/17-activities.png) |
| QA-119 | Edge Case | **Low** | `CrmHome` overview triggers an N+1 HTTP request storm (`31+` concurrent requests) on every mount | Open `/crm` Overview with Network inspector open. | **Expected:** Single aggregated summary endpoint for overview counts & recent records.<br>**Actual:** Fires `O(objects + stages)` concurrent XHR requests on every mount. | 31+ concurrent `GET /crm/pipelines` & `/crm/objects/*/records` calls. | `FlowgramIO-UI/src/features/crm/pages/CrmHome.tsx:83-109` fans out one query per object + per pipeline stage + per recent list. | [01-crm-overview-1440.png](../images/m4/01-crm-overview-1440.png) |
| QA-120 | Edge Case | **Low** | Activity timeline displays teammate actors as anonymous `"Member"` because backend never populates `ActorName` for users | Inspect activities created by another workspace user on a record detail page. | **Expected:** Shows teammate display name and avatar/initials.<br>**Actual:** All non-self human activities display anonymous `"Member"`. | `GET /crm/records/:id/activities` returns empty `actorName`. | `services/crm/internal/service/service.go:63` returns `who.UserID, "", nil`; `RecordPage.tsx:361` hardcodes `"Member"`. | [17-activities.png](../images/m4/17-activities.png) |

---

## 4. Pixel-Level UI/UX Polish Audit (`QA-121`–`QA-130`)

### Visual Review Highlights Across All 34 Screenshots
- **Mobile (`390×844` — `01-crm-overview-390.png`, `08-table-mobile.png`, `12-board-390.png`, `15-detail-390.png`, `21-settings-mobile.png`):** Permanent `60px` icon-only `ModuleNav` rail compresses main content to ~280–315px with duplicate `Users` icons (`Contacts`/`Customers`), introduces an inner horizontal scrollbar on Overview (`01-crm-overview-390.png`), crushes the Schema header `Company` flush against `Delete` (`21-settings-mobile.png`), and lets selected relation names smash onto `clear` (`15-detail-390.png`).
- **Desktop / Laptop (`1200×900` — `17-activities.png`, `18-contact-conversations.png`, `22-custom-fields.png`, `23-select-options-typing.png`, `24-custom-record-form.png`, `25-custom-record-detail.png`, `26-custom-pipeline.png`, `28-modal-escape.png`, `30-missing-record.png`):** `SchemaPage`'s 5-column grid truncates `Label` and `Type` labels mid-word (`Date and tir`, `Multiple cho`, `Link to reco`); `Phone consent` leaves an empty white box; `clear` overlaps long relation names even at `1200px`; missing records render bare `'no such record'` without recovery navigation.

| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-121 | **Medium** | Native browser `window.confirm()` used for all CRM destructive actions instead of custom SaaS confirmation modal | Click Delete on Record, Object, or Pipeline. | `RecordPage.tsx:97`, `SchemaPage.tsx:116,307` call `window.confirm()` instead of `ConfirmationDialog.tsx`. | [13-detail-desktop.png](../images/m4/13-detail-desktop.png), [26-custom-pipeline.png](../images/m4/26-custom-pipeline.png) |
| QA-122 | **Medium** | British spelling `"Colour"` / `"Stage colour"` mixed with American `"Gray"` in `SchemaPage` pipeline editor | Schema > Pipelines table. | `SchemaPage.tsx:336,351`. | [26-custom-pipeline.png](../images/m4/26-custom-pipeline.png) |
| QA-123 | **Medium** | Mobile `390px` layout suffers from locked `60px` icon-only sidebar, overview horizontal scrollbar, and header crowding | `/crm`, `/crm/contact`, `/crm/settings` at `390×844`. | `ModuleNav.tsx:28,51,94`, `CrmHome.tsx:155`, `SchemaPage.tsx:128`. | [01-crm-overview-390.png](../images/m4/01-crm-overview-390.png), [21-settings-mobile.png](../images/m4/21-settings-mobile.png) |
| QA-124 | **Medium** | Missing record 404 screen shows bare lowercase red text with no recovery link | `/crm/contact/00000000-0000-0000-0000-000000000000`. | `RecordPage.tsx:106-108` omits recovery link present in `ObjectPage.tsx:41-45`. | [30-missing-record.png](../images/m4/30-missing-record.png) |
| QA-125 | **Low** | `SchemaPage` field editor grid clips `Label`, `Key`, and `Type` dropdown text at `1200px` | `/crm/settings` -> Fields grid at `1200×900`. | `SchemaPage.tsx:183,189`. | [22-custom-fields.png](../images/m4/22-custom-fields.png), [26-custom-pipeline.png](../images/m4/26-custom-pipeline.png) |
| QA-126 | **Low** | `RecordDialog`, `ObjectPage`, and `SchemaPage` blindly lowercase custom object labels, mangling acronyms | `[QA-M4-OBJ] Asset` -> `New [qa-m4-obj] asset`. | `RecordDialog.tsx:56`, `ObjectPage.tsx:106,249,306`, `SchemaPage.tsx:254`. | [24-custom-record-form.png](../images/m4/24-custom-record-form.png), [27-custom-board.png](../images/m4/27-custom-board.png) |
| QA-127 | **Low** | Board monetary column subtotals lack currency symbol and display raw lowercase field label (`29,323 amount`) | `/crm/deal?view=board` column headers. | `ObjectPage.tsx:358-363,406-408`. | [09-board-1440.png](../images/m4/09-board-1440.png), [10-board-drag-after.png](../images/m4/10-board-drag-after.png) |
| QA-128 | **Low** | `"Show empty fields"` has no `"Hide empty fields"` toggle and never activates on `<=4` empty fields | `/crm/deal/:id` or `/crm/contact/:id`. | `RecordPage.tsx:113-116,204-209`. | [13-detail-desktop.png](../images/m4/13-detail-desktop.png) |
| QA-129 | **Nit** | `SchemaPage` `Save` button stays visually active when clean and `New object` editor lacks a `Cancel` button | `/crm/settings` default view and `+ New object`. | `SchemaPage.tsx:138-141`. | [19-settings-objects.png](../images/m4/19-settings-objects.png), [20-object-validation.png](../images/m4/20-object-validation.png) |
| QA-130 | **Low** | Hardcoded `FlowVerse` / `Flowgram` branding identifiers in CRM event namespace, Phone consent copy, and Go module paths (`BR-23`–`BR-25`) | CRM API event constant, Phone consent modal copy, Go module imports. | `crm/api.ts:200`, `Consent.tsx:143`, `services/crm/go.mod:1` & `gateway/internal/handler/crm.go:10-11`. | [18-contact-conversations.png](../images/m4/18-contact-conversations.png) |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-131`–`QA-138`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|
| QA-131 | **High** | No Activity Edit, Delete, or Type Filtering UI (despite backend & gateway endpoints already existing) | Edit notes/tasks, delete mistaken entries, filter timeline by All/Notes/Tasks/Calls/Emails, and set task due times. | `services/crm/internal/service/service.go:677-702`, `gateway/handler/crm.go:176-191`, `crm/api.ts:194-196` vs `RecordPage.tsx:348-372` |
| QA-132 | **High** | No Record Owner assignment or filtering UI (despite backend `ownerId` support) | Assign a teammate Owner on create/detail, display Owner on table/board cards, and filter by Owner / "My records". | `000001_crm.up.sql:47`, `service.go:459,499-501`, `gateway/crm.go:125,142`, `api.ts:71` vs `api.ts:152-164`, `RecordDialog.tsx`, `ObjectPage.tsx`, `RecordPage.tsx` |
| QA-133 | **High** | No Bulk Selection, Bulk Actions (bulk update stage/owner/field, bulk delete), or CSV Import/Export | Row checkboxes with bulk delete/stage/owner actions and CSV import (field mapping) + CSV export of filtered views. | `ObjectPage.tsx:192-292` and `services/gateway/internal/handler/crm.go` |
| QA-134 | **Medium** | No Board Search, Filtering, or Stage Pagination | Board shares search & filters with Table view and paginates per stage with accurate server-side stage totals. | `ObjectPage.tsx:313-448` |
| QA-135 | **Medium** | No Advanced Multi-Field Filter Builder, Date Range Filters, or Saved Views | Filter on date bounds, numeric ranges, booleans, relations, and save named AND/OR views. | `service.go:398-405` (`Before`/`After`) ignored by `gateway/crm.go:107-123`; `ObjectPage.tsx:192-216` |
| QA-136 | **Medium** | No Conversations Empty State or Quick-Start Action on CRM Contact Records | Always render Conversations panel on Contacts with an empty state and CTA to start a thread or open Inbox. | `FlowgramIO-UI/src/features/conversations/components/RecordConversations.tsx:43-51` |
| QA-137 | **Low** | No Duplicate Detection, Record Merging, or Field/Object Audit History | Warn on duplicate email/domain creation, support record merge, and record field/stage change history in timeline. | `services/crm/internal/store/store.go` & `FlowgramIO-UI/src/features/crm/` |
| QA-138 | **Low** | No Custom Object Ordering or Icon Preview in `SchemaPage` | Visual icon previews in picker and drag/sort control to reorder CRM objects in navigation. | `SchemaPage.tsx:160-167` & `store.go:101` |

---

## 6. Hardcoded Branding Inventory (`BR-23`–`BR-25`)

*(Global topbar `FlowVerse` logo in `Logo.tsx:26,35` is visible on all CRM screens and already tracked under `BR-06`.)*

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-23 | Module 4 (CRM DOM Event Namespace) | `flowverse:crm-objects-changed` | `FlowgramIO-UI/src/features/crm/api.ts:200` | — |
| BR-24 | Module 4 (CRM Phone Consent Modal) | `No calls from FlowVerse to this number, by people or agents.` | `FlowgramIO-UI/src/features/conversations/components/Consent.tsx:143` | [18-contact-conversations.png](../images/m4/18-contact-conversations.png) |
| BR-25 | Module 4 (Go Module & Gateway Imports) | `github.com/RedFC/Flowgram-Core-GO-Services-Based-Engine/services/crm` | `services/crm/go.mod:1` & `services/gateway/internal/handler/crm.go:10-11` | — |

---

## 7. Cleanup & Hygiene Verification

- **Verified Clean (`cleanup.verifiedClean === true`):**
  - Removed all created `[QA-M4-001]`–`[QA-M4-003]` Company, Contact, Deal, and Asset records, `[QA-M4-PIPE] Asset Lifecycle` pipeline, and `[QA-M4-OBJ] Assets` custom object through native UI confirmation dialogs across `/crm/*` and `/crm/settings`.
  - Post-cleanup hard reloads across `/crm`, `/crm/company`, `/crm/contact`, `/crm/deal`, `/crm/customer`, `/crm/order`, `/crm/cart`, `/crm/ticket`, `/crm/test`, and `/crm/settings` matched the pre-test baseline (`12 records across 8 objects`, `objectCountsMatch: true`, [31-cleanup-crm.png](../images/m4/31-cleanup-crm.png), [32-cleanup-settings.png](../images/m4/32-cleanup-settings.png)).
  - Dedicated CDP tab closed cleanly (`tabClosed: true`, `qaTabsRemaining: []`). Zero repository files modified.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **32 / 32** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-107 — Datetime field shifts backward by local UTC offset (5 hours in Asia/Karachi) immediately on entry and reload
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Entering 2026-12-01T14:30 local time should display 12/01/2026 02:30 PM during entry and after save/reload in the same timezone. Actual: Value immediately jumped from 14:30 to 09:30 AM in the form and persisted/reloaded as 2026-12-01T09:30 (12/01/2026 09:30 AM).

![QA-107 — 24-custom-record-form.png](../images/m4/24-custom-record-form.png)

### QA-108 — Choice and Multiple choice schema options input strips commas and spaces on every keystroke
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Users can type comma-separated options preserving delimiters until blur/save or using a tag/chip input. Actual: Typing "Alpha, Beta, Gamma" character-by-character erased every comma and space and collapsed the value into `AlphaBetaGamma`.

![QA-108 — 23-select-options-typing.png](../images/m4/23-select-options-typing.png)

### QA-109 — Kanban board drag-and-drop fails to move cards under pointer drag and lacks keyboard, touch, or menu fallback
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Dragging a deal card moves the card, fires PATCH /crm/records/{id}, and persists across reload. Actual: Repeated verified mouse drags did not trigger a stage move or PATCH request; the card remained in its original column.

![QA-109 — 10-board-drag-after.png](../images/m4/10-board-drag-after.png)

### QA-110 — RelationPicker renders false 'No matches' while debouncing/fetching and lacks loading state, label association, and keyboard navigation
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Relation search shows a loading state while querying and displays matching companies for any substring. Actual: Searching "Acme" immediately displayed "No matches" during the debounce/fetch window while a subsequent "QA-M4" query returned the company.

![QA-110 — 04-contact-dialog.png](../images/m4/04-contact-dialog.png)

### QA-111 — RecordDialog ignores Escape key, lacks ARIA dialog semantics, and fails to trap or move keyboard focus
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Pressing Escape dismisses RecordDialog, and focus moves into and remains trapped inside the open dialog. Actual: Pressing Escape left RecordDialog open while the background "+ New [qa-m4-obj] asset" button kept its visible focus outline.

![QA-111 — 28-modal-escape.png](../images/m4/28-modal-escape.png)

### QA-112 — RelationPicker 'clear' button visually overlaps selected record titles at desktop (1200px) and mobile (390px)
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Right padding or a flex layout truncates selected titles cleanly without hitting 'clear'. Actual: Selected record names collide directly over the 'clear' button text across detail views at 1200px and 390px.

![QA-112 — 15-detail-390.png](../images/m4/15-detail-390.png)

### QA-113 — Empty 'Phone consent' card shell renders on Contact and non-person custom objects when consent data fails or is unavailable
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Show loading/status content inside card (or omit card) and scope consent appropriately. Actual: Both Contact detail and custom Asset detail display an empty white "Phone consent" card with blank space under the heading.

![QA-113 — 18-contact-conversations.png](../images/m4/18-contact-conversations.png)

### QA-114 — Stale server validation error stays visible in RecordDialog after the user edits fields
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Editing a field clears or revalidates the error banner. Actual: After correcting Name or Email, the red banner stayed visible showing the previous validation error until Create was clicked again.

![QA-114 — 02-company-validation.png](../images/m4/02-company-validation.png)

### QA-115 — Backend/TS 'user' field type is missing from CRM schema UI picker, FieldInput, and formatter
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Backend-supported field types including User / Workspace Member are selectable and render cleanly. Actual: SchemaPage Type dropdown only offers 13 types and omits User.

![QA-115 — 22-custom-fields.png](../images/m4/22-custom-fields.png)

### QA-116 — Board silently truncates at 500 records without warning, pagination, or accurate column totals
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Paginate per column / fetch server-side stage totals or warn when truncated. Actual: Board hard-caps at 500 records and ignores `r.total` with zero user indication.

![QA-116 — 09-board-1440.png](../images/m4/09-board-1440.png)

### QA-117 — RelatedRecords flashes false '0 / None' state while loading and silently swallows fetch errors
**Category:** Bug · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Loading indicator until queries resolve; inline error if loading fails. Actual: Company detail flashes `Contacts · 0 / None` and `Deals · 0 / None` before linked records pop in.

![QA-117 — 03-company-created.png](../images/m4/03-company-created.png)

### QA-118 — Task due date serialization uses UTC midnight (`new Date('YYYY-MM-DD').toISOString()`), shifting dates backward 1 day in negative UTC offsets
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Date-only task due dates preserve the selected calendar day across all timezones. Actual: Stored as UTC midnight and formatted locally via `toLocaleDateString`, shifting off by one day in negative UTC offsets.

![QA-118 — 17-activities.png](../images/m4/17-activities.png)

### QA-119 — CrmHome overview triggers an N+1 HTTP request storm (31+ concurrent requests) on every mount
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Single dedicated summary endpoint for overview counts &amp; recent records. Actual: Each overview load fans out O(objects + stages) concurrent XHR calls.

![QA-119 — 01-crm-overview-1440.png](../images/m4/01-crm-overview-1440.png)

### QA-120 — Activity timeline displays teammate actors as anonymous 'Member' because backend never populates ActorName for users
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Teammate activities display teammate display name and avatar/initials. Actual: Non-self human activities are anonymously labeled 'Member'.

![QA-120 — 17-activities.png](../images/m4/17-activities.png)

### QA-121 — Native browser window.confirm() used for all CRM destructive actions instead of custom SaaS confirmation modal
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Styled ConfirmationDialog component with accessibility &amp; Escape support. Actual: All three delete flows invoke native blocking `window.confirm()`, while field and stage removals have no confirmation at all.

![QA-121 — 13-detail-desktop.png](../images/m4/13-detail-desktop.png)

### QA-122 — British spelling 'Colour' / 'Stage colour' mixed with American 'Gray' in SchemaPage pipeline editor
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Consistent American English spelling ('Color' / 'Stage color') matching 'Gray'. Actual: Column header reads 'Colour' and select aria-label reads 'Stage colour' above 'Gray'.

![QA-122 — 26-custom-pipeline.png](../images/m4/26-custom-pipeline.png)

### QA-123 — Mobile 390px layout suffers from locked 60px icon-only sidebar, overview horizontal scrollbar, and header crowding
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Collapsible mobile drawer nav, zero horizontal scrollbars on Overview, and spaced Schema card headers. Actual: Locked 60px rail with duplicate Users icons squeezes mobile tables/forms; CrmHome has an inner horizontal scrollbar; Company touches Delete border on SchemaPage.

![QA-123 — 01-crm-overview-390.png](../images/m4/01-crm-overview-390.png)

### QA-124 — Missing record 404 screen shows bare lowercase red text with no recovery link
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Styled error state with recovery link (matching ObjectPage.tsx:41-45). Actual: Bare lowercase red text 'no such record' centered on blank page with raw nil UUID breadcrumb.

![QA-124 — 30-missing-record.png](../images/m4/30-missing-record.png)

### QA-125 — SchemaPage field editor grid clips Label, Key, and Type dropdown text at 1200px
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Type labels and field keys remain legible without mid-word clipping at 1200px. Actual: Dropdowns clip to 'Date and tir', 'Multiple cho', 'Link to reco' and keys clip mid-word.

![QA-125 — 22-custom-fields.png](../images/m4/22-custom-fields.png)

### QA-126 — RecordDialog, ObjectPage, and SchemaPage blindly lowercase custom object labels, mangling acronyms
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Preserve capitalization of object labels and acronyms. Actual: Renders 'New [qa-m4-obj] asset' and '0 [qa-m4-obj] assets'.

![QA-126 — 24-custom-record-form.png](../images/m4/24-custom-record-form.png)

### QA-127 — Board monetary column subtotals lack currency symbol and display raw lowercase field label ('29,323 amount')
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Properly formatted currency without raw field key prose like 'amount'. Actual: Board renders '29,323 amount' when no separate 'currency' field exists.

![QA-127 — 09-board-1440.png](../images/m4/09-board-1440.png)

### QA-128 — 'Show empty fields' has no 'Hide empty fields' toggle and never activates on &lt;=4 empty fields
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Empty fields can be toggled open and closed cleanly. Actual: `empties.length &gt; 4` never triggers on standard 4-5 field objects, and once expanded no 'Hide empty fields' button exists.

![QA-128 — 13-detail-desktop.png](../images/m4/13-detail-desktop.png)

### QA-129 — SchemaPage Save button stays visually active when clean and New object editor lacks a Cancel button
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Track dirty state cleanly and offer a Cancel button when creating a new object. Actual: Save stays solid blue/enabled when clean, and New object has no Cancel action.

![QA-129 — 19-settings-objects.png](../images/m4/19-settings-objects.png)

### QA-130 — Hardcoded FlowVerse / Flowgram branding identifiers in CRM event namespace, Phone consent copy, and Go module paths (BR-23 to BR-25)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: CRM custom DOM events, user-facing consent copy, and module names are white-labeled. Actual: `CRM_OBJECTS_CHANGED = "flowverse:crm-objects-changed"`, `"No calls from FlowVerse..."`, and `Flowgram-Core-GO-Services-Based-Engine` Go module paths remain hardcoded (BR-23..BR-25).

![QA-130 — 18-contact-conversations.png](../images/m4/18-contact-conversations.png)

### QA-131 — No Activity Edit, Delete, or Type Filtering UI (despite backend &amp; gateway endpoints already existing)
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Users can edit notes/tasks, delete mistaken activities, filter timelines by type (All/Notes/Tasks/Calls/Emails), and set task due times. Actual: Zero Edit/Delete buttons or type filter tabs (despite `PATCH`/`DELETE /crm/activities/{id}` existing), and Task due input is date-only.

![QA-131 — 17-activities.png](../images/m4/17-activities.png)

### QA-132 — No Record Owner assignment or filtering UI (despite backend ownerId support)
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Assign a teammate as Owner, view Owner on table/board cards, and filter 'My records' / by owner. Actual: UI never sends, displays, or filters `ownerId` despite schema/service/gateway/TS support.

![QA-132 — 06-table-filters-columns.png](../images/m4/06-table-filters-columns.png)

### QA-133 — No Bulk Selection, Bulk Actions (bulk update stage/owner/field, bulk delete), or CSV Import/Export
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Multi-row selection for bulk delete/stage/owner updates plus CSV import (field mapping) and CSV export. Actual: Zero row checkboxes, zero bulk action toolbar, and no CSV import/export in ObjectPage or gateway handler.

![QA-133 — 06-table-filters-columns.png](../images/m4/06-table-filters-columns.png)

### QA-134 — No Board Search, Filtering, or Stage Pagination
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Kanban boards share search/filters with Table view and support per-column pagination &amp; server-side stage totals. Actual: Board hides search/choice filters and hard-caps at 500 records without paging.

![QA-134 — 27-custom-board.png](../images/m4/27-custom-board.png)

### QA-135 — No Advanced Multi-Field Filter Builder, Date Range Filters, or Saved Views
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Filter on dates, numeric ranges, booleans, relations, and save named AND/OR filter/column views. Actual: Gateway ignores backend `Before`/`After` bounds and ObjectPage lacks date/boolean/relation filters and saved views.

![QA-135 — 06-table-filters-columns.png](../images/m4/06-table-filters-columns.png)

### QA-136 — No Conversations Empty State or Quick-Start Action on CRM Contact Records
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Always display a Conversations panel on Contact detail with an empty state and CTA to start a thread / open Inbox. Actual: `RecordConversations` returns `null` (or empty Phone consent shell) on 0 threads.

![QA-136 — 18-contact-conversations.png](../images/m4/18-contact-conversations.png)

### QA-137 — No Duplicate Detection, Record Merging, or Field/Object Audit History
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Warn on duplicate email/domain creation, allow merging records cleanly, and log field/stage audit changes. Actual: Neither CRM store nor UI supports duplicate checks, merging, or field-change audit entries.

![QA-137 — 05-contact-list.png](../images/m4/05-contact-list.png)

### QA-138 — No Custom Object Ordering or Icon Preview in SchemaPage
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Visual icons in the icon picker and reorderable CRM objects in navigation. Actual: Native `&lt;select&gt;` shows raw icon keys without preview; objects are locked to `created_at, key` order.

![QA-138 — 19-settings-objects.png](../images/m4/19-settings-objects.png)

<!-- VISUAL_GALLERY_END -->
