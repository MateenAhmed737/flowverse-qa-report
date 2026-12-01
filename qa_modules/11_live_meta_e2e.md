# Track 11 — Live Meta & Local Docker E2E (OAuth, Webhooks, Inbox, Publish & Social DM)

**Target:** `https://desktop-6m2bco8.taila840c8.ts.net/` (Local Docker Compose + Tailscale Funnel, Meta App `FlowverseQA` `1697222435342717`)  
**Real-UI Execution (Step A):** Live Meta E2E Step A (Fix OAuth Whitelist + LM-01..LM-08, Gemini) (`antigravity/gemini-4-neon`, `low`)  
**Visual Pixel & Code Audit (Step B):** Live Meta E2E Step B (gemini-4-neon Medium) — Visual Pixel & Code Aud... (`antigravity/gemini-4-neon`, `medium`)  
**Summary Counts:** **8 Scenarios** (`5 PASS`, `3 FAIL`, `0 BLOCKED`) · **22 Screenshots Audited** · **9 New Findings** (`3 Bug`, `2 Edge Case`, `4 UI/UX`, `0 Missing Feature` — `2 High`, `3 Med`, `4 Low`, `0 Nit`) · **2 New Branding Entries (`BR-60`–`BR-61`)** · **19 Cross-Referenced Existing Findings**

---

## 1. Header & Live Integration Scope

- **Prerequisite Meta App `1697222435342717` Fix (`Step 0`):** Diagnosed initial Facebook OAuth `"URL blocked"` gate (`02-oauth-url-blocked.png`), added `https://desktop-6m2bco8.taila840c8.ts.net/oauth/facebook/callback` as a persisted pill in Facebook Login for Business Settings alongside `https://flowverse.itssaad.dev/oauth/facebook/callback`, verified Client/Web OAuth + HTTPS settings, and added `desktop-6m2bco8.taila840c8.ts.net` to Basic Settings App Domains.
- **Live Unlocked Surfaces Verified:**
  - Facebook Login OAuth + `ChooseDialog` connecting `FlowVerse QA Test` (Messenger) and `@flowverse_qa_sandbox` / `FlowverseQA` (Instagram) with `webhooks_subscribed = true` and green `Check`.
  - Unlocked `/conversations` (`Messages` & `Comments` tabs at `1440×900` & `390×844`) and live thread UI after signed HMAC-SHA256 webhook deliveries.
  - Auto-created CRM Contact from inbound Messenger webhook (`Messenger qa_psid_900001`).
  - Public HTTPS `/media/...` delivery (`200 image/jpeg`), `Draft → In review → Approved → Scheduled → Published` lifecycle with live Facebook & Instagram post publication (`status = published` in `content.posts`).
  - Installed `Social DM & Comments` and `Content planner` templates with live channels + instant webhook execution trace (`Comment keyword: reply and DM`, `497 ms`).

---

## 2. Complete 8-Scenario Execution & Visual Audit Log (`LM-01`–`LM-08`)

| # | Area | Scenario | Audited Verdict | Observed Outcome & Audit Notes | Proof (`live_meta/shots/`) |
|---|---|---|---|---|---|
| LM-01 | Meta OAuth & Channels | Facebook Login OAuth, `ChooseDialog`, Page + IG connect & `Check` | **PASS** | After whitelisting Tailscale callback & App Domain (`02-oauth-url-blocked.png`), `ChooseDialog` connected `FlowVerse QA Test` (`messenger`, `fee4026d-...`) and `FlowverseQA` (`instagram`, `994e0086-...`) with `status = connected` and `webhooks_subscribed = t`; `Check` succeeded cleanly (`0` console/network errors). Logged `QA-347` on collapsed `Meta app settings` summary. | [01-channels-oauth-enabled.png](../images/live_meta/01-channels-oauth-enabled.png), [02-oauth-url-blocked.png](../images/live_meta/02-oauth-url-blocked.png), [02-choose-dialog-live.png](../images/live_meta/02-choose-dialog-live.png), [03-channels-connected.png](../images/live_meta/03-channels-connected.png), [04-channels-after-check.png](../images/live_meta/04-channels-after-check.png) |
| LM-02 | Conversations Inbox | Unlocked `/conversations` search, filter pills & channel dropdown (`1440px` / `390px`) | **FAIL** | Desktop `1440×900` rendered cleanly (`QA-196` in-memory filters confirmed), **but** mobile `390×844` showed horizontal scrollbar, `~185px` sidebar (`QA-001`/`QA-231`), truncated `Search name`, and `Every channel` dropdown crushed to a blank `[ v ]` box (`QA-340`). | [05-inbox-unlocked-1440.png](../images/live_meta/05-inbox-unlocked-1440.png), [06-inbox-unlocked-390.png](../images/live_meta/06-inbox-unlocked-390.png) |
| LM-03 | Conversations Comments | Unlocked `/conversations?tab=comments` channel filter & URL reload persistence | **FAIL** | Desktop `1440×900` and `?tab=comments` hard-reload worked cleanly (`QA-195` background poll still active), **but** mobile `390×844` clipped `Comments` tab to `Comme`, overflowed `Every channel` chevron off-screen, and rendered inner + outer horizontal scrollbars (`QA-340`). | [07-comments-unlocked-1440.png](../images/live_meta/07-comments-unlocked-1440.png), [08-comments-unlocked-390.png](../images/live_meta/08-comments-unlocked-390.png) |
| LM-04 | Signed Webhooks & Thread UI | Bad/valid HMAC POST `/webhook/meta`, Inbox thread, Comments row, CRM lead & invalid `?c=` | **FAIL** | Invalid HMAC rejected (`401`), signed Messenger DM & Page comment both returned `200 EVENT_RECEIVED` and created Inbox thread + Comment + CRM Contact `Messenger qa_psid_900001`. Failed visual/behavior checks for mobile `390×844` crushed `~80px` composer (`QA-340`), Inbox vs CRM name mismatch (`QA-342`), and invalid `?c=` 3s infinite 404 loop with missing mobile Back CTA (`QA-341`). | [09-inbox-live-thread-1440.png](../images/live_meta/09-inbox-live-thread-1440.png), [10-inbox-live-thread-390.png](../images/live_meta/10-inbox-live-thread-390.png), [11-comments-live-item.png](../images/live_meta/11-comments-live-item.png), [12-crm-auto-lead.png](../images/live_meta/12-crm-auto-lead.png) |
| LM-05 | Content Planner Unlocked | No-channels banner gone, public HTTPS `/media/...` upload & approved multi-channel draft | **PASS** | `/content` unlocked cleanly; 600×600 PNG uploaded and served as `200 image/jpeg` at `https://desktop-6m2bco8.taila840c8.ts.net/media/...`; `[QA-LM-001]` progressed `Draft → In review → Approved` targeting FB + IG with live previews (`QA-343` notes Link field drops when images attached). | [13-planner-channels-unlocked.png](../images/live_meta/13-planner-channels-unlocked.png), [14-post-editor-channels-approved.png](../images/live_meta/14-post-editor-channels-approved.png) |
| LM-06 | Live Schedule & Publish | Schedule `[QA-LM-001]` & **Publish now** `[QA-LM-002]` live to FB Page & IG | **PASS** | `[QA-LM-001]` scheduled (`2026-12-10T10:00`) and persisted across reload; `[QA-LM-002]` published live to both `FlowVerse QA Test` (Facebook) and `@flowverse_qa_sandbox` (Instagram) reaching `status = published` with `View post` links (`QA-228`, `QA-234` confirmed). | [15-post-scheduled.png](../images/live_meta/15-post-scheduled.png), [16-post-publish-result.png](../images/live_meta/16-post-publish-result.png), [17-posts-list-live.png](../images/live_meta/17-posts-list-live.png) |
| LM-07 | Live Template Triggers | Install `Social DM & Comments` & `Content planner` + signed `"price"` webhook trace | **PASS** | Both templates installed cleanly; signed `"price"` Page comment webhook immediately triggered `Comment keyword: reply and DM` (`497 ms`) and surfaced expected Meta Graph code `100` for synthetic comment ID. Logged Trigger label mismatch (`QA-346`). | [18-templates-installed-live.png](../images/live_meta/18-templates-installed-live.png), [19-webhook-execution-trace.png](../images/live_meta/19-webhook-execution-trace.png) |
| LM-08 | Channels Responsive & Hygiene | `/conversations/channels` live connected viewposites at `768px`/`390px` & cleanup | **PASS** | Connected channel cards rendered cleanly at `768×1024` and `390×844` with `~60px` rail and zero horizontal overflow (`QA-209` confirmed); helper tab/scripts cleaned, zero secrets leaked, all 3 Git repos clean. | [20-channels-live-768.png](../images/live_meta/20-channels-live-768.png), [21-channels-live-390.png](../images/live_meta/21-channels-live-390.png) |

---

## 3. New Deduplicated Findings (`QA-339`–`QA-347`)

| ID | Module | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|---|
| QA-339 | 10. Dashboard, Shell, Auth, Profile, Org, IAM & Docs | Bug | **High** | `AUTH_DEV_RETURN_OTP=true` deadlocks OTP sign-in in production Docker builds: UI hides `DEV_OTP_EVENT` while `AuthnAuthz` suppresses stdout OTP logs | Run Docker stack with `AUTH_DEV_RETURN_OTP=true` and no SMTP server (`FLOWVERSE_SMTP_HOST` unset), open `/login` or `/signup`, submit credentials, and run `./flowverse otp`. | **Expected:** Either UI shows the echoed `otp` when returned by backend, or `AuthnAuthz` logs OTP to stdout when SMTP is off so `./flowverse otp` works.<br>**Actual:** Production Vite build sets `import.meta.env.DEV=false` (no toast) while `AuthnAuthz` checks `if !s.devOTP` and skips stdout logging, leaving `./flowverse otp` empty. | `POST /auth/login` returns `200` with `otp` in JSON; `DEV_OTP_EVENT` skipped; `./flowverse otp` empty. | `FlowgramIO-UI/src/shared/services/http/gatewayAuth.ts:140-142` + `Flowgram-Core-GO-Services-Based-Engine/services/AuthnAuthz/internal/service/auth_service.go:63-68` | [00-otp-deadlock.png](../images/live_meta/00-otp-deadlock.png) |
| QA-340 | 7. Conversations, Channels & Voice Calls | UI/UX | **High** | Unlocked Inbox, Comments tab, and live Thread break on `390px` mobile: blank/clipped channel dropdowns, clipped `'Comments'` tab, horizontal scrollbars, and `~80px` crushed composer | With live channels connected (`FlowVerse QA Test`, `FlowverseQA`), open `/conversations`, `/conversations?tab=comments`, and an active Messenger thread at `390×844`. | **Expected:** Filters, tabs, thread header actions, and reply textarea fit cleanly inside `390px` with zero horizontal overflow.<br>**Actual:** `Every channel` collapses to blank `[ v ]` (`Messages`) or overflows off-screen (`Comments`); `'Comments'` clips to `'Comme'`; active thread header takes `~45%` height and crushes textarea to `~80px`. | Visual overflow & clipping (compounded by `QA-001`/`QA-231` `~185px` sidebar). | `FlowgramIO-UI/src/features/conversations/pages/InboxPage.tsx:97,165,317` + `FlowgramIO-UI/src/features/conversations/components/Thread.tsx:156-234,273-282` | [06-inbox-unlocked-390.png](../images/live_meta/06-inbox-unlocked-390.png), [08-comments-unlocked-390.png](../images/live_meta/08-comments-unlocked-390.png), [10-inbox-live-thread-390.png](../images/live_meta/10-inbox-live-thread-390.png) |
| QA-341 | 7. Conversations, Channels & Voice Calls | Bug | **Medium** | Invalid `?c=` thread deep link polls `404` every 3s indefinitely, shows raw lowercase error, and traps mobile users with no Back button | With live channels connected, open `/conversations?c=00000000-0000-0000-0000-000000000000` on desktop & `390×844` mobile. | **Expected:** Stop polling on terminal `404`, show capitalized recovery screen with Back CTA on mobile & desktop.<br>**Actual:** Fires `GET /api/conversations/0000... -> 404` every 3s forever, shows `'conversation not found'`, and omits `onBack` when `!conv`. | Repeated `GET /api/conversations/0000...?limit=100 -> 404` every `3000ms`. | `FlowgramIO-UI/src/features/conversations/components/Thread.tsx:84-91,140-146`; `InboxPage.tsx:136`; `services/messaging/internal/service/conversations.go:96` | Observed in `LM-04` (`ui_findings.json` + code audit) |
| QA-342 | 7. Conversations, Channels & Voice Calls | UI/UX | **Medium** | Profile-less Messenger/Instagram contacts show inconsistent names between Inbox (`'Messenger user'`) and auto-created CRM Contact (`'Messenger qa_psid_900001'`) | Deliver inbound webhook for profile-less PSID (`qa_psid_900001`), then compare Inbox name vs `/crm` Contact. | **Expected:** Consistent identifiable fallback across Inbox and CRM.<br>**Actual:** CRM saves `'Messenger qa_psid_900001'` while Inbox shows generic `'Messenger user'`. | `GET /api/conversations` returns `contact.name=""`. | `Flowgram-Core-GO-Services-Based-Engine/services/messaging/internal/service/leads.go:102-108` vs `FlowgramIO-UI/src/features/conversations/api.ts:262-268` | [09-inbox-live-thread-1440.png](../images/live_meta/09-inbox-live-thread-1440.png), [12-crm-auto-lead.png](../images/live_meta/12-crm-auto-lead.png) |
| QA-343 | 8. Content Planner, Posts & Media | Bug | **Medium** | Facebook publishing silently drops `'Link (Facebook)'` URL whenever 1 or more images are attached | Create FB Page post with `1+` attached images + `'Link (Facebook)'` URL, approve, and publish. | **Expected:** Attach/append link cleanly or warn/disable `'Link (Facebook)'` when images are attached.<br>**Actual:** Editor saves Link with zero warning, while `publish.go` only reads `req.GetLink()` in `case 0:` (text-only `/feed`). | Code audit verified. | `Flowgram-Core-GO-Services-Based-Engine/services/messaging/internal/publish/publish.go:137-181` & `PostEditorPage.tsx` | [14-post-editor-channels-approved.png](../images/live_meta/14-post-editor-channels-approved.png), [15-post-scheduled.png](../images/live_meta/15-post-scheduled.png) |
| QA-344 | 7. Conversations, Channels & Voice Calls | Edge Case | **Low** | Comments tab channel selector fails to exclude SMS phone number channels | Connect Twilio SMS alongside Meta channels and inspect `/conversations?tab=comments` channel filter. | **Expected:** Filter out both `whatsapp` and `sms` channels.<br>**Actual:** `commentable` only filters `c.kind !== "whatsapp"`, letting `sms` appear despite having no comments. | Code audit verified. | `FlowgramIO-UI/src/features/conversations/pages/InboxPage.tsx:94,313` | [07-comments-unlocked-1440.png](../images/live_meta/07-comments-unlocked-1440.png) |
| QA-345 | 7. Conversations, Channels & Voice Calls | Edge Case | **Low** | `ChannelToken` gRPC endpoint selects Graph host via `c.Auth == 'instagram'` instead of `usesInstagramHost(c)`, breaking pasted Instagram Login tokens | Connect Instagram via pasted IGAA token (`auth='token'`, `kind='instagram'`, `pageId=''`) and call HTTP Request node using channel token. | **Expected:** Return `graph.instagram.com/{version}` matching `usesInstagramHost(c)`.<br>**Actual:** Returns `graph.facebook.com/{version}`, which rejects Instagram Login tokens. | Code audit verified. | `Flowgram-Core-GO-Services-Based-Engine/services/messaging/internal/service/service.go:127,203-204` | Code audit verified |
| QA-346 | 5. Workflow Builder & Execution Engine | UI/UX | **Low** | Executions table mislabels comment-triggered workflow runs as Trigger `'Message'` | Trigger `'Comment keyword: reply and DM'` via signed Page feed comment webhook and inspect `/automation/executions`. | **Expected:** Label reflects `'Comment'` / `'Social'`.<br>**Actual:** All `messaging`-mode triggers map to `'Message'`. | `GET /api/executions` returns `mode='messaging'`. | `FlowgramIO-UI/src/features/workflow-builder/runs/api.ts:74` (`MODE_LABEL.messaging`) | [19-webhook-execution-trace.png](../images/live_meta/19-webhook-execution-trace.png) |
| QA-347 | 7. Conversations, Channels & Voice Calls | UI/UX | **Low** | Channels `'Meta app settings'` collapsed summary warns `'Some of the Meta app is not set up'` even when Facebook Login and Webhooks are live | Set `META_APP_ID` + `META_APP_SECRET` + `META_WEBHOOK_VERIFY_TOKEN` (without standalone `INSTAGRAM_APP_ID`/`SECRET`), connect FB + IG channels, and inspect `/conversations/channels`. | **Expected:** Clarify Facebook Login & Webhooks are active (and standalone IG Login is optional).<br>**Actual:** Shows generic warning `'Some of the Meta app is not set up on this install yet.'` | `GET /api/channels/setup` has `facebook.configured=true`, `webhookVerifyTokenSet=true`, `instagram.configured=false`. | `FlowgramIO-UI/src/features/conversations/pages/ChannelsPage.tsx:380,391` | [20-channels-live-768.png](../images/live_meta/20-channels-live-768.png) |

---

## 4. Cross-Referenced Existing Findings (`19` IDs)

- **`QA-001`** (`LM-02`, `LM-03`, `LM-04`): Shared `ModuleNav` `~185px` mobile width regression re-confirmed on unlocked `InboxPage`, while `ChannelsPage` collapsed cleanly to `~60px`.
- **`QA-021`** (`LM-02`, `LM-03`, `LM-04`): Mobile breadcrumbs truncated (`M... > Conversat...`) at `390px`.
- **`QA-190`** (`LM-01`): `ChooseDialog` uses shared `Dialog.tsx` without `Escape` dismissal or `aria-modal`.
- **`QA-195`** (`LM-03`): `InboxPage` continues 5s `GET /api/conversations` polling while on `Comments` tab.
- **`QA-196`** (`LM-02`): Unlocked Inbox filter pills/dropdowns stay in-memory (lost on reload).
- **`QA-198`** (`LM-02`, `LM-03`, `LM-04`): Unlocked Inbox, Comments, and Thread messages cap at `limit=100` without pagination UI.
- **`QA-201`** (`LM-01`, `LM-06`): `access_token` query-string pattern also applies to `services/messaging/internal/publish/publish.go:296-315`.
- **`QA-207`** (`LM-01`): Channels empty-state heading still omits WhatsApp.
- **`QA-209`** (`LM-08`): Fixed `~60px` icon-only rail with no toggle confirmed on live Channels (`768px` / `390px`).
- **`QA-212`** (`LM-04`): Live Messenger Thread composer is text-only (no attachments, canned replies, internal notes).
- **`QA-228`** (`LM-06`): Published post header renders `Duplicate` via `locked` branch without checking `edit.allowed`.
- **`QA-231`** (`LM-02`, `LM-03`, `LM-04`): `~185px` sidebar width regression compounded Inbox mobile defects.
- **`QA-234`** (`LM-06`): Stacked full-width `<select>` filters on `/content/posts` re-confirmed with live channels (`17-posts-list-live.png`).
- **`QA-258`** (`LM-07`): `'1 workflows'` pluralization bug on `Content planner` card re-confirmed (`18-templates-installed-live.png`).
- **`QA-271`** (`LM-07`): `'Comment keyword: reply and DM'` runs public reply before `meta-private-reply` (`19-webhook-execution-trace.png`).
- **`QA-275`** (`LM-07`): Installed templates keep bakery/offer placeholder copy (`18-templates-installed-live.png`).
- **`QA-295`** (`LM-07`): Live webhook run failed on synthetic ID against live Meta Graph API (no dry-run mode).
- **`BR-06`** (`LM-01`–`LM-08`): Console top-left `FlowVerse` brand present across all captures.
- **`BR-41`** (`LM-01`, `LM-08`): Hardcoded `'FlowVerse uses the numbers you already have in Twilio...'` visible in `Phone numbers`.

---

## 5. New Hardcoded Branding Entries (`BR-60`–`BR-61`)

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-60 | Track 11 (`AuthnAuthz` Outbound OTP Email Subjects) | `"Confirm your FlowVerse account"`, `"Your FlowVerse sign-in code"`, `"Reset your FlowVerse password"` | `Flowgram-Core-GO-Services-Based-Engine/services/AuthnAuthz/internal/service/auth_service.go:50-52` | Code audit verified |
| BR-61 | Track 11 (`AuthnAuthz` Startup & OTP Fallback Logs) | `"no mail server (FLOWVERSE_SMTP_HOST, FLOWVERSE_SMTP_FROM): sign-in codes are written to this log; ./flowverse otp shows them"` & `"no mail server configured (FLOWVERSE_SMTP_HOST)"` | `Flowgram-Core-GO-Services-Based-Engine/services/AuthnAuthz/cmd/server/main.go:146` & `auth_service.go:65` | Code audit verified |

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **7 / 9** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-339 — AUTH_DEV_RETURN_OTP=true deadlocks OTP sign-in in production Docker builds: UI hides DEV_OTP_EVENT while AuthnAuthz suppresses stdout OTP logs
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Either the UI displays the echoed dev OTP when the backend explicitly returns `otp` in the response, or AuthnAuthz continues logging the OTP to stdout when SMTP is disabled so `./flowverse otp` works. Actual: Production Vite builds compile `import.meta.env.DEV` to `false` so no OTP toast is ever dispatched, while AuthnAuthz skips logging the OTP because `s.devOTP` is true (`if !s.devOTP`), leaving `./flowverse otp` empty and deadlocking sign-in unless raw DevTools network responses are inspected.

![QA-339 — 00-otp-deadlock.png](../images/live_meta/00-otp-deadlock.png)

### QA-340 — Unlocked Inbox, Comments tab, and live Thread break on 390px mobile: blank/clipped channel dropdowns, clipped 'Comments' tab, horizontal scrollbars, and ~80px crushed composer
**Category:** UI/UX · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: All filter controls, tabs, thread header actions, and reply composer fit cleanly within 390px with zero horizontal overflow and a usable multi-word textarea. Actual: (1) In Messages list, 'Every channel' collapses to a blank '[ v ]' box while 'Search names and messages' truncates to 'Search name'; (2) In Comments tab, 'Every channel' overflows right and clips its chevron while 'Comments' tab clips to 'Comme' with inner/outer horizontal scrollbars; (3) In live Thread, 4 stacked action controls take ~45% of viewport height and the composer textarea is crushed to ~80px ('Reply to / Messen...' with vertical scrollbar).

![QA-340 — 06-inbox-unlocked-390.png](../images/live_meta/06-inbox-unlocked-390.png)
![QA-340 — 08-comments-unlocked-390.png](../images/live_meta/08-comments-unlocked-390.png)
![QA-340 — 10-inbox-live-thread-390.png](../images/live_meta/10-inbox-live-thread-390.png)

### QA-342 — Profile-less Messenger/Instagram contacts show inconsistent names between Inbox ('Messenger user') and auto-created CRM Contact ('Messenger qa_psid_900001')
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Consistent, distinguishable fallback naming across Inbox and CRM so multiple profile-less threads can be told apart. Actual: CRM names the record 'Messenger qa_psid_900001' while Inbox renders generic 'Messenger user' for every profile-less sender.

![QA-342 — 09-inbox-live-thread-1440.png](../images/live_meta/09-inbox-live-thread-1440.png)
![QA-342 — 12-crm-auto-lead.png](../images/live_meta/12-crm-auto-lead.png)

### QA-343 — Facebook publishing silently drops the 'Link (Facebook)' URL whenever 1 or more images are attached
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Either include/append the Facebook link on image posts or disable/warn on the 'Link (Facebook)' field when images are attached. Actual: PostEditorPage accepts and saves the Link field alongside images with no warning, while publish.go only sends `link` in `case 0:` (text-only `/feed`) and ignores `req.GetLink()` when images are present.

![QA-343 — 14-post-editor-channels-approved.png](../images/live_meta/14-post-editor-channels-approved.png)
![QA-343 — 15-post-scheduled.png](../images/live_meta/15-post-scheduled.png)

### QA-344 — Comments tab channel selector fails to exclude SMS phone number channels
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Only comment-capable channels (Facebook Pages / Messenger and Instagram) appear in the Comments tab channel filter. Actual: `CommentsList` only filters out `whatsapp`, allowing `sms` channels to appear despite having no posts or comments.

![QA-344 — 07-comments-unlocked-1440.png](../images/live_meta/07-comments-unlocked-1440.png)

### QA-346 — Executions table mislabels comment-triggered workflow runs as Trigger 'Message'
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Trigger column reflects 'Comment' (or 'Social' / 'Messaging'). Actual: 'Comment keyword: reply and DM' is labeled `Trigger: Message` because all messaging-stream runs map to `'Message'`.

![QA-346 — 19-webhook-execution-trace.png](../images/live_meta/19-webhook-execution-trace.png)

### QA-347 — Channels 'Meta app settings' collapsed summary warns 'Some of the Meta app is not set up' even when Facebook Login and Webhooks are live
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Clarify Facebook Login & Webhooks are active (and standalone Instagram Login is optional/unconfigured). Actual: Displays ambiguous warning 'Some of the Meta app is not set up on this install yet.'

![QA-347 — 20-channels-live-768.png](../images/live_meta/20-channels-live-768.png)

### Code / API Audit Findings (No UI Screenshot)

- **QA-341** (*Bug*, **Medium**): Invalid ?c= thread deep link polls 404 every 3s indefinitely, shows raw lowercase error, and traps mobile users with no Back button
- **QA-345** (*Edge Case*, **Low**): ChannelToken gRPC endpoint selects Graph API host via c.Auth == 'instagram' instead of usesInstagramHost(c), breaking pasted Instagram Login tokens

<!-- VISUAL_GALLERY_END -->
