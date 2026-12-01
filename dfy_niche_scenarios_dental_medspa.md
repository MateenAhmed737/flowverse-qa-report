# FlowVerse DFY Niche Research & Scenarios: Dental Clinics & Med Spas

**Prepared For:** FlowVerse Product & Engineering (Saad's Lead-Gen & Nurturing Expansion Track)  
**Deliverables Included:**
- **Dental Clinic DFY Bundle (`10` flows/agents):** [dental-clinic-growth.flowverse-template.json](dfy_templates/dental-clinic-growth.flowverse-template.json) (`flowverse.template/v1`, `0` validation errors)
- **Med Spa DFY Bundle (`11` flows/agents):** [med-spa-growth.flowverse-template.json](dfy_templates/med-spa-growth.flowverse-template.json) (`flowverse.template/v1`, `0` validation errors)

---

## 1. Executive Summary & Strategic Fit

Dental clinics and medical spas are the highest-leverage **Done-For-You (DFY)** launch verticals for FlowVerse because nearly every failure mode costing clinics revenue maps directly to FlowVerse's native stack (`Forms & Funnels`, `CRM`, `Calendar`, `Conversations`, `AI Agents`, `Voice AI`, and `Workflows`):

1. **Speed-to-Lead Economics (< 60 Seconds):** Prospective dental and aesthetic patients submit multiple inquiries online; the first clinic to respond captures up to ~80% of bookings, while conversion decays sharply after 1 hour and near-collapses after 5 hours of manual front-desk lag.
2. **High Case Value + Long Consideration Windows:** High-ticket treatments (clear aligners, implants, veneers, full-face rejuvenation, laser series) rarely convert on touch #1 and depend on structured multi-day trust, before/after education, and financing clarity (CareCredit, Cherry, Sunbit).
3. **Predictable Recurring Revenue Loops:** Dental cleanings follow a 6-month recall cycle (`180d`) and neurotoxins/facials follow a 3–4 month touch-up cycle (`110d`) — recurring chairs funded with zero incremental ad spend once automated in CRM + Workflows.
4. **Front-Desk Bandwidth Bottleneck:** Clinic coordinators miss IG DMs, post comments, and after-hours phone calls while checking patients in at the desk. FlowVerse's AI DM Concierge and Voice Receptionist bridge 24/7 gaps and escalate cleanly via `conversation-handoff`.

### Industry Benchmark Targets (Dental vs. Med Spa)

| Metric / KPI | Dental Clinic Target | Med Spa Target |
|---|---|---|
| **Speed-to-Lead Response** | `< 5 min` (Ideal: `< 60s`) | `< 5 min` (Ideal: `< 60s`) |
| **Inquiry → Consultation Booking** | `35% – 50%` | `25% – 40%` |
| **Consultation → Treatment Acceptance** | `60% – 80%` | `45% – 60%` |
| **No-Show Rate** | `8% – 12%` | `10% – 15%` |
| **No-Show / Cancellation Recovery** | `20% – 30%` rebooked | `15% – 25%` rebooked |
| **Patient Retention / Rebooking** | `75% – 85%` (Recall-driven) | `65% – 75%` (Membership-driven) |
| **Lapsed Database Reactivation** | `10% – 18%` | `8% – 15%` |
| **Review Conversion Rate** | `15% – 25%` of visits | `10% – 20%` of visits |

### Compliance & Guardrails Built Into Both Packages
- **HIPAA & Clinical Boundaries:** AI DM and Voice agents explicitly avoid diagnosing conditions, interpreting symptoms, asking for SSN/DOB/clinical photos, or advising on contraindications — emergencies, pain/complications, and medical questions immediately pause automation (`pauseBot: true`) and trigger `conversation-handoff`.
- **AI Disclosure:** Both DM concierges disclose they are automated clinic assistants on `firstMessage === true` (matching FlowVerse's social template discipline).
- **SMS Opt-Out & Quiet Hours:** FlowVerse's native `send-sms` checks Twilio consent/`STOP` opt-outs and destination quiet hours automatically; every SMS branch is paired with an email path so non-US/CA workspaces still run smoothly.
- **Meta 24-Hour Messaging Window:** All automated DM replies stay inside Meta's active reply window or use comment `meta-private-reply` (valid 1x within 7 days of comment).

---

## 2. End-to-End Lead Gen & Nurture Architecture

```mermaid
flowchart LR
    A["Ad / Quiz Funnel (form-trigger)"] --> C["CRM Upsert + Pipeline Stage"]
    B1["FB / IG Comment Keyword (meta-comment-trigger)"] --> B2["Private DM Offer -> Public Reply"]
    B2 --> D["AI DM Concierge (KB + Slots + Book)"]
    V1["After-Hours Call (call-trigger)"] --> V2["AI Voice Receptionist -> Book + Post-Call SMS"]
    C --> S["Instant Welcome Email + <60s SMS + Staff Task"]
    S --> N1["Day 2 & Day 5 Multi-Day Trust / Financing Drip"]
    D --> K["Consult Booked (calendar-trigger)"]
    V2 --> K
    N1 --> K
    K --> R["24h Email & SMS Reminder"]
    K --> X["Cancelled? No-Show Recovery + Task"]
    R --> F["Post-Visit Google Review Request"]
    F --> L["180d Dental / 110d Med Spa Recall Campaign"]
```

---

## 3. Dental Clinic DFY Package (`dental-clinic-growth`)

Importable file: [dental-clinic-growth.flowverse-template.json](dfy_templates/dental-clinic-growth.flowverse-template.json)  
Credentials required: `email` (`smtp`), `llm` (`openai` or `anthropic`).

### CRM Schema & Pipelines
- **Object `patient_lead` (`primaryField: name`):** `name`, `email`, `phone`, `treatmentInterest` (*Cleanings & Checkup*, *Invisalign / Clear Aligners*, *Dental Implants*, *Teeth Whitening*, *Veneers*, *Emergency Dental*, *Other*), `leadSource`, `insuranceStatus`, `nurtureStep` (*None*, *Step 1 Sent*, *Step 2 Sent*, *Step 3 Sent*, *Completed*), `lastVisitDate`, `recallSent`, `reviewRequested`, `notes`.
  - **Pipeline `Patient Acquisition`:** `New Inquiry` → `Contacted (<60s)` → `Consult Booked` → `No-Show / Reschedule` → `Active Patient` (won) / `Lost / Dormant` (lost).
- **Object `treatment_plan` (`primaryField: planName`):** `planName`, `patient` (relation → `patient_lead`), `patientName`, `email`, `phone`, `treatment`, `estimatedValue`, `financingInterest`, `followUpCount`.
  - **Pipeline `Treatment Acceptance`:** `Quote Presented` → `Considering / Financing` → `Accepted & Scheduled` (won) / `Declined` (lost).

### Dental Scenario Matrix (`D-01`–`D-10`)

| ID | Workflow Ref & Name | Kind | Trigger | Core Automation & Conversion Hook |
|---|---|---|---|---|
| **D-01** | `speed-to-lead-form` · *Dental: speed-to-lead form capture* | Workflow | `form-trigger` | Upserts `patient_lead` (`New Inquiry`), sends instant welcome email, creates coordinator Day-0 callback task, moves lead to `Contacted (<60s)`, and sends conversational `< 60s` SMS when phone exists. |
| **D-02** | `comment-to-dm-offer` · *Dental: comment-to-DM smile offer* | Workflow | `meta-comment-trigger` (`smile, aligners, invisalign, implant, implants, whitening, price, cost, info`) | Sends private DM offer FIRST (`meta-private-reply`) asking which treatment they want, then confirms publicly under the comment (`meta-reply-comment`) — avoiding `QA-271` failure ordering. |
| **D-03** | `dental-dm-concierge` · *Dental DM concierge* | Agent | `meta-message-trigger` (`text`) | 24/7 Instagram/FB/WhatsApp assistant backed by Knowledge Base (`hours`, `insurance`, `CareCredit/Cherry`, pricing ranges) + `calendar-find-slots` + `calendar-book` + `crm-upsert-record` + clinical/emergency `conversation-handoff`. |
| **D-04** | `lead-nurture-drip` · *Dental: Day-2 patient nurture drip* | Workflow | `schedule-trigger` (`daily 10:00`) | Finds unbooked leads (`nurtureStep: None`, `updatedAt > 2d`), marks `Step 1 Sent`, emails gentle/zero-pressure first-visit expectations. |
| **D-05** | `lead-nurture-followup` · *Dental: Day-5 financing & booking follow-up* | Workflow | `schedule-trigger` (`daily 14:00`) | Finds leads at `Step 1 Sent` after `3d`, marks `Step 2 Sent`, sends monthly financing & PPO insurance verification breakdown CTA. |
| **D-06** | `booking-confirm-sync` · *Dental: consultation confirmation & CRM sync* | Workflow | `calendar-trigger` (`booking.created`) | Upserts `patient_lead` into `Consult Booked` (`nurtureStep: Completed`) and sends confirmation + prep checklist (ID/insurance card, arrive 10m early). |
| **D-07** | `booking-reminders-24h` · *Dental: 24-hour email & SMS reminder* | Workflow | `calendar-trigger` (`booking.starting`, `1440m`) | Sends 24h email reminder + SMS reminder (when phone exists) with self-serve `manageUrl` reschedule link. Lead <=24h avoids `QA-013`. |
| **D-08** | `cancellation-noshow-recovery` · *Dental: cancellation & rebooking recovery* | Workflow | `calendar-trigger` (`booking.cancelled`) | Flags `patient_lead` as `No-Show / Reschedule`, creates coordinator follow-up task (`dueInDays: 1`), and sends frictionless `bookingUrl` rebook email. |
| **D-09** | `post-visit-review` · *Dental: post-visit Google review request* | Workflow | `calendar-trigger` (`booking.ended`, `120m`) | Moves patient to `Active Patient`, marks `reviewRequested: true`, and requests a 30-sec Google review `2 hours` post-visit (plus private reply loop if unhappy). |
| **D-10** | `six-month-hygiene-recall` · *Dental: 6-month hygiene recall campaign* | Workflow | `schedule-trigger` (`weekly Mon 09:00`) | Queries `patient_lead` where `recallSent: false` and `lastVisitDate > 180d`, sets `recallSent: true`, and sends routine cleaning recall email. |

---

## 4. Med Spa DFY Package (`med-spa-growth`)

Importable file: [med-spa-growth.flowverse-template.json](dfy_templates/med-spa-growth.flowverse-template.json)  
Credentials required: `email` (`smtp`), `llm` (`openai` or `anthropic`).

### CRM Schema & Pipelines
- **Object `client_lead` (`primaryField: name`):** `name`, `email`, `phone`, `treatmentInterest` (*Botox / Dysport*, *Dermal Fillers*, *HydraFacial / Skin Glow*, *Laser Hair Removal*, *Microneedling / RF*, *Weight / Wellness*, *Package / Membership*, *Consultation*), `leadSource`, `budgetOrFinancing`, `nurtureStep` (*None*, *Step 1 Sent*, *Step 2 Sent*, *Completed*), `lastTreatmentDate`, `touchupRecallSent`, `notes`.
  - **Pipeline `Client Acquisition`:** `New Lead` → `Qualified / DM Active` → `Consult Booked` → `No-Show / Cancelled` → `VIP / Active Client` (won) / `Dormant` (lost).
- **Object `package_quote` (`primaryField: packageName`):** `packageName`, `client` (relation → `client_lead`), `clientName`, `email`, `phone`, `packageType`, `estimatedValue`, `status`.
  - **Pipeline `Package & Membership Pipeline`:** `Plan Shared` → `Financing / Follow-Up` → `Enrolled` (won) / `Passed` (lost).

### Med Spa Scenario Matrix (`M-01`–`M-11`)

| ID | Workflow Ref & Name | Kind | Trigger | Core Automation & Conversion Hook |
|---|---|---|---|---|
| **M-01** | `offer-funnel-speed-to-lead` · *Med Spa: offer funnel speed-to-lead* | Workflow | `form-trigger` | Captures VIP offer/quiz submissions into `client_lead`, emails instant custom-assessment guide, moves lead to `Qualified / DM Active`, and fires `< 60s` SMS when phone is present. |
| **M-02** | `ig-comment-to-dm-glow` · *Med Spa: IG comment-to-DM glow funnel* | Workflow | `meta-comment-trigger` (`glow, botox, filler, facial, laser, price, info, link, menu`) | Converts Reels & before/after post comments into private DMs (`meta-private-reply` first, public confirmation second). |
| **M-03** | `aesthetic-dm-concierge` · *Med Spa IG/DM concierge* | Agent | `meta-message-trigger` (`text`) | Warm luxury DM concierge trained on treatment menu, downtime, injector credentials, and Cherry financing via Knowledge Base; books `aesthetics-consult` and hands off contraindication/medical questions. |
| **M-04** | `after-hours-voice-receptionist` · *Med Spa Voice AI receptionist* | Agent | `call-trigger` (`directions: in`, ElevenLabs + Deepgram) | Answers missed/after-hours clinic calls in short spoken sentences, reads Knowledge Base FAQs, checks Calendar availability, and books consultations live. |
| **M-05** | `post-call-sms-followup` · *Med Spa: post-call SMS summary* | Workflow | `call-event-trigger` (`call.ended`, `in`) | Immediately sends a warm SMS follow-up when a call finishes (when caller phone exists) so the clinic stays accessible in their SMS thread. |
| **M-06** | `aesthetic-nurture-step1` · *Med Spa: Day-2 results & injector trust drip* | Workflow | `schedule-trigger` (`daily 11:00`) | Addresses #1 aesthetic objection ("will I look overdone?") for untouched leads (`updatedAt > 2d`) with conservative facial-balancing philosophy. |
| **M-07** | `aesthetic-nurture-step2` · *Med Spa: Day-5 membership & financing follow-up* | Workflow | `schedule-trigger` (`daily 15:00`) | Shares monthly glow memberships & payment plans `3d` after Step 1. |
| **M-08** | `consult-confirm-and-prep` · *Med Spa: consultation confirmation & prep guide* | Workflow | `calendar-trigger` (`booking.created`) | Moves `client_lead` to `Consult Booked` and delivers 48-hour pre-treatment prep rules (pause retinoids/exfoliants; avoid blood-thinning supplements/alcohol before injectables). |
| **M-09** | `consult-cancel-recovery` · *Med Spa: cancellation & reschedule recovery* | Workflow | `calendar-trigger` (`booking.cancelled`) | Moves cancelled consult to `No-Show / Cancelled`, emails rebook link (`bookingUrl`), and assigns coordinator task (`dueInDays: 1`). |
| **M-10** | `post-treatment-review-24h` · *Med Spa: 24h post-care & Google review* | Workflow | `calendar-trigger` (`booking.ended`, `1440m`) | Waits **24 hours** (after mild redness/swelling settles, unlike Dental's 2h window), marks `VIP / Active Client`, sends SPF/post-care reminder, and requests a Google review. |
| **M-11** | `touchup-recall-110d` · *Med Spa: 110-day neurotoxin & glow touch-up recall* | Workflow | `schedule-trigger` (`weekly Tue 10:00`) | Finds clients `110+ days` (~3.5 months) past `lastTreatmentDate`, flags `touchupRecallSent: true`, and sends Botox/HydraFacial maintenance invite before results fade. |

---

## 5. High-Fit Adjacent Verticals Matrix

Because FlowVerse's objects, pipelines, and omnichannel workflows are data-driven, ~80% of these two bundles extend cleanly to other high-LTV appointment businesses:

| Vertical | Primary Lead Gen Entry | Key Objection in Nurture | Optimal Review Delay | Natural Recall Window |
|---|---|---|---|---|
| **Dermatology & Hair Clinics** | Quiz Funnel + IG Comment-to-DM | Medical credibility, realistic timelines (3–6 mo) | `24–48 hours` post-consult | `90–180 days` PRP / follow-up scan |
| **Chiropractic & Physiotherapy** | Local Offer Form + Voice AI Missed-Call Text-Back | Pain relief timeline, multi-visit care plans | `2 hours` post-adjustment | `60–90 days` wellness tune-up |
| **Cosmetic Surgery / Orthodontics** | Ad Form + Consultation Prep Funnel | Financing (`$3k–$15k` plans) & recovery downtime | `7 days` post-op / post-debond | `180–365 days` retainer/follow-up |
| **Home Services & Real Estate** | Quote Form + Missed-Call SMS + Comment Keyword | Upfront estimate transparency & availability | Same day on job completion | Annual seasonal maintenance (`365d`) |

---

## 6. FlowVerse Readiness & QA Blockers to Fix Before Shipping Default Verticals

Cross-referencing our verified E2E QA report (`QA-001`–`QA-347`), these platform issues directly affect how Dental/Med Spa templates perform when bundled out-of-the-box:

| QA ID | Severity | Impact on Dental / Med Spa Verticals | Workaround Applied in These JSONs / Recommended Engine Fix |
|---|---|---|---|
| **QA-037** | **High** | Hosted Funnel landing & thank-you pages render blank white due to `motion.auto` `opacity: 0` hiding hero copy. | Must fix before shipping DFY lead-gen quiz funnels as default assets inside templates. |
| **QA-004** | **High** | `{{ item.booking.hostNames }}` renders as literal JSON `["Dr. Name"]` in confirmation/reminder emails. | Avoided `hostNames` in both JSON bundles (used clean team sign-offs); engine should format `hostNames` as comma-joined string. |
| **QA-013** | **Medium** | Reminder triggers with lead `> 7d` re-fire (`schedule_fires` 7-day prune), and short-notice bookings fire stale 24h reminders immediately. | Kept lead times `<= 24h` in JSONs; engine needs a lower recency cutoff + longer claim retention. |
| **QA-030** | **High** | Booking confirmations & emails lack `.ics` calendar invites or Google/Apple/Outlook Add-to-Calendar links (hurting show rates). | Add `.ics` download + calendar links in Calendar/email variables. |
| **QA-271** | **Medium** | Built-in `social-dm` runs `meta-reply-comment` before `meta-private-reply` (fails if public reply fails or token lacks page publish scope). | Reversed edge order (`meta-private-reply` → `meta-reply-comment`) in both new bundles. |
| **QA-264 / QA-265** | **Medium** | Templates gallery lacks category/industry filters (needed once Dental/Med Spa join the gallery) and has no "Uninstall / Rollback Template" action (`10–11` workflows per bundle). | Add category search/filters + transactional uninstall on `/templates`. |
| **QA-245 / Live Catch** | **High** | `bundle.Validate()` skips CRM `store.ValidateObject()` reserved-field checks (`id`, `stage`, `stageId`, `owner`, `ownerId`, `createdAt`, `updatedAt`, `title`), so `POST /api/templates/preview` returns `problems: []` and then `POST /api/templates/install` fails mid-flight with `400` leaving earlier objects created. | Renamed our quote primary keys from `title` to `planName` / `packageName`; Gateway `Bundle.Validate()` should run CRM `ValidateObject` checks during Preview. |
| **FV-003 / Live Catch** | **Medium** | Opening an unwired template AI agent (`/agents/:id` before connecting the LLM credential) triggers `GET /api/knowledge/models?credentialId=$credential:llm -> 400`. | Guard model-listing fetch when `credentialId` starts with `$credential:` and show a "Connect LLM in template checklist" hint. |
| **Product Gap** | **Medium** | `flowverse.template/v1` currently bundles CRM schemas + Workflows/Agents, **not** starter Forms, Funnels, Knowledge FAQs, or Calendar Booking Types; `ObjectIcon` also falls back to a database icon for `"sparkles"`. | Long-term: allow optional `bookingTypes`, `forms`, and `knowledgeFaqs` sections in `flowverse.template/v1` (today users create the starter Form + Booking Type manually via `setup[]` checklist). |

---

## 7. Schema, Live Preview & Install Verification

Both JSON bundles passed **static validation** (`bundle.go`, `crm.proto`, `store/validate.go` reserved-field rules, edge output ports, pipeline stages, `59` built-in node keys) AND **live real-UI end-to-end import + install QA** against `https://desktop-6m2bco8.taila840c8.ts.net/` (Chrome CDP at `1440×900`, `0` console errors, `0` uncaught exceptions; telemetry in `live_qa_results.json`):

| Bundle | Preview (`POST /api/templates/preview`) | Install (`POST /api/templates/install`) | Install ID | Created CRM Objects & Stages Verified | Flows Auto-Active / Total |
|---|---|---|---|---|---|
| `dental-clinic-growth.flowverse-template.json` | **`200`** (`problems: []`) | **`201`** | `1b66ae56-ffe3-40b0-97be-c5d547e45112` | `Patient Leads`, `Treatment Plans` + all 6 stages (`New Inquiry` → `Lost / Dormant`) | `1 / 10` active (9 wait for SMTP/LLM) |
| `med-spa-growth.flowverse-template.json` | **`200`** (`problems: []`) | **`201`** | `ffe36cbf-7979-438c-827a-71d779b446df` | `Client Leads`, `Package Quotes` + all 6 stages (`New Lead` → `Dormant`) | `2 / 11` active (9 wait for SMTP/LLM) |

### Visual Verification Proof

![Dental Preview](images/dfy_e2e/01-dental-preview.png)
![Dental Installed Checklist](images/dfy_templates_install/02-dental-installed-checklist.png)
![Dental Workflow Canvas](images/dfy_templates_install/03-dental-workflow-canvas.png)
![Dental DM Concierge Agent](images/dfy_e2e/04-dental-dm-agent.png)
![Med Spa Preview](images/dfy_e2e/06-medspa-preview.png)
![Med Spa Installed Checklist](images/dfy_templates_install/07-medspa-installed-checklist.png)
![Med Spa Voice AI Receptionist](images/dfy_e2e/08-medspa-voice-agent.png)
![Med Spa Workflow Canvas](images/dfy_templates_install/09-medspa-workflow-canvas.png)
![Templates Installed List](images/dfy_templates_install/11-templates-installed-list.png)

### One-Step Import Into Any Workspace
1. Open FlowVerse → **Automation → Templates → Import from a file**.
2. Upload [dental-clinic-growth.flowverse-template.json](dfy_templates/dental-clinic-growth.flowverse-template.json) or [med-spa-growth.flowverse-template.json](dfy_templates/med-spa-growth.flowverse-template.json).
3. Review the **Preview** plan (confirms `0` problems), connect your **SMTP** and **LLM** credentials in the checklist, and complete the 5 workspace setup steps (Starter Booking Type, Lead Form, Knowledge Base FAQs, Meta/Twilio channels, Google review link).

---

## 8. Live Functional Execution QA Results (Local Docker)

Static validation and install QA (Section 7) proved the bundles import cleanly. This section proves they **actually run**. Both bundles were installed into a live workspace on the local Docker stack at `https://desktop-6m2bco8.taila840c8.ts.net` (`workspaceId: d2f94dd0-addb-4d75-9f0f-7dd7a34d5009`), SMTP was wired to a disposable Ethereal mailbox, a hosted form, a booking type, and `3`-chunk knowledge bases were created, and then **every trigger was fired in isolation** with real payloads, real CRM writes, and real email reads.

- **Initial run window:** `2026-12-01T21:54:24.585Z` → `2026-12-01T21:55:59.651Z`
- **Post-fix re-verification:** batch tag `v8sh9b`, telemetry synthesised at `2026-12-01T22:02:47.061Z`
- **Telemetry sources:** `functional_e2e_results.json` (initial execution, Phase A–D) and `functional_e2e_verified.json` (edits, preview, live re-publish, re-verification)

### 8.1 Execution Summary & Multi-Model Orchestration

| Lane | What executed | Exact result |
|---|---|---|
| Template synthesis & preview | `POST /api/templates/preview` × `2` bundles | `HTTP 200` · `problems: []` · dental `10` workflows / `2` objects · med spa `11` workflows / `2` objects |
| Credential connect (SMTP) | `POST /api/templates/installs/{id}/connect` → Ethereal SMTP slot | dental `200` · med spa `200` |
| Activation after connect | live `activeCount` per install | dental `9` · med spa `9` |
| Workflow executions (initial) | `20` execution records across `18` flows | `15` success · `5` failed (all documented expected boundaries) |
| Post-fix re-verification | `10` runs on `8` edited workflows | `10 / 10` success |
| Email delivery (Ethereal) | `17` initial + `10` re-verify | `27` messages · `allClean: true` in both batches |
| Agent structural audits | `3` agents (`D-03`, `M-03`, `M-04`) | trigger + Knowledge Base + `$credential:llm` slot + tool wiring inspected |
| Live workflow re-publish | `9` workflows (the `13`-edit blast radius) | `save / draft / publish` = `200` × `9` · `activate` = `200` × `8` (`M-04` returned `null`) |
| Browser health (initial run) | console + exception + network capture | `consoleErrors: []` · `pageExceptions: []` · `httpErrors: []` |
| Visual QA | `9` screenshots, multimodal audit | `2` clean screens · `7` screens with findings · `5` distinct UI issues |

**Multi-model / multi-surface orchestration.** This QA deliberately separates *generation*, *execution*, *rendering*, and *judgement* so a defect cannot mask itself:

| Orchestration lane | Reasoning surface used | Output |
|---|---|---|
| Bundle authoring, bug triage, 13 surgical template edits | LLM template-synthesis pass over `flowverse.template/v1` validation rules | `2` patched bundles, `0` preview problems |
| Functional execution & telemetry | FlowVerse workflow engine (local Docker), per-node step records | `20` initial records + `10` re-verify records |
| Email realism | Real Ethereal SMTP send + IMAP body read | `27` rendered messages audited |
| Conversational agent behaviour | `$credential:llm` slot (**unbound during this QA**) | Structural audit only — `0` live LLM completions (see install screenshots: *waiting for AI Model*) |
| Visual regression | Multimodal screenshot audit of the live UI | `9` PNGs, `5` UI findings |
| Evidence synthesis | Trace-to-document pass, count-for-count | This section |

### 8.2 21-Flow Live Verification Matrix

`10` Dental flows (`D-01`–`D-10`) + `11` Med Spa flows (`M-01`–`M-11`). "Initial" = first run against the **unfixed** bundle; "Re-verify" = run after the Section 8.4 edits were published live.

#### Dental (`dental-clinic-growth`)

| ID | Flow / Agent | Workflow ID | Trigger / mode tested | Initial run | Post-fix re-verify |
|---|---|---|---|---|---|
| **D-01** | `speed-to-lead-form` (Dental: speed-to-lead form capture) | `309bde11-0329-439f-9d7c-9e82c2472e76` | `form-trigger` · hosted form `jb2e7ra4` · with-phone + no-phone variants | `D-01a` **success** (`5` ok / `2` skipped) · `D-01b` **failed** at `send-sms` → `MESSAGING_INVALID` *(expected: no Twilio number)* | `D-01a-reverify` **success** · `D-01c-reverify` **success** (blank-interest fallback) |
| **D-02** | `comment-to-dm-offer` (Dental: comment-to-DM smile offer) | `bf2e98a0-c6b9-43fd-bab6-345d6c3453d0` | `meta-comment-trigger` · synthetic `commentId` | **failed** at `meta-private-reply` → `MESSAGING_NOT_FOUND` (`comment not found`), `meta-reply-comment` skipped *(expected: synthetic comment ID)* | n/a — network boundary, not re-run |
| **D-03** | `dental-dm-concierge` (Dental DM concierge) | `6ec5a9ca-85e7-4065-bf56-77253340a078` | `meta-message-trigger` (`text`) | **Audited structurally** — Knowledge Base enabled, `5/5` tools wired, `bookingSlugChecked: true`, `crmObjectChecked: true` | Awaiting LLM API key for live completions |
| **D-04** | `lead-nurture-drip` (Day-2 patient nurture) | `6e32eaa4-07ba-483f-a59c-9439cf1506a0` | `schedule-trigger` · `POST` → `triggerStatus 202` | **success** (`4/4` nodes) | `D-04-blank-reverify` **success** (`4/4`) |
| **D-05** | `lead-nurture-followup` (Day-5 financing follow-up) | `a104046f-5258-4ec0-829f-806b58915fae` | `schedule-trigger` · `POST` → `triggerStatus 202` | **success** (`4/4` nodes) | `D-05-blank-reverify` **success** (`4/4`) |
| **D-06** | `booking-confirm-sync` (Consultation confirm & CRM sync) | `efd75892-92ea-4a52-823b-cbe9d9b84410` | `calendar-trigger` · `booking.created` (`bookingStatus 200`) | **success** (`3/3` nodes) | Covered by re-verified booking/cancel pair |
| **D-07** | `booking-reminders-24h` (24-hour reminder) | `1c387b56-699f-44e3-b11d-41526e62056a` | `calendar-trigger` · `booking.starting` `1440m` (`triggerStatus 202`) | **success** (`3` ok / `send-sms` skipped) | Not edited — no re-run required |
| **D-08** | `cancellation-noshow-recovery` (Cancellation & rebooking) | `9cb7e0e8-1273-4e72-8d74-cb5b9adca7a5` | `calendar-trigger` · `booking.cancelled` (`cancelStatus 200`) | **success** (`4/4` nodes) | `D-08-nophone-reverify` **success** (`4/4`) |
| **D-09** | `post-visit-review` (Post-visit Google review) | `3ec99d38-f9a9-44e7-9e85-d313b7d57b92` | `calendar-trigger` · `booking.ended` `120m` (`triggerStatus 202`) | **success** (`3/3` nodes) | Not edited — no re-run required |
| **D-10** | `six-month-hygiene-recall` (6-month hygiene recall) | `5f9cc1cd-52bf-45da-93c2-a9bdbe9cf6cd` | `schedule-trigger` · weekly Mon `09:00` (`triggerStatus 202`) | **success** (`4/4` nodes) | Not edited — no re-run required |

#### Med Spa (`med-spa-growth`)

| ID | Flow / Agent | Workflow ID | Trigger / mode tested | Initial run | Post-fix re-verify |
|---|---|---|---|---|---|
| **M-01** | `offer-funnel-speed-to-lead` (Offer funnel speed-to-lead) | `556d44ad-6157-446a-9369-074cf800dc4e` | `form-trigger` · hosted form `fcvds0wv` · with-phone + no-phone variants | `M-01a` **success** (`4` ok / `2` skipped) · `M-01b` **failed** at `send-sms` → `MESSAGING_INVALID` *(expected: no Twilio number)* | `M-01a-reverify` **success** · `M-01c-reverify` **success** (blank-interest fallback) |
| **M-02** | `ig-comment-to-dm-glow` (IG comment-to-DM glow funnel) | `9d143f07-69b5-4e52-9c2d-685f0d531c1b` | `meta-comment-trigger` · synthetic `commentId` | **failed** at `meta-private-reply` → `MESSAGING_NOT_FOUND` (`comment not found`), `meta-reply-comment` skipped *(expected: synthetic comment ID)* | n/a — network boundary, not re-run |
| **M-03** | `aesthetic-dm-concierge` (Med Spa IG/DM concierge) | `01c451f2-a34e-4ae4-9196-a5b024fc010e` | `meta-message-trigger` (`text`) | **Audited structurally** — Knowledge Base enabled, `5/5` tools wired, `bookingSlugChecked: true`, `crmObjectChecked: true` | Awaiting LLM API key for live completions |
| **M-04** | `after-hours-voice-receptionist` (Voice AI receptionist) | `6ae4d040-4589-4d6c-87e7-104df8a11cc0` | `call-trigger` · `directions: in` | **Audited structurally** — `3/3` tools wired, `crmObjectChecked: true`, `bookingSlugChecked: false` (slug missing from tool schemas — fixed) | `M-04-reverify` — `bookingSlugChecked: true`, `crmObjectChecked: true` |
| **M-05** | `post-call-sms-followup` (Post-call SMS summary) | `2077bede-a5c4-481b-ae0b-57fcf208adb0` | `call-event-trigger` · `call.ended` (`in`) | **failed** at `send-sms` → `MESSAGING_INVALID` *(expected: no Twilio number)* | Not edited — boundary behaviour confirmed |
| **M-06** | `aesthetic-nurture-step1` (Day-2 results & injector trust) | `48f16c8d-0597-490d-baed-6b54cdd4242c` | `schedule-trigger` · `POST` → `triggerStatus 202` | **success** (`4/4` nodes) | `M-06-blank-reverify` **success** (`4/4`) |
| **M-07** | `aesthetic-nurture-step2` (Day-5 membership follow-up) | `65a87f14-0a3e-461c-ab3a-bfb91f334dd7` | `schedule-trigger` · `POST` → `triggerStatus 202` | **success** (`4/4` nodes) | `M-07-blank-reverify` **success** (`4/4`) |
| **M-08** | `consult-confirm-and-prep` (Consult confirm & prep guide) | `18e109ff-6daa-4340-b274-4a55475a6db3` | `calendar-trigger` · `booking.created` (`bookingStatus 200`) | **success** (`3/3` nodes) | Covered by re-verified booking/cancel pair |
| **M-09** | `consult-cancel-recovery` (Cancellation & reschedule) | `736322ea-ed4e-41a4-88b5-2ceb223c2058` | `calendar-trigger` · `booking.cancelled` (`cancelStatus 200`) | **success** (`4/4` nodes) | `M-09-nophone-reverify` **success** (`4/4`) |
| **M-10** | `post-treatment-review-24h` (24h post-care & review) | `870b0136-569d-4b00-b084-4c0ddff6dac9` | `calendar-trigger` · `booking.ended` `1440m` (`triggerStatus 202`) | **success** (`3/3` nodes) | Not edited — no re-run required |
| **M-11** | `touchup-recall-110d` (110-day touch-up recall) | `0c91091f-c635-4985-b3d1-b70170ca61ff` | `schedule-trigger` · weekly Tue `10:00` (`triggerStatus 202`) | **success** (`4/4` nodes) | Not edited — no re-run required |

**Coverage accounting.** `18` of `21` flows produced live execution telemetry (`20` records, because `D-01` and `M-01` were each exercised twice). The remaining `3` (`D-03`, `M-03`, `M-04`) are LLM agents and were audited structurally. Of the `20` records, `15` succeeded and `5` failed **only** on documented boundaries: `D-01b`, `M-01b`, `M-05` (`MESSAGING_INVALID` without Twilio) and `D-02`, `M-02` (`MESSAGING_NOT_FOUND` on synthetic comment IDs).

#### Agent wiring audit (`D-03`, `M-03`, `M-04`)

| ID | Agent | Workflow ID | Trigger key | Knowledge Base | Credential slot | Tools verified | `bookingSlugChecked` | `crmObjectChecked` |
|---|---|---|---|---|---|---|---|---|
| **D-03** | `dental-dm-concierge` | `6ec5a9ca-85e7-4065-bf56-77253340a078` | `meta-message-trigger` | Enabled | `$credential:llm` | `reply`, `find_free_times`, `book_consult`, `save_patient_lead`, `hand_off` (`5/5`) | `true` | `true` |
| **M-03** | `aesthetic-dm-concierge` | `01c451f2-a34e-4ae4-9196-a5b024fc010e` | `meta-message-trigger` | Enabled | `$credential:llm` | `reply`, `find_free_times`, `book_consult`, `save_client_lead`, `hand_off` (`5/5`) | `true` | `true` |
| **M-04** | `after-hours-voice-receptionist` | `6ae4d040-4589-4d6c-87e7-104df8a11cc0` | `call-trigger` | Enabled | `$credential:llm` | `find_free_times`, `book_consult`, `save_client_lead` (`3/3`) | `false` → `true` (re-verify) | `true` |

### 8.3 Real Ethereal SMTP Email Hygiene Summary

Every email was sent through a genuine Ethereal SMTP account and read back through IMAP, then body-scanned. No mailbox password, SMTP secret, or API key is reproduced here.

| Batch | Disposable mailbox | Messages | `allClean` | Checks evaluated |
|---|---|---|---|---|
| Initial run (`8imyx`) | `ru6ungloo7xjr5fm@ethereal.email` | **`17`** | `true` | `hasUnrenderedBraces: false` · `hasRawJsonArray: false` · `hasUndefNull: false` (`17/17` clean) |
| Post-fix re-verify (`v8sh9b`) | `pmm5vuwb7u45pm6k@ethereal.email` | **`10`** | `true` | `hasUnrenderedBraces: false` · `hasRawJsonArray: false` · `hasUndefNull: false` · `hasAwkwardBlank: false` (`10/10` clean) |

**Initial batch — `17/17` delivered, `17/17` clean**

| # | To | Subject |
|---|---|---|
| 1 | `qa.dental.nophone.8imyx@example.com` | Your smile consultation inquiry — next steps |
| 2 | `qa.dental.phone.8imyx@example.com` | Your smile consultation inquiry — next steps |
| 3 | `qa.medspa.nophone.8imyx@example.com` | Your aesthetic consultation guide & VIP offer |
| 4 | `qa.medspa.phone.8imyx@example.com` | Your aesthetic consultation guide & VIP offer |
| 5 | `qa.dental.book.8imyx@example.com` | Confirmed: New Patient Smile Consultation on Wednesday 2 December 2026 at 03:00 (America/New_York) |
| 6 | `qa.dental.book.8imyx@example.com` | Sorry we missed you — pick a new time anytime |
| 7 | `qa.medspa.book.8imyx@example.com` | Confirmed: VIP Aesthetic & Skin Consultation on Wednesday 2 December 2026 at 03:00 (America/New_York) |
| 8 | `qa.medspa.book.8imyx@example.com` | Let's find another time for your visit |
| 9 | `qa.dn1.8imyx@example.com` | What to expect at your first dental visit (no pressure) |
| 10 | `qa.dn2.8imyx@example.com` | Quick question about your dental consultation? |
| 11 | `qa.drec.8imyx@example.com` | Time for your 6-month hygiene checkup |
| 12 | `qa.mn1.8imyx@example.com` | Our approach to natural-looking results |
| 13 | `qa.mn2.8imyx@example.com` | Flexible aesthetic memberships & open consult times |
| 14 | `qa.mrec.8imyx@example.com` | Ready for your skin & touch-up refresh? |
| 15 | `qa.dremind.8imyx@example.com` | Reminder: New Patient Smile Consultation tomorrow |
| 16 | `qa.dreview.8imyx@example.com` | Thank you for visiting us today! |
| 17 | `qa.mreview.8imyx@example.com` | Checking in after your visit! |

**Re-verify batch — `10/10` delivered, `10/10` clean**

| # | To | Subject |
|---|---|---|
| 1 | `qa.dental.reverify.v8sh9b@example.com` | Your smile consultation inquiry — next steps |
| 2 | `qa.dental.blank.v8sh9b@example.com` | Your smile consultation inquiry — next steps |
| 3 | `qa.medspa.reverify.v8sh9b@example.com` | Your aesthetic consultation guide & VIP offer |
| 4 | `qa.medspa.blank.v8sh9b@example.com` | Your aesthetic consultation guide & VIP offer |
| 5 | `qa.dcanc.nophone.v8sh9b@example.com` | Sorry we missed you — pick a new time anytime |
| 6 | `qa.mcanc.nophone.v8sh9b@example.com` | Let's find another time for your visit |
| 7 | `qa.dn1.blank.v8sh9b@example.com` | What to expect at your first dental visit (no pressure) |
| 8 | `qa.dn2.blank.v8sh9b@example.com` | Quick question about your dental consultation? |
| 9 | `qa.mn1.blank.v8sh9b@example.com` | Our approach to natural-looking results |
| 10 | `qa.mn2.blank.v8sh9b@example.com` | Flexible aesthetic memberships & open consult times |

**Before/after proof of the rendering bugs.** Every defect below was visible in the initial run (`17` messages plus the structural audit) and is eliminated in the re-verify batch. Rows marked *not exercised pre-fix* were fixed proactively and are proven only on the post-fix path.

| Surface | Pre-fix (initial run) | Post-fix (re-verify) |
|---|---|---|
| Dental Day-0 coordinator task | `Call new dental lead Sarah Jenkins 8imyx () within 5 minutes — interested in .` | `Call new dental lead Sarah Reverify v8sh9b (no phone on file) within 5 minutes — interested in Invisalign / Clear Aligners.` |
| Dental Day-0 task, blank interest | Not exercised pre-fix (the single no-phone submission carried `Invisalign / Clear Aligners` yet still rendered empty) | `Call new dental lead Blank Interest Dental v8sh9b (no phone on file) within 5 minutes — interested in a consultation.` |
| Med Spa guide email body | `Thank you for requesting details on !` (empty interpolation) | `Thank you for requesting details on Botox / Dysport!` |
| Med Spa guide email, blank interest | Not exercised pre-fix (same empty-interpolation defect) | `Thank you for requesting details on your consultation!` |
| Dental cancel task, no phone | Not exercised pre-fix (initial cancel test carried `+15550102001`) — fallback added proactively | `Follow up with NoPhone DentalCancel v8sh9b (no phone on file) to rebook cancelled dental appointment.` |
| Med Spa cancel task, no phone | Not exercised pre-fix (initial cancel test carried `+15550102002`) — fallback added proactively | `Reach out to NoPhone MedSpaCancel v8sh9b (no phone on file) to rebook cancelled med spa consult.` |

### 8.4 Template Bugs Caught, Fixed & Re-Verified

The initial run surfaced two root causes: **(a)** hosted-form fields arrive as snake_case (`treatment_interest`) and were written as-is while CRM custom fields and downstream templates expect camelCase (`treatmentInterest`), producing empty interpolations; **(b)** the voice receptionist's `find_free_times` / `book_consult` tool schemas carried no description on the required `type` parameter, so `bookingSlugChecked` was `false` even though the prompt named a default slug.

**All `13` discrete edits** (`11` logged entries in `templateEditsApplied`, where the coordinator-task entry and the voice-schema entry each cover two insertions):

| # | Bundle | Workflow / Node | Edit applied |
|---|---|---|---|
| 1 | dental | `speed-to-lead-form` / `upsertLead` (`crm-upsert-record`) | `treatmentInterest` mapped via `{{ default(item.fields.treatment_interest, item.fields.treatmentInterest) }}` |
| 2 | dental | `speed-to-lead-form` / `coordTask` (`crm-add-activity`) | phone fallback → `{{ default(item.data.phone, "no phone on file") }}` |
| 3 | dental | `speed-to-lead-form` / `coordTask` (`crm-add-activity`) | interest fallback → `{{ default(item.data.treatmentInterest, "a consultation") }}` |
| 4 | dental | `lead-nurture-drip` / `sendStep1` | interest fallback → `{{ default(item.data.treatmentInterest, "a smile consultation") }}` |
| 5 | dental | `lead-nurture-followup` / `sendStep2` | interest fallback → `{{ default(item.data.treatmentInterest, "your consultation") }}` |
| 6 | dental | `cancellation-noshow-recovery` / `followTask` | phone fallback → `{{ default(item.data.phone, "no phone on file") }}` |
| 7 | med spa | `offer-funnel-speed-to-lead` / `upsertClient` | `treatmentInterest` mapped via `{{ default(item.fields.treatment_interest, item.fields.treatmentInterest) }}` |
| 8 | med spa | `offer-funnel-speed-to-lead` / `guideEmail` | interest fallback → `{{ default(item.data.treatmentInterest, "your consultation") }}` |
| 9 | med spa | `after-hours-voice-receptionist` / `find_free_times` schema | `type` description → `Booking type slug, e.g. aesthetics-consult` |
| 10 | med spa | `after-hours-voice-receptionist` / `book_consult` schema | `type` description → `Booking type slug, e.g. aesthetics-consult` |
| 11 | med spa | `aesthetic-nurture-step1` / `sendEmail` | interest fallback → `{{ default(item.data.treatmentInterest, "your consultation") }}` |
| 12 | med spa | `aesthetic-nurture-step2` / `sendEmail` | interest fallback → `{{ default(item.data.treatmentInterest, "aesthetic") }}` |
| 13 | med spa | `consult-cancel-recovery` / `coordTask` | phone fallback → `{{ default(item.data.phone, "no phone on file") }}` |

**Post-edit preview validation** (`POST /api/templates/preview`, both files re-uploaded):

| Bundle | HTTP | `problems` | Workflows | Objects |
|---|---|---|---|---|
| `dental-clinic-growth.flowverse-template.json` | **`200`** | `[]` | `10` | `2` |
| `med-spa-growth.flowverse-template.json` | **`200`** | `[]` | `11` | `2` |

**Live propagation to the already-installed bundle** (`9` workflows touched, all status codes as returned):

| Workflow | `save` | `draft` | `publish` | `activate` |
|---|---|---|---|---|
| `309bde11-0329-439f-9d7c-9e82c2472e76` (D-01) | `200` | `200` | `200` | `200` |
| `6e32eaa4-07ba-483f-a59c-9439cf1506a0` (D-04) | `200` | `200` | `200` | `200` |
| `a104046f-5258-4ec0-829f-806b58915fae` (D-05) | `200` | `200` | `200` | `200` |
| `9cb7e0e8-1273-4e72-8d74-cb5b9adca7a5` (D-08) | `200` | `200` | `200` | `200` |
| `556d44ad-6157-446a-9369-074cf800dc4e` (M-01) | `200` | `200` | `200` | `200` |
| `48f16c8d-0597-490d-baed-6b54cdd4242c` (M-06) | `200` | `200` | `200` | `200` |
| `65a87f14-0a3e-461c-ab3a-bfb91f334dd7` (M-07) | `200` | `200` | `200` | `200` |
| `736322ea-ed4e-41a4-88b5-2ceb223c2058` (M-09) | `200` | `200` | `200` | `200` |
| `6ae4d040-4589-4d6c-87e7-104df8a11cc0` (M-04) | `200` | `200` | `200` | `null` |

**Live re-verification outcome:** `10/10` runs succeeded, with `treatmentInterestSaved` confirmed at the CRM layer (`Invisalign / Clear Aligners` for dental, `Botox / Dysport` for med spa) and the voice agent's booking slug now visible to the model.

### 8.5 FlowVerse Platform & UI Findings Discovered During Functional QA

Two **backend** behaviours were confirmed with exact reproductions during this run:

| Area | Reference | Finding | Severity |
|---|---|---|---|
| Forms & Funnels | `formsrepo.ts:12` | Field keys strictly enforce `^[a-z][a-z0-9_]{0,59}$` (snake_case only) and reject camelCase keys such as `treatmentInterest`, while CRM custom fields commonly use camelCase. Templates must therefore map with `default(item.fields.treatment_interest, item.fields.treatmentInterest)` and setup copy must instruct users to name form fields in snake_case. | `low-medium` (workaround shipped in templates) |
| Templates / Credential re-binding | `POST /api/templates/installs/{id}/connect` | Once a template install's credential slot (e.g. `$credential:email`) is bound, calling `/connect` again with a new credential ID returns `HTTP 200` but does **not** overwrite already-bound node credentials on existing workflows. Users rotating credentials after install must edit node credentials directly. | `low-medium` |

No unexpected platform failures occurred: `0` console errors, `0` page exceptions, `0` `5xx` responses. `send-sms` without a Twilio number fails cleanly with `MESSAGING_INVALID` and `meta-private-reply` with a synthetic `commentId` fails cleanly with `MESSAGING_NOT_FOUND` — both are correct boundary behaviour, not regressions.

Five **frontend** findings were captured during the visual pass (Stage 2A):

| # | Finding | Where it was seen | Detail |
|---|---|---|---|
| 1 | CRM list table clips the right-most `Stage` column | `CRM > Patient Leads` (`/crm/patient_lead`), `CRM > Client Leads` | Values such as `Contacted (<60s)`, `New Inquiry`, and `Qualified` are cut off at the container's right edge; the table has no horizontal affordance. |
| 2 | Dark-mode unchecked native checkboxes render as solid white squares | CRM record task list, Calendar filter bar | Unchecked controls lose their border/tick contrast against the dark surface, reading as a filled white block. |
| 3 | Template install heading contains a double colon | `/templates` install checklist | `Dental clinic: lead gen & patient nurture: finish setting up` and `Med spa: IG lead gen, consult booking & touch-up recall: finish setting up` — the template name already ends in a colon and the heading template appends another. |
| 4 | `/automation/executions` falls back to `/` | Automation → Executions | The route redirected to Workspace Home instead of opening run history, so per-run telemetry had to be captured through the API (all step-level detail lives in `functional_e2e_verified.json`). |
| 5 | CRM lead object defaults to List view | `/crm/patient_lead`, `/crm/client_lead` | The pipeline's Kanban view is not the default landing view, so stage-at-a-glance is lost on first open. |

### 8.6 Live QA Visual Evidence

All `9` screenshots below are from the live Docker workspace (`1440×920` captured viewport), taken during the initial run and the post-fix re-verification.

**1. Dental install checklist — SMTP wired**

![Dental template checklist showing 9 of 10 workflows running and 1 of 2 accounts connected](images/dfy_e2e/01-dental-install-smtp-wired.png)

`9 of 10 running`, `1 of 2 accounts connected`: `Clinic Email (SMTP)` **Connected**, `Dental DM concierge` waiting for AI Model. Cosmetic bug visible in the heading: `Dental clinic: lead gen & patient nurture: finish setting up`.

**2. Med Spa install checklist — SMTP wired**

![Med Spa template checklist showing 9 of 11 workflows running and 1 of 2 accounts connected](images/dfy_e2e/02-medspa-install-smtp-wired.png)

`9 of 11 running`, `1 of 2 accounts connected`: `Med Spa Email (SMTP)` **Connected**; `Med Spa IG/DM concierge` and `Med Spa Voice AI receptionist` waiting for AI Model. Same double-colon heading bug.

**3. Knowledge Base FAQs ready**

![Both QA knowledge bases showing green Ready badges with 3 passages each](images/dfy_e2e/03-knowledge-faqs-ready.png)

**Clean / no visual issues.** `[QA-DFY] Dental Clinic FAQs` and `[QA-DFY] Med Spa Menu & Prep FAQs` both show green `Ready` badges with `3 passages` each, matching `kbReady.dentalChunks: 3` and `kbReady.medspaChunks: 3`.

**4. Dental hosted form**

![Light-mode hosted dental form titled Book Your Free Smile Consultation with populated Shadow DOM fields](images/dfy_e2e/04-dental-hosted-form.png)

**Clean / no visual issues.** Light-mode hosted form `Book Your Free Smile Consultation` (`/f/jb2e7ra4`) renders correctly with Shadow DOM fields populated.

**5. Dental CRM — live leads**

![Dental CRM Patient Leads list view with 11 rows across four pipeline stages](images/dfy_e2e/05-dental-crm-kanban-live.png)

`CRM > Patient Leads`, `11` rows across `Active Patient`, `Consult Booked`, `Contacted (<60s)`, `New Inquiry`. Issues: right-edge clipping of the `Stage` column (`Contacted (<60s)`, `New Inquiry`) and `/crm/patient_lead` defaulting to List instead of Kanban.

**6. Med Spa CRM — live leads**

![Med Spa CRM Client Leads list view with 10 rows across four pipeline stages](images/dfy_e2e/06-medspa-crm-kanban-live.png)

`CRM > Client Leads`, `10` rows across `VIP / Active Client`, `Consult Booked`, `Qualified / DM Active`, `New Lead`. Issues: right-edge clipping of `Qualified` in `Stage`, and List view instead of Kanban.

**7. CRM record detail — pre-fix evidence**

![Pre-fix CRM record detail for Sarah Jenkins showing the empty phone and empty treatment interest task](images/dfy_e2e/07-crm-record-timeline-tasks.png)

**Pre-fix evidence** from the initial E2E run, before the Stage 1 template fix. `Sarah Jenkins 8imyx` detail with the task `Call new dental lead Sarah Jenkins 8imyx () within 5 minutes — interested in .` — the exact snake_case `treatment_interest` + empty `phone` fallback bug. Also shows a dark-mode unchecked checkbox rendering as a solid white square.

**8. Workspace Home Dashboard — runs KPI**

![Workspace Home dashboard showing 34 runs in the last 14 days and 74 percent succeeded with a 9 runs failed alert](images/dfy_e2e/08-executions-history-live.png)

**Workspace Home Dashboard & Runs KPI** — not the executions history route. `/automation/executions` fell back/redirected to `/`, so Home rendered `34 runs in the last 14 days · 74% succeeded` with a `9 runs failed` alert banner. Real per-run and per-step telemetry was captured through the API instead (`functional_e2e_verified.json`).

**9. Calendar — bookings**

![Calendar week view in Asia/Karachi timezone with an empty grid and an unchecked Cancelled filter](images/dfy_e2e/09-calendar-bookings-live.png)

`Main > Calendar`, Week view (`Asia/Karachi`). The grid is empty because the test bookings were already cancelled during E2E and the `Cancelled` filter checkbox is unchecked — correct filtering, but the same bright solid-white checkbox square in dark mode.
