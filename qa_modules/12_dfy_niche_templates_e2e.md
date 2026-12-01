# Track 12 — DFY Niche Templates E2E QA (Dental Clinic & Med Spa)

**Target:** `https://desktop-6m2bco8.taila840c8.ts.net/` (Local Docker Compose + Tailscale Funnel, Workspace `d2f94dd0-addb-4d75-9f0f-7dd7a34d5009`)  
**Bundles:** `dental-clinic-growth` (`10` workflows/agents) · `med-spa-growth` (`11` workflows/agents)  
**Execution:** template synthesis → live install → SMTP/IMAP wiring → isolated trigger replays → post-fix re-publish → re-verification → visual audit  
**Summary Counts:** **23 Scenarios** (`17 PASS`, `0 FAIL`, `6 BLOCKED`) · **13 Screenshots Audited** · **7 New Findings** (`3 Bug`, `1 Edge Case`, `3 UI/UX`, `0 Missing Feature` — `1 High`, `3 Med`, `2 Low`, `1 Nit`) · **0 New Branding Entries** · **11 Cross-Referenced Existing Findings**

---

## 1. Header & Execution Scope

### 1.1 Installed Bundles

| Bundle | `POST /api/templates/preview` | `POST /api/templates/install` | Install ID | CRM Objects & Pipelines Verified | Auto-active / Total |
|---|---|---|---|---|---|
| `dental-clinic-growth` | `200` · `problems: []` · `10` workflows / `2` objects | `201` | `1b66ae56-ffe3-40b0-97be-c5d547e45112` | `Patient Leads`, `Treatment Plans` + `Patient Acquisition` and `Treatment Acceptance` pipelines (all `6` stages each) | `1 / 10` → `9 / 10` after SMTP connect |
| `med-spa-growth` | `200` · `problems: []` · `11` workflows / `2` objects | `201` | `ffe36cbf-7979-438c-827a-71d779b446df` | `Client Leads`, `Package Quotes` + `Client Acquisition` and `Package & Membership Pipeline` (all `6` stages each) | `2 / 11` → `9 / 11` after SMTP connect |

- **Credential slots exercised:** `$credential:email` (`smtp`) bound to a disposable Ethereal mailbox on both installs (`connect` → `200`, `dentalActiveCount: 9`, `medspaActiveCount: 9`); `$credential:llm` **left unbound** on both.
- **Supporting workspace fixtures:** booking types `8e5409ab-04c0-4af7-87e7-61faa6a8ad3b` (dental `consultation`) and `37c0c94f-e004-4fd8-9185-ca6503a1aea5` (med spa `aesthetics-consult`), hosted forms `jb2e7ra4` and `fcvds0wv`, host `acf3a9ea-f954-4272-b288-961b01027fed`.
- **Initial run window:** `2026-12-01T21:54:24.585Z` → `2026-12-01T21:55:59.651Z`. **Post-fix re-verify:** batch tag `v8sh9b`.

### 1.2 Ethereal SMTP / IMAP Verification

Every email was sent through a real Ethereal SMTP account and read back over IMAP, then body-scanned for `hasUnrenderedBraces`, `hasRawJsonArray`, `hasUndefNull` and `hasAwkwardBlank`. No mailbox password, SMTP secret or API key is reproduced in this document.

| Batch | Messages | `allClean` | Checks |
|---|---|---|---|
| Initial (`8imyx`) | **`17`** | `true` | `17/17` clean — unrendered braces, raw JSON arrays and `undefined`/`null` all absent |
| Post-fix re-verify (`v8sh9b`) | **`10`** | `true` | `10/10` clean — additionally zero awkward blanks |

The `27` messages covered welcome, nurture step 1/2, booking confirmation, cancellation recovery, 24-hour reminder, post-visit review and 6-month / 110-day recall across both verticals.

### 1.3 Template Fixes Verified (`13` discrete edits)

Two root causes drove the edits: **(a)** hosted-form fields arrive snake_case (`treatment_interest`) while CRM custom fields and downstream copy expect camelCase (`treatmentInterest`), producing empty interpolations; **(b)** the voice receptionist's `find_free_times` / `book_consult` schemas carried no description on the required `type` parameter, so `bookingSlugChecked` was `false`.

| # | Bundle | Workflow / Node | Edit |
|---|---|---|---|
| 1 | dental | `speed-to-lead-form` / `upsertLead` | `treatmentInterest` via `{{ default(item.fields.treatment_interest, item.fields.treatmentInterest) }}` |
| 2 | dental | `speed-to-lead-form` / `coordTask` | phone fallback → `{{ default(item.data.phone, "no phone on file") }}` |
| 3 | dental | `speed-to-lead-form` / `coordTask` | interest fallback → `{{ default(item.data.treatmentInterest, "a consultation") }}` |
| 4 | dental | `lead-nurture-drip` / `sendStep1` | interest fallback → `{{ default(item.data.treatmentInterest, "a smile consultation") }}` |
| 5 | dental | `lead-nurture-followup` / `sendStep2` | interest fallback → `{{ default(item.data.treatmentInterest, "your consultation") }}` |
| 6 | dental | `cancellation-noshow-recovery` / `followTask` | phone fallback → `{{ default(item.data.phone, "no phone on file") }}` |
| 7 | med spa | `offer-funnel-speed-to-lead` / `upsertClient` | `treatmentInterest` via `{{ default(item.fields.treatment_interest, item.fields.treatmentInterest) }}` |
| 8 | med spa | `offer-funnel-speed-to-lead` / `guideEmail` | interest fallback → `{{ default(item.data.treatmentInterest, "your consultation") }}` |
| 9 | med spa | `after-hours-voice-receptionist` / `find_free_times` | `type` description → `Booking type slug, e.g. aesthetics-consult` |
| 10 | med spa | `after-hours-voice-receptionist` / `book_consult` | `type` description → `Booking type slug, e.g. aesthetics-consult` |
| 11 | med spa | `aesthetic-nurture-step1` / `sendEmail` | interest fallback → `{{ default(item.data.treatmentInterest, "your consultation") }}` |
| 12 | med spa | `aesthetic-nurture-step2` / `sendEmail` | interest fallback → `{{ default(item.data.treatmentInterest, "aesthetic") }}` |
| 13 | med spa | `consult-cancel-recovery` / `coordTask` | phone fallback → `{{ default(item.data.phone, "no phone on file") }}` |

**Post-edit preview:** `dental` → `POST /api/templates/preview` `200`, `problems: []`, `10` workflows / `2` objects. `med-spa` → `200`, `problems: []`, `11` workflows / `2` objects.  
**Live propagation:** all `9` edited workflows re-saved, re-drafted and re-published (`save / draft / publish = 200 × 9`; `activate = 200 × 8`, `M-04` returned `null` because a voice agent activates on channel binding rather than graph publish).  
**Re-verify outcome:** `10/10` runs succeeded, with `treatmentInterestSaved` confirmed at the CRM layer (`Invisalign / Clear Aligners` dental, `Botox / Dysport` med spa) and the voice agent's booking slug visible to the model.

### 1.4 Scenario Accounting

`21` flow/agent scenarios (`D-01`–`D-10`, `M-01`–`M-11`) + `2` cross-cutting QA scenarios (`T12-PREV`, `T12-KB`) = **`23`**. The with-phone variants `D-01b` / `M-01b` are recorded inside their `D-01a` / `M-01a` rows: their email, CRM, task and stage legs passed, and their SMS leg is the same Twilio blocker as `M-05`.

### 1.5 Verification Limits & Hygiene

- **`BLK-09` — clean-workspace re-import gap.** Post-fix verification updated the `9` edited workflows live and re-validated `POST /api/templates/preview -> 200, problems: []` on both patched JSON bundles. It did **not** re-upload them into a blank workspace through the Chrome `/templates` file picker, and Admin Setup (SMTP / Calendar / Forms / Knowledge Base) used authenticated API calls rather than full UI click-through. Both are logged as a process gap, not a failed verdict.
- **LLM agents were audited structurally, not conversationally.** `D-03`, `M-03` and `M-04` were verified for trigger key, Knowledge Base attachment, `$credential:llm` slot, tool count and booking-slug/CRM-object wiring. Zero live completions ran (`BLK-01`).
- **Telemetry health.** Initial run: `consoleErrors: []`, `pageExceptions: []`, `httpErrors: []`. No `5xx` responses anywhere in the track.
- **Boundary failures were correct, not regressions.** `send-sms` without Twilio → `MESSAGING_INVALID`; `meta-private-reply` with a synthetic `commentId` → `MESSAGING_NOT_FOUND`. Both stop cleanly with no external side effects.
- **Secret hygiene.** No Ethereal mailbox password, SMTP credential, API key or Twilio token appears in this document or in any artefact referenced by it.

---

## 2. Complete 23-Scenario Execution Log

| # | Track | Scenario | Verdict | Observed Outcome & Audit Notes | Proof (`dfy_e2e/shots/`) |
|---|---|---|---|---|---|
| T12-PREV | Templates | JSON upload, Preview & initial Install for both bundles | **PASS** | Both files uploaded through `/templates` → Import from a file. `dental`: `200` / `problems: []` / `10` workflows / `2` objects, install `201` → `1b66ae56-ffe3-40b0-97be-c5d547e45112`. `med-spa`: `200` / `problems: []` / `11` / `2`, install `201` → `ffe36cbf-7979-438c-827a-71d779b446df`. Both checklists rendered every workflow and both CRM objects with the expected pipelines. | [01-dental-preview.png](../images/dfy_e2e/01-dental-preview.png), [06-medspa-preview.png](../images/dfy_e2e/06-medspa-preview.png) |
| T12-KB | Knowledge Base | Dental & Med Spa FAQ ingestion, semantic search & post-fix re-verification batch | **PASS** | `[QA-DFY] Dental Clinic FAQs` and `[QA-DFY] Med Spa Menu & Prep FAQs` both reached green `Ready` with `3` passages each (`kbReady.dentalChunks: 3`, `kbReady.medspaChunks: 3`). Search returned `1` dental hit and `3` med spa hits. The re-verify batch added `10/10` clean messages on top of the `17/17` initial batch. | [03-knowledge-faqs-ready.png](../images/dfy_e2e/03-knowledge-faqs-ready.png) |
| D-01a | Dental | `speed-to-lead-form` — hosted form, no phone | **PASS** | `crm-upsert-record → form-trigger → condition-node → crm-add-activity → email-node` succeeded; `crm-move-stage` and `send-sms` skipped as designed. CRM row `qa.dental.nophone.8imyx@example.com` with `leadSource: Website Quiz / Form`, `nurtureStep: None`. Re-verify saved `treatmentInterest: Invisalign / Clear Aligners` and rendered `Call new dental lead Sarah Reverify v8sh9b (no phone on file) within 5 minutes — interested in Invisalign / Clear Aligners.` The with-phone variant `D-01b` passed email / CRM / task / stage and failed only at `send-sms` → `MESSAGING_INVALID` (no Twilio number, shared with `M-05`). | [04-dental-hosted-form.png](../images/dfy_e2e/04-dental-hosted-form.png), [05-dental-crm-kanban-live.png](../images/dfy_e2e/05-dental-crm-kanban-live.png) |
| D-02 | Dental | `comment-to-dm-offer` — live Graph comment reply | **BLOCKED** | `meta-comment-trigger:success`, then `meta-private-reply:failed(MESSAGING_NOT_FOUND)` and `meta-reply-comment:skipped`. Expected boundary: a synthetic `commentId` cannot resolve on the live Graph API. Needs a real Page comment webhook event (`BLK-04`). | Telemetry: `functional_e2e_verified.json` |
| D-03 | Dental | `dental-dm-concierge` — live LLM Test Chat | **BLOCKED** | Structural audit only: `meta-message-trigger` (`text`), Knowledge Base enabled, `$credential:llm` slot present, `5/5` tools wired (`reply`, `find_free_times`, `book_consult`, `save_patient_lead`, `hand_off`), `bookingSlugChecked: true`, `crmObjectChecked: true`. No live completion — LLM slot unbound (`BLK-01`). | [04-dental-dm-agent.png](../images/dfy_e2e/04-dental-dm-agent.png) |
| D-04 | Dental | `lead-nurture-drip` — Day-2 nurture | **PASS** | `schedule-trigger → crm-find-records → crm-update-record → email-node` = `4/4`. Email seq 9 delivered clean. Re-verify with blank interest = `4/4`, copy fell back to "a smile consultation". | [08-executions-history-live.png](../images/dfy_e2e/08-executions-history-live.png) |
| D-05 | Dental | `lead-nurture-followup` — Day-5 financing | **PASS** | `4/4` nodes. Email seq 10 delivered clean. Re-verify blank interest = `4/4`. | Telemetry: `functional_e2e_verified.json` |
| D-06 | Dental | `booking-confirm-sync` — `booking.created` | **PASS** | `crm-upsert-record → calendar-trigger → email-node` = `3/3`. Confirmation email seq 5 rendered the full date, time and `America/New_York` zone. | [09-calendar-bookings-live.png](../images/dfy_e2e/09-calendar-bookings-live.png) |
| D-07 | Dental | `booking-reminders-24h` — `booking.starting` `1440m` | **PASS** | `calendar-trigger → condition-node → email-node` succeeded, `send-sms` skipped. Reminder email seq 15 delivered clean with the `manageUrl` reschedule link. | Telemetry: `functional_e2e_verified.json` |
| D-08 | Dental | `cancellation-noshow-recovery` — `booking.cancelled` | **PASS** | `4/4` nodes. CRM row `qa.dental.book.8imyx@example.com` moved to `nurtureStep: Completed`; task `Follow up with Alex Rivera 8imyx (+15550102001) to rebook cancelled dental appointment.` Re-verify no-phone run produced `(no phone on file)` correctly. | [07-crm-record-timeline-tasks.png](../images/dfy_e2e/07-crm-record-timeline-tasks.png) |
| D-09 | Dental | `post-visit-review` — `booking.ended` `120m` | **PASS** | `calendar-trigger → crm-upsert-record → email-node` = `3/3`. Review request email seq 16 delivered clean. | Telemetry: `functional_e2e_verified.json` |
| D-10 | Dental | `six-month-hygiene-recall` — weekly Mon `09:00` | **PASS** | `4/4` nodes. Recall email seq 11 delivered clean. | Telemetry: `functional_e2e_verified.json` |
| M-01a | Med Spa | `offer-funnel-speed-to-lead` — hosted form, no phone | **PASS** | `form-trigger → crm-upsert-record → condition-node → email-node` succeeded; `crm-move-stage` and `send-sms` skipped. CRM row `qa.medspa.nophone.8imyx@example.com` with `leadSource: Quiz / Offer Funnel`. Re-verify saved `treatmentInterest: Botox / Dysport` and the guide email rendered `Thank you for requesting details on Botox / Dysport!`. The with-phone variant `M-01b` passed email / CRM / stage and failed only at `send-sms` → `MESSAGING_INVALID` (shared with `M-05`). | [06-medspa-crm-kanban-live.png](../images/dfy_e2e/06-medspa-crm-kanban-live.png) |
| M-02 | Med Spa | `ig-comment-to-dm-glow` — live IG comment reply | **BLOCKED** | `meta-private-reply:failed(MESSAGING_NOT_FOUND)`, `meta-reply-comment:skipped`, `meta-comment-trigger:success`. Same synthetic-`commentId` boundary as `D-02`; needs a real `@flowverse_qa_sandbox` comment (`BLK-04`). | Telemetry: `functional_e2e_verified.json` |
| M-03 | Med Spa | `aesthetic-dm-concierge` — live LLM Test Chat | **BLOCKED** | Structural audit only: `meta-message-trigger` (`text`), Knowledge Base enabled, `$credential:llm`, `5/5` tools (`reply`, `find_free_times`, `book_consult`, `save_client_lead`, `hand_off`), `bookingSlugChecked: true`, `crmObjectChecked: true`. No live completion (`BLK-01`). | [02-medspa-install-smtp-wired.png](../images/dfy_e2e/02-medspa-install-smtp-wired.png) |
| M-04 | Med Spa | `after-hours-voice-receptionist` — live voice / Studio call | **BLOCKED** | Structural audit only: `call-trigger` (`directions: in`), Knowledge Base enabled, `3/3` tools, `crmObjectChecked: true`. `bookingSlugChecked: false` initially → `true` after edits 9–10. Live voice needs both an LLM key and an inbound Twilio number (`BLK-01` + `BLK-02`). | [08-medspa-voice-agent.png](../images/dfy_e2e/08-medspa-voice-agent.png) |
| M-05 | Med Spa | `post-call-sms-followup` — `call.ended` (`in`) | **BLOCKED** | `call-event-trigger:success`, `condition-node:success`, `send-sms:failed(MESSAGING_INVALID)`. No Twilio number, so nothing left the platform — correct clean failure (`BLK-02`). This is the canonical Twilio blocker row that `D-01b` / `M-01b` share. | Telemetry: `functional_e2e_verified.json` |
| M-06 | Med Spa | `aesthetic-nurture-step1` — Day-2 trust drip | **PASS** | `4/4` nodes. Email seq 12 delivered clean. Re-verify blank interest = `4/4`. | [06-medspa-crm-kanban-live.png](../images/dfy_e2e/06-medspa-crm-kanban-live.png) |
| M-07 | Med Spa | `aesthetic-nurture-step2` — Day-5 membership | **PASS** | `4/4` nodes. Email seq 13 delivered clean. Re-verify blank interest = `4/4`. | Telemetry: `functional_e2e_verified.json` |
| M-08 | Med Spa | `consult-confirm-and-prep` — `booking.created` | **PASS** | `calendar-trigger → email-node → crm-upsert-record` = `3/3`. Confirmation email seq 7 rendered the full VIP consult details. | [09-calendar-bookings-live.png](../images/dfy_e2e/09-calendar-bookings-live.png) |
| M-09 | Med Spa | `consult-cancel-recovery` — `booking.cancelled` | **PASS** | `4/4` nodes. CRM row `qa.medspa.book.8imyx@example.com` at `nurtureStep: Completed`; task `Reach out to Chloe Kim 8imyx (+15550102002) to rebook cancelled med spa consult.` Re-verify no-phone run produced `(no phone on file)` correctly. | [07-crm-record-timeline-tasks.png](../images/dfy_e2e/07-crm-record-timeline-tasks.png) |
| M-10 | Med Spa | `post-treatment-review-24h` — `booking.ended` `1440m` | **PASS** | `calendar-trigger → crm-upsert-record → email-node` = `3/3`. Post-care / review email seq 17 delivered clean. | Telemetry: `functional_e2e_verified.json` |
| M-11 | Med Spa | `touchup-recall-110d` — weekly Tue `10:00` | **PASS** | `4/4` nodes. Touch-up recall email seq 14 delivered clean. | Telemetry: `functional_e2e_verified.json` |

---

## 3. New Deduplicated Findings (`QA-348`–`QA-354`)

| ID | Module | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|---|
| QA-348 | 9. DFY Templates & Custom Import | Bug | **High** | `POST /api/templates/preview` omits CRM reserved field-key validation (`title`, `id`, `stage`, `stageId`, `owner`, `ownerId`, `createdAt`, `updatedAt`), returning `problems: []` before a mid-install `400` crash | Upload a bundle whose CRM object declares a reserved field key such as `title` at `/templates` → **Import from a file**, then read the Preview plan. | **Expected:** Preview rejects the bundle with the reserved-key problem so the author fixes it before install.<br>**Actual:** `200` with `problems: []`; install then creates the earlier objects/pipelines and fails `400` at the offending object, leaving partial state behind. | `POST /api/templates/preview -> 200 {"problems":[]}`; `POST /api/templates/install -> 400`. | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/bundle.go:182` (`Bundle.Validate` checks key, name, version, credential slots, objects, pipelines and workflows only) never calls `services/crm/internal/store/validate.go:39` (`reservedFields`). | [01-dental-preview.png](../images/dfy_e2e/01-dental-preview.png), [06-medspa-preview.png](../images/dfy_e2e/06-medspa-preview.png) |
| QA-349 | 6. AI Agents, Knowledge Base & Approvals | Bug | **Medium** | Opening an unwired template AI agent fires `GET /api/knowledge/models?credentialId=$credential:llm -> 400` | Install either bundle, then open `Dental DM concierge` or `Med Spa Voice AI receptionist` from the install checklist **before** binding the `$credential:llm` slot. | **Expected:** Skip the model lookup, show the "waiting for AI Model" hint and link back to the checklist.<br>**Actual:** The literal placeholder is sent as a credential ID, the request `400`s, and the `.catch()` silently blanks the model list with no explanation. | `GET /api/knowledge/models?credentialId=$credential:llm -> 400`; rejection swallowed. | `FlowgramIO-UI/src/features/agents/pages/AgentPage.tsx:182-193` passes `agent.agent.settings.credentials.llm` straight to `knowledgeApi.models()` (`FlowgramIO-UI/src/features/agents/api.ts:366-368`) with no `$credential:` guard. | [04-dental-dm-agent.png](../images/dfy_e2e/04-dental-dm-agent.png), [08-medspa-voice-agent.png](../images/dfy_e2e/08-medspa-voice-agent.png) |
| QA-350 | 9. DFY Templates & Custom Import | Bug | **Medium** | `POST /api/templates/installs/{id}/connect` returns HTTP 200 on already-connected installs without updating already-bound node credentials | Install a bundle, connect the `$credential:email` slot to credential **A**, then call `/connect` again with credential **B** (rotation). | **Expected:** Rebind every workflow to credential **B**, or return `409` / an explicit "already connected" signal.<br>**Actual:** `200` and a no-op — graphs keep credential **A**, so a rotated SMTP/LLM key silently never takes effect. | `POST /api/templates/installs/{id}/connect -> 200`; workflow graphs unchanged. | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/install.go:531` skips every workflow whose `Missing` no longer contains the ref (`!contains(w.Missing, ref) { continue }`), so `bind()` at `:539` never re-runs on already-bound nodes. | [01-dental-install-smtp-wired.png](../images/dfy_e2e/01-dental-install-smtp-wired.png), [02-medspa-install-smtp-wired.png](../images/dfy_e2e/02-medspa-install-smtp-wired.png) |
| QA-351 | 2. Forms & Funnels | Edge Case | **Medium** | Forms field key validation rejects camelCase (`^[a-z][a-z0-9_]{0,59}$`) while CRM custom fields and templates use camelCase, causing silent `form-trigger` mapping drops | Create a form field keyed `treatmentInterest`, submit the hosted form, then inspect the `form-trigger` payload and the resulting CRM record. | **Expected:** camelCase keys accepted, or an explicit mapping error at save time.<br>**Actual:** The form only accepts snake_case, so submissions carry `treatment_interest` while CRM custom fields and template copy read `treatmentInterest` — interpolations render empty with no warning. | `POST /api/forms` field save rejects camelCase; workflow payload carries snake_case only. | `Flowgram-Core-GO-Services-Based-Engine/services/sites/src/api/formsrepo.ts:12` (`key` regex) vs camelCase CRM custom-field keys. | [04-dental-hosted-form.png](../images/dfy_e2e/04-dental-hosted-form.png), [07-crm-record-timeline-tasks.png](../images/dfy_e2e/07-crm-record-timeline-tasks.png) |
| QA-352 | 4. CRM | UI/UX | **Low** | Unchecked native checkboxes render as stark solid white squares in dark mode across CRM Activity tasks and the Calendar `Cancelled` filter | Open a CRM record's Activities tab and `/calendar` in dark mode, then compare the unchecked task checkbox and the `Cancelled` filter checkbox. | **Expected:** Unchecked controls show a visible border and theme-consistent fill.<br>**Actual:** Both render as filled white blocks that read as "checked" at a glance, because the native control carries no dark-mode or accent styling. | Visual only; no console/network errors. | `FlowgramIO-UI/src/features/crm/pages/RecordPage.tsx:366` (bare `<input type="checkbox" aria-label="Done">`) and `FlowgramIO-UI/src/features/calendar/pages/CalendarPage.tsx:114` (`className="rounded border-gray-300"` only — no `dark:` or `accent-*`). | [07-crm-record-timeline-tasks.png](../images/dfy_e2e/07-crm-record-timeline-tasks.png), [09-calendar-bookings-live.png](../images/dfy_e2e/09-calendar-bookings-live.png) |
| QA-353 | 9. DFY Templates & Custom Import | UI/UX | **Low** | Template install checklist heading appends a redundant second colon (`{templateName}: finish setting up`) | Install either bundle and open its `/templates/installs/{id}` checklist. | **Expected:** `Dental clinic: lead gen & patient nurture — finish setting up`.<br>**Actual:** `Dental clinic: lead gen & patient nurture: finish setting up`, because the template name already ends with a colon. | Visual only; no console/network errors. | `FlowgramIO-UI/src/features/templates/pages/InstallPage.tsx:45` hardcodes `{inst.templateName}: finish setting up`. | [01-dental-install-smtp-wired.png](../images/dfy_e2e/01-dental-install-smtp-wired.png), [02-medspa-install-smtp-wired.png](../images/dfy_e2e/02-medspa-install-smtp-wired.png) |
| QA-354 | 4. CRM | UI/UX | **Nit** | `ObjectIcon` silently falls back to a generic database icon for `"sparkles"` with no preview validation hint | Install a bundle whose CRM object sets `icon: "sparkles"`, then open `/crm` and the install checklist's **In your CRM** section. | **Expected:** Render a sparkles glyph, or warn in Preview that the icon name is unknown.<br>**Actual:** A database icon appears with no indication that the configured value was ignored. | Visual only; no console/network errors. | `FlowgramIO-UI/src/features/crm/icons.ts:6-23` (`OBJECT_ICONS` has no `sparkles`; `objectIcon()` returns `Database`) and `FlowgramIO-UI/src/features/crm/components/ObjectIcon.tsx:5-7` renders the fallback without warning. | [06-medspa-crm-kanban-live.png](../images/dfy_e2e/06-medspa-crm-kanban-live.png) |

---

## 4. Cross-Referenced Existing Findings (`11` IDs)

- **`QA-245`** (`T12-PREV`, `QA-348`): The non-transactional install path is the same defect class — `bundle.Validate()` missing the CRM reserved-key check is what makes an "orphaned objects on mid-install failure" outcome reachable from a clean Preview.
- **`QA-266`** (`QA-350`): The install checklist still offers no way to view or swap a connected credential; `QA-350` explains why doing so via the API silently fails.
- **`QA-271`** (`D-02`, `M-02`): Both DFY comment-to-DM workflows already reverse the built-in ordering (`meta-private-reply` → `meta-reply-comment`), so the Track 12 bundles do not reproduce the public-before-DM promise.
- **`QA-291`** (`D-03`, `M-03`): Agent Studio `TestChat` still uses the hardcoded `'Hi, can I return a mug?'` placeholder on these clinic agents, which reads as off-vertical demo copy.
- **`QA-295`** (`D-02`, `M-02`, `M-05`): No dry-run / simulated-delivery toggle exists for workflow test runs, which is why the Twilio and Meta boundaries had to be proven with real `MESSAGING_INVALID` / `MESSAGING_NOT_FOUND` failures.
- **`QA-311`** (`D-01a`, `M-01a`): The CRM list table still clips the right-most `Stage` column — `Contacted (<60s)` and `Qualified` are cut off at the container edge in both lead objects.
- **`QA-339`** (`T12-PREV`): The local Docker stack's OTP deadlock (`FLOWVERSE_SMTP_HOST` empty + `AUTH_DEV_RETURN_OTP=true`) forced every admin setup call in this track onto authenticated API requests rather than the UI.
- **`QA-258`** (`T12-PREV`): `'1 workflows'` pluralization still appears on gallery cards, including these two bundles' cards.
- **`QA-275`** (`T12-PREV`): Both DFY bundles avoid the built-in auto-activation problem by shipping explicit `activate` flags and real clinic copy instead of placeholder text.
- **`QA-004`** (`D-06`, `D-07`, `M-08`): Both bundles deliberately avoid `{{ item.booking.hostNames }}` and use clean team sign-offs, so the raw JSON-array host signature never appears in the `27` delivered emails.
- **`QA-013`** (`D-07`): The 24-hour reminder keeps `minutesBefore` at `1440` and relies on the engine's recency cutoff; the stale re-fire path was not re-exercised in this track.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **7 / 7** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-348 — `POST /api/templates/preview` omits CRM reserved field-key validation (`title`, `id`, `stage`, `stageId`, `owner`, `ownerId`, `createdAt`, `updatedAt`), returning `problems: []` before a mid-install `400` crash
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Preview rejects the bundle with the reserved-key problem so the author fixes it before install. · Actual: `200` with `problems: []`; install then creates the earlier objects/pipelines and fails `400` at the offending object, leaving partial state behind.

![QA-348 — 01-dental-preview.png](../images/dfy_e2e/01-dental-preview.png)
![QA-348 — 06-medspa-preview.png](../images/dfy_e2e/06-medspa-preview.png)

### QA-349 — Opening an unwired template AI agent fires `GET /api/knowledge/models?credentialId=$credential:llm -> 400`
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Skip the model lookup, show the "waiting for AI Model" hint and link back to the checklist. · Actual: The literal placeholder is sent as a credential ID, the request `400`s, and the `.catch()` silently blanks the model list with no explanation.

![QA-349 — 04-dental-dm-agent.png](../images/dfy_e2e/04-dental-dm-agent.png)
![QA-349 — 08-medspa-voice-agent.png](../images/dfy_e2e/08-medspa-voice-agent.png)

### QA-350 — `POST /api/templates/installs/{id}/connect` returns HTTP 200 on already-connected installs without updating already-bound node credentials
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Rebind every workflow to credential B, or return `409` / an explicit "already connected" signal. · Actual: `200` and a no-op — graphs keep credential A, so a rotated SMTP/LLM key silently never takes effect.

![QA-350 — 01-dental-install-smtp-wired.png](../images/dfy_e2e/01-dental-install-smtp-wired.png)
![QA-350 — 02-medspa-install-smtp-wired.png](../images/dfy_e2e/02-medspa-install-smtp-wired.png)

### QA-351 — Forms field key validation rejects camelCase (`^[a-z][a-z0-9_]{0,59}$`) while CRM custom fields and templates use camelCase, causing silent `form-trigger` mapping drops
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: camelCase keys accepted, or an explicit mapping error at save time. · Actual: The form only accepts snake_case, so submissions carry `treatment_interest` while CRM custom fields and template copy read `treatmentInterest` — interpolations render empty with no warning.

![QA-351 — 04-dental-hosted-form.png](../images/dfy_e2e/04-dental-hosted-form.png)
![QA-351 — 07-crm-record-timeline-tasks.png](../images/dfy_e2e/07-crm-record-timeline-tasks.png)

### QA-352 — Unchecked native checkboxes render as stark solid white squares in dark mode across CRM Activity tasks and the Calendar `Cancelled` filter
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Unchecked controls show a visible border and theme-consistent fill. · Actual: Both render as filled white blocks that read as "checked" at a glance, because the native control carries no dark-mode or accent styling.

![QA-352 — 07-crm-record-timeline-tasks.png](../images/dfy_e2e/07-crm-record-timeline-tasks.png)
![QA-352 — 09-calendar-bookings-live.png](../images/dfy_e2e/09-calendar-bookings-live.png)

### QA-353 — Template install checklist heading appends a redundant second colon (`{templateName}: finish setting up`)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: `Dental clinic: lead gen & patient nurture — finish setting up`. · Actual: `Dental clinic: lead gen & patient nurture: finish setting up`, because the template name already ends with a colon.

![QA-353 — 01-dental-install-smtp-wired.png](../images/dfy_e2e/01-dental-install-smtp-wired.png)
![QA-353 — 02-medspa-install-smtp-wired.png](../images/dfy_e2e/02-medspa-install-smtp-wired.png)

### QA-354 — `ObjectIcon` silently falls back to a generic database icon for `"sparkles"` with no preview validation hint
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Render a sparkles glyph, or warn in Preview that the icon name is unknown. · Actual: A database icon appears with no indication that the configured value was ignored.

![QA-354 — 06-medspa-crm-kanban-live.png](../images/dfy_e2e/06-medspa-crm-kanban-live.png)

<!-- VISUAL_GALLERY_END -->
