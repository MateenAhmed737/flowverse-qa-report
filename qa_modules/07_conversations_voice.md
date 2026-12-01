# Module 7 — Conversations, Channels & Voice Calls (Deep QA Report)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Act as the test sub-agent for this task. Perform exhaustive Real-UI ... (`codex/gpt-6.2-sol`)  
**Visual Pixel & Code Audit (Step B):** Module 7 Step B — Visual Pixel & Code Audit (Conversations, Channels ... (`antigravity/gemini-4-neon`)  
**Summary Counts:** **14 Scenarios** (`7 PASS`, `4 FAIL`, `3 BLOCKED`) · **30 Screenshots Audited** · **27 Findings** (`5 Bug`, `7 Edge Case`, `9 UI/UX`, `6 Missing Feature` — `2 High`, `8 Med`, `16 Low`, `1 Nit`) · **8 Module 7 Hardcoded Branding Entries (`BR-37`–`BR-44`)**

---

## 1. Header & Coverage Scope

- **Routes Audited:** `/conversations` (`InboxPage`: `Messages` & `Comments` tabs, `?tab=comments`, `?c=` thread deep link, `inbox-no-channels` gate), `/conversations/channels` (`ChannelsPage`, `ConnectDialog` Facebook/Instagram/token connect, `ChooseDialog` `?pending=`, `MetaSetup` copy buttons, `PhonePanel` `ConnectTwilioDialog`), `/conversations/calls` (`CallsPage`, search/direction/status/agent filters, `PlaceCallDialog`, `CallDrawer` `?call=`), `/agents/:id` Voice Studio `"Talk to it"` (`VoiceTest` / `PhoneTestPanel`), public `/phone` (`TestPhonePage`), public `/call/:id` (`PhoneCallPage`), and CRM Contact `ConsentStrip` / `ConsentDialog`.
- **Viewports Tested:** Desktop (`1440×900`), Tablet (`768×1024`), Mobile (`390×844`).
- **Codebases Inspected:** `FlowgramIO-UI/src/(features/conversations/**|features/calls/**|features/agents/components/{VoiceTest,PhoneTestPanel,TestPhoneCard}.tsx|features/sites/components/Dialog.tsx)`, `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/handler/{messaging,telephony,twiliovoice}.go`, `services/messaging/internal/{meta/meta.go,service/{service,conversations,telephony}.go,store/store.go,config/config.go}`, and `services/voice/internal/{relay/ws.go,studio/handler.go,testphone/testphone.go,service/{service,studio}.go},config/config.go}`.
- **Test Tag Prefix & Retained Policy:** `[QA-M7-001]` (per user instruction, all Module 7 QA fixtures created in `Main` were intentionally **retained** cleanly rather than deleted).

---

## 2. Complete 14-Scenario Real-UI Execution Log

| # | Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M7-01 | Inbox Baseline | Messages Inbox baseline & 3-viewport layout (`/conversations`) | **PASS** | Baseline loaded across `1440px`/`768px`/`390px` with zero horizontal overflow (`Main` had 0 connected channels -> `inbox-no-channels` gate). Flagged fixed `60px` icon-only rail (`QA-209`), Messages copy omitting SMS (`QA-202`), and unnecessary `5s` polling (`QA-195`). | [01-inbox-1440.png](../images/m7/01-inbox-1440.png), [01-inbox-768.png](../images/m7/01-inbox-768.png), [01-inbox-390.png](../images/m7/01-inbox-390.png) |
| M7-02 | Inbox Filters | Search, `All`/`Mine`/`Unassigned`/`Needs a person` pills, status & channel filters | **BLOCKED** | Search & filter controls were gated behind `inbox-no-channels` (zero connected channels in `Main`). Source audit confirmed filters use local React state rather than URL params (`QA-196`), lack pagination beyond `100` (`QA-198`, `QA-214`), and lack bulk actions/compose (`QA-211`, `QA-215`). | [02-inbox-filters.png](../images/m7/02-inbox-filters.png) |
| M7-03 | Inbox Thread | Read-only thread controls & invalid `?c=` deep link | **BLOCKED** | No live threads existed to inspect read-only (`inbox-no-channels`). Deep-linking `?c=0000...` exposed an unhandled race where `<Thread>` mounted while `channels===null`, fired a `404 GET /api/conversations/:id`, then unmounted silently behind the gate (`QA-194`). | [04-inbox-invalid-thread.png](../images/m7/04-inbox-invalid-thread.png) |
| M7-04 | Comments Tab | `/conversations?tab=comments` URL persistence, filter & reply editor | **BLOCKED** | `?tab=comments` URL persisted cleanly across hard reload, **but** channel selector & comment reply controls were gated behind `inbox-no-channels` (and gate copy inaccurately showed Messages/WhatsApp text on Comments tab, `QA-202`). | [05-comments-1440.png](../images/m7/05-comments-1440.png), [05-comments-390.png](../images/m7/05-comments-390.png) |
| M7-05 | Channels Directory | `/conversations/channels` 3-viewport layout & `Meta app settings` Copy | **FAIL** | Directory & Twilio empty card rendered cleanly without overflow across viewports, **but** clicking Copy in `SetupRow` on an unfocused tab threw an uncaught `Clipboard NotAllowedError` exception due to missing `.catch()` (`QA-193`); empty card omits WhatsApp (`QA-207`). | [06-channels-1440.png](../images/m7/06-channels-1440.png), [06-channels-768.png](../images/m7/06-channels-768.png), [06-channels-390.png](../images/m7/06-channels-390.png), [07-meta-setup.png](../images/m7/07-meta-setup.png) |
| M7-06 | Connect Dialog | `ConnectDialog` OAuth cards, pasted token tabs & Meta code 190 error handling | **PASS** | OAuth setup notices, WhatsApp Phone Number ID required toggle, and invalid-token Meta code 190 rejection worked cleanly (raw env var leakage & hidden WhatsApp card logged in `QA-207`; `Escape` tracked in `M7-13`). | [08-connect-channel-dialog.png](../images/m7/08-connect-channel-dialog.png), [09-connect-token-error.png](../images/m7/09-connect-token-error.png) |
| M7-07 | Twilio & Pending | `ConnectTwilioDialog` SID/token/API-key validation & invalid `?pending=` `ChooseDialog` | **PASS** | Inline SID/token regex validation, optional API key pair validation, Twilio rejection (`twilio-error`), and expired `ChooseDialog` (`choose-error`) all worked cleanly without mutating state. | [10-twilio-connect-dialog.png](../images/m7/10-twilio-connect-dialog.png), [11-choose-dialog-invalid.png](../images/m7/11-choose-dialog-invalid.png) |
| M7-08 | Calls Directory | `/conversations/calls` list, status badges & 3-viewport responsiveness | **PASS** | Calls table, Direction/Outcome/Agent/Test badges, and Refresh worked across `1440px`/`768px`/`390px` with zero horizontal overflow; noted `CallsPage` subtitle mismatch (`QA-206`) & lack of Test-call filter (`QA-213`). | [12-calls-1440.png](../images/m7/12-calls-1440.png), [12-calls-768.png](../images/m7/12-calls-768.png), [12-calls-390.png](../images/m7/12-calls-390.png) |
| M7-09 | Calls Filters & Dial | Calls URL-persisted filters & `PlaceCallDialog` invalid phone handling | **FAIL** | Search/Direction/Status/Agent filters persisted in URL across hard reload, **but** submitting `'not-a-phone-qa-m7'` created a permanent `'Not allowed'` (`blocked`) DB row (`2cb81022-...`) in Calls history instead of 400 validation (`QA-192`), and dropdown defaulted to non-voice `'Comment moderation'` (`QA-199`). | [13-place-call-dialog.png](../images/m7/13-place-call-dialog.png), [14-place-call-validation.png](../images/m7/14-place-call-validation.png) |
| M7-10 | Voice Studio E2E | Create Draft `[QA-M7-001] Voice Receptionist`, Studio Test call, `/call/:id` & `CallDrawer` | **FAIL** | Studio panel, QR `/call/:id?t=...` mobile call UI (`390px`), greeting playback, and CallDrawer persistence all worked, **but** `CallDrawer` falsely rendered `Twilio cost: ~$0.09` on the free browser-speech Test call (`QA-191`), avatar showed `'[V'` (`QA-204`), and header showed `'WHY IT CALLED'` on an incoming call (`QA-206`). | [15-voice-studio-panel.png](../images/m7/15-voice-studio-panel.png), [16-public-phone-call-390.png](../images/m7/16-public-phone-call-390.png), [17-calls-after-studio.png](../images/m7/17-calls-after-studio.png), [18-call-drawer-1440.png](../images/m7/18-call-drawer-1440.png), [18-call-drawer-390.png](../images/m7/18-call-drawer-390.png) |
| M7-11 | Public & 404 States | Public `/phone`, `/phone?t=invalid-qa-m7`, `/call/0000...`, `?call=0000...` | **PASS** | Missing/invalid states handled cleanly without crash (`document.title === "FlowVerse test phone"` confirmed `BR-37`). Noted flush-left `/call` error alignment (`QA-203`), delayed invalid-token detection (`QA-200`), WebSocket token query/Origin gaps (`QA-197`), and raw lowercase `'call not found'` (`QA-205`). | [19-public-test-phone-notoken.png](../images/m7/19-public-test-phone-notoken.png), [20-public-test-phone-invalid.png](../images/m7/20-public-test-phone-invalid.png), [21-public-call-notoken.png](../images/m7/21-public-call-notoken.png), [22-calls-invalid-drawer.png](../images/m7/22-calls-invalid-drawer.png) |
| M7-12 | Phone Consent | Contact `ConsentStrip` & `ConsentDialog` on E.164 CRM Contact | **PASS** | `ConsentStrip` and `ConsentDialog` rendered cleanly on existing QA E.164 contact (`+92 300 1234567`) without mutating consent (`BR-24` `"No calls from FlowVerse..."` re-verified; `Escape` tracked in `M7-13`). | [23-consent-dialog.png](../images/m7/23-consent-dialog.png) |
| M7-13 | Modals & Escape | `Escape` dismissal across 5 dialogs + `CallDrawer` & native dialog check | **FAIL** | Zero `window.alert`/`confirm`/`prompt` native dialogs appeared and both `CallDrawer` tests closed on `Escape`, **but** all 5 `Dialog.tsx`-backed modals (`ConnectDialog`, `ConnectTwilioDialog`, `ChooseDialog`, `PlaceCallDialog`, `ConsentDialog`) ignored `Escape` (`QA-190`). | Verified in `ui_findings.json` & `Dialog.tsx` |
| M7-14 | Hygiene & Branding | Network/console audit, branding strings, retained QA items & tab closure | **PASS** | Retained Draft `[QA-M7-001]`, Studio test call `9e35ab5e-...`, and validation row `2cb81022-...`; pre-existing channels/Twilio untouched; zero live calls/messages sent; dedicated Chrome tab closed cleanly (`tabClosed: true`). | Verified in `ui_findings.json` & code audit |

---

## 3. Functional Bugs & Edge Cases (`QA-190`–`QA-201`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-190 | Bug | **High** | Shared `Dialog` component ignores `Escape` key across all five Module 7 modals | Open `ConnectDialog`, `ConnectTwilioDialog`, `ChooseDialog`, `PlaceCallDialog`, or `ConsentDialog` and press `Escape`. | **Expected:** `Escape` closes the active modal.<br>**Actual:** All 5 modals stayed open while `CallDrawer` closed. | Observed in M7-13 (`Dialog.tsx` vs `CallsPage.tsx:281-285`). | `FlowgramIO-UI/src/features/sites/components/Dialog.tsx:13-46` omits `Escape` `keydown` listener. | [08-connect-channel-dialog.png](../images/m7/08-connect-channel-dialog.png) |
| QA-191 | Bug | **Medium** | Free browser-speech Studio test call displays estimated Twilio cost (`~$0.09`) | Run a `Browser speech` Studio test call (`20s`) and open its `CallDrawer` on `/conversations/calls`. | **Expected:** Hide Twilio cost or show `Free (test)` when `call.test === true`.<br>**Actual:** Rendered `Twilio cost: ~$0.09` beneath `Test call · browser speech`. | `POST /api/calls/studio 200`; `durationSeconds: 20`. | `FlowgramIO-UI/src/features/calls/pages/CallsPage.tsx:321-326` & `calls/api.ts:226-229` ignore `call.test`. | [18-call-drawer-1440.png](../images/m7/18-call-drawer-1440.png) |
| QA-192 | Bug | **Medium** | Malformed phone number in `PlaceCallDialog` persists a permanent `'Not allowed'` row in Call History | Open `+ Call someone`, submit `'not-a-phone-qa-m7'`, and view `/conversations/calls`. | **Expected:** Inline / HTTP `400` validation rejection with no DB row inserted.<br>**Actual:** Permanently persisted row `2cb81022-...` with `'Not allowed'` badge. | `POST /api/calls` returned blocked `Call` row (`200`). | `CallsPage.tsx:449-480` lacks E.164 validation; `services/voice/internal/service/service.go:904-954` + `telephony.go:444-450` store invalid E.164 as `status="blocked"`. | [14-place-call-validation.png](../images/m7/14-place-call-validation.png), [12-calls-1440.png](../images/m7/12-calls-1440.png) |
| QA-193 | Bug | **Medium** | Uncaught Clipboard `NotAllowedError` promise rejection in Meta app settings copy buttons | Open `/conversations/channels` -> `Meta app settings` without document focus and click a Copy icon. | **Expected:** Catch clipboard failure gracefully without throwing.<br>**Actual:** Uncaught `NotAllowedError: Document is not focused.` exception. | `Runtime.exceptionThrown` in `M7-05`. | `FlowgramIO-UI/src/features/conversations/pages/ChannelsPage.tsx:425-430` lacks `.catch(...)` on `writeText()`. | [07-meta-setup.png](../images/m7/07-meta-setup.png) |
| QA-194 | Bug | **Medium** | `InboxPage` race condition on invalid thread deep link fires wasted `404` then hides error behind `no-channels` gate | With 0 channels connected, navigate to `/conversations?c=00000000-0000-0000-0000-000000000000`. | **Expected:** Wait for `channels` before mounting `<Thread>` or surface invalid-thread message.<br>**Actual:** Fires `GET /api/conversations/0000... -> 404` then swaps to `inbox-no-channels`. | `GET /api/conversations/0000... -> 404`. | `InboxPage.tsx:41,123,195-202` mounts `<Thread>` while `channels === null`. | [04-inbox-invalid-thread.png](../images/m7/04-inbox-invalid-thread.png) |
| QA-195 | Edge Case | **Low** | `InboxPage` polls `GET /api/conversations` every 5s even with zero channels or while viewing `Comments` tab | Code audit of `InboxPage.tsx` `setInterval(load, 5000)` on `/conversations` & `?tab=comments`. | **Expected:** Pause list polling when `live.length === 0` or `tab === "comments"`.<br>**Actual:** Polls unconditionally alongside `CommentsList`. | Code audit verified. | `FlowgramIO-UI/src/features/conversations/pages/InboxPage.tsx:70-74`. | [01-inbox-1440.png](../images/m7/01-inbox-1440.png) |
| QA-196 | Edge Case | **Low** | Inbox search and filter state is not persisted in URL search params (lost on reload) | Code audit comparing `InboxPage.tsx` (`useState`) vs `CallsPage.tsx` (`useSearchParams`). | **Expected:** Persist `q`, `status`, `filter`, and `channel` in URL.<br>**Actual:** Reload resets Inbox filters back to defaults (`status: open`, `filter: all`). | Code audit verified. | `FlowgramIO-UI/src/features/conversations/pages/InboxPage.tsx:43-44`. | [02-inbox-filters.png](../images/m7/02-inbox-filters.png) |
| QA-197 | Edge Case | **Medium** | Voice WebSocket endpoints lack `Origin` validation, read deadlines, and constant-time token comparison, and pass tokens in URL query strings | Code audit of `relay/ws.go`, `studio/handler.go`, `testphone.go`, `service.go`, and `useStudioCall.ts`. | **Expected:** Validate `Origin` (or auth via first WS frame), set read deadlines, and use `subtle.ConstantTimeCompare`.<br>**Actual:** Tokens pass in `?token=...`, `Upgrade` skips `Origin`, no `Read` deadline, non-constant-time `!=`. | Code audit verified. | `relay/ws.go:37-68,80-111; studio/handler.go:20; testphone.go:71; service.go:659; studio.go:121; useStudioCall.ts:74-75`. | [16-public-phone-call-390.png](../images/m7/16-public-phone-call-390.png) |
| QA-198 | Edge Case | **Low** | Inbox conversations, comments, and thread messages silently cap at 100 items with no pagination controls | Code audit of `conversations/api.ts`, `InboxPage.tsx`, and `Thread.tsx`. | **Expected:** Support offset/cursor pagination or `'Load older'`.<br>**Actual:** Hardcodes `limit: 100` and discards `r.total` & `d.more`. | Code audit verified. | `FlowgramIO-UI/src/features/conversations/api.ts:210,214,230`. | Code audit verified |
| QA-199 | Edge Case | **Low** | `PlaceCallDialog` lists all workspace agents (including non-voice agents) and defaults to a non-voice agent | Click `+ Call someone` on `/conversations/calls` and inspect Agent selector. | **Expected:** Filter/prioritize voice-capable agents.<br>**Actual:** Defaulted to `'Comment moderation'` across all workspace agents. | Observed in M7-09 (`PlaceCallDialog`). | `FlowgramIO-UI/src/features/calls/pages/CallsPage.tsx:57,441,491-498`. | [13-place-call-dialog.png](../images/m7/13-place-call-dialog.png) |
| QA-200 | Edge Case | **Low** | `TestPhonePage` does not validate pairing token on load; invalid tokens take ~15s of retries after click to report failure | Navigate to `/phone?t=invalid-qa-m7` and observe initial screen + `TestPhonePage.tsx` reconnect backoff. | **Expected:** Detect invalid/expired token promptly without ~15s backoff loop.<br>**Actual:** Shows `'Get calls here'` as valid until click + multiple WS retries (`1s->2s->4s->8s`). | Observed in M7-11 (`TestPhonePage.tsx`). | `FlowgramIO-UI/src/features/calls/public/TestPhonePage.tsx:18,63-125`. | [20-public-test-phone-invalid.png](../images/m7/20-public-test-phone-invalid.png) |
| QA-201 | Edge Case | **Low** | Meta Graph API client passes access tokens in URL query strings instead of `Authorization: Bearer` headers | Code audit of `services/messaging/internal/meta/meta.go` HTTP request construction. | **Expected:** Send tokens via `Authorization: Bearer` header.<br>**Actual:** Appends `access_token` query parameter to Graph API URLs. | Code audit verified. | `services/messaging/internal/meta/meta.go:186-208`. | Code audit verified |

---

## 4. Pixel-Level UI/UX Polish Audit (`QA-202`–`QA-210`)

### Visual Review Highlights Across All 30 Screenshots
- **Mobile (`390×844` — `01-inbox-390.png`, `05-comments-390.png`, `06-channels-390.png`, `12-calls-390.png`, `16-public-phone-call-390.png`, `18-call-drawer-390.png`):** Core Inbox/Channels/Calls screens stack cleanly without horizontal scroll (`scrollWidth === 390`), **but** the shared `60px` icon-only left rail consumes `~15%` width without a collapsible drawer (`QA-209`), public phone call avatars render `'[V'` for bracketed agent names (`QA-204`), and `CallDrawer` repeats `Twilio cost: ~$0.09` (`QA-191`).
- **Tablet (`768×1024` — `01-inbox-768.png`, `06-channels-768.png`, `12-calls-768.png`):** Layout wraps cleanly with zero overflow, **but** the `60px` icon-only sidebar has no expand toggle (`QA-209`) and global topbar search disappears.
- **Desktop (`1440×900` & dialogs — 21 captures):** Hierarchy and contrast are strong, marred by the persistent `'not-a-phone-qa-m7'` (`Not allowed`) history row (`QA-192`), Messages/WhatsApp copy shown on the `Comments` empty gate (`QA-202`), missing WhatsApp & raw env var names (`META_APP_ID`, `INSTAGRAM_APP_ID`, `FLOWVERSE_MASTER_KEY`) in `ConnectDialog` (`QA-207`), flush-left `/call` missing-token screen (`QA-203`), raw lowercase `'call not found'` in invalid `CallDrawer` (`QA-205`), `'WHY IT CALLED'` on incoming calls (`QA-206`), inconsistent `PlaceCallDialog` error styling (`QA-208`), and extensive hardcoded `FlowVerse` strings (`QA-210`).

| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-202 | **Low** | Inbox empty-state copy is inaccurate for both `Comments` tab and SMS channels | `/conversations` & `/conversations?tab=comments` with 0 channels. | `InboxPage.tsx:123-131` | [01-inbox-1440.png](../images/m7/01-inbox-1440.png), [05-comments-1440.png](../images/m7/05-comments-1440.png) |
| QA-203 | **Low** | Public `PhoneCallPage` missing-token screen is flush-left at top edge | Visit `/call/00000000-0000-0000-0000-000000000000` without `?t=`. | `PhoneCallPage.tsx:105-112` | [21-public-call-notoken.png](../images/m7/21-public-call-notoken.png) |
| QA-204 | **Low** | Public phone call avatar initials include leading punctuation (`'[V'`) | Open QR `/call/:id?t=...` for `[QA-M7-001] Voice Receptionist` at `390×844`. | `PhoneCallPage.tsx:339-342` | [16-public-phone-call-390.png](../images/m7/16-public-phone-call-390.png) |
| QA-205 | **Low** | Invalid `CallDrawer` displays raw uncapitalized backend error string | Open `/conversations/calls?call=00000000-0000-0000-0000-000000000000`. | `CallsPage.tsx:312` (`services/voice/.../service.go:1041`) | [22-calls-invalid-drawer.png](../images/m7/22-calls-invalid-drawer.png) |
| QA-206 | **Low** | `CallsPage` subtitle and `CallDrawer` `'WHY IT CALLED'` heading mismatch test/incoming calls | `/conversations/calls` header & incoming Studio test call drawer. | `CallsPage.tsx:97,347` | [12-calls-1440.png](../images/m7/12-calls-1440.png), [18-call-drawer-1440.png](../images/m7/18-call-drawer-1440.png) |
| QA-207 | **Low** | Channels empty state omits WhatsApp and `ConnectDialog` exposes raw backend env-var names | `/conversations/channels` & `+ Connect a channel`. | `ChannelsPage.tsx:161; ConnectDialog.tsx:36,118,124-152` | [06-channels-1440.png](../images/m7/06-channels-1440.png), [08-connect-channel-dialog.png](../images/m7/08-connect-channel-dialog.png) |
| QA-208 | **Nit** | `PlaceCallDialog` error styling is inconsistent with other Module 7 dialogs | Submit invalid phone in `PlaceCallDialog`. | `CallsPage.tsx:523-527` | [14-place-call-validation.png](../images/m7/14-place-call-validation.png) |
| QA-209 | **Low** | Collapsed `60px` icon-only sidebar on tablet/mobile has no expand toggle or drawer | `/conversations`, `/conversations/channels`, `/conversations/calls` at `768px` & `390px`. | App shell sidebar | [01-inbox-768.png](../images/m7/01-inbox-768.png), [01-inbox-390.png](../images/m7/01-inbox-390.png) |
| QA-210 | **Low** | Hardcoded `FlowVerse` / `fv.*` branding across public Test Phone title, `phoneLink` storage key, `Channels`/`Connect`/`PhonePanel`/`Thread` UI copy, and messaging/voice backend errors & env configs (`BR-37`–`BR-44`) | Inspect `/phone` title, `localStorage`, Module 7 UI dialogs, and Go messaging/voice services (`BR-06`/`BR-24`/`BR-33` tracked earlier). | `TestPhonePage.tsx:32; phoneLink.ts:6; ChannelsPage.tsx; ConnectDialog.tsx; PhonePanel.tsx; Thread.tsx; messaging & voice Go services` | [06-channels-1440.png](../images/m7/06-channels-1440.png), [10-twilio-connect-dialog.png](../images/m7/10-twilio-connect-dialog.png) |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-211`–`QA-216`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|
| QA-211 | **High** | No UI to initiate a new outbound SMS/message conversation from Inbox | `'New message'` compose flow to initiate an outbound SMS or WhatsApp template message directly from Inbox (`POST /telephony/sms` exists). | `InboxPage.tsx:98-180` vs `gateway/internal/handler/telephony.go:105-112` |
| QA-212 | **Medium** | No file/image attachments, canned responses, WhatsApp templates, or internal notes in `Thread` composer | Attachment upload, canned replies, approved WhatsApp templates outside 24h window, and internal team notes (`SendMessage` supports attachments/buttons). | `Thread.tsx:263-295` vs `messaging/internal/service/conversations.go:201-214` |
| QA-213 | **Medium** | No filter to hide Test calls, delete test/blocked call rows, or export call logs | Toggle to exclude Studio `Test` calls, delete test/blocked entries, and CSV export of call history. | `FlowgramIO-UI/src/features/calls/pages/CallsPage.tsx:117-150` |
| QA-214 | **Medium** | No pagination / load-more UI for Inbox conversations, Comments, or older Thread messages | Infinite scroll or `'Load older'` pagination consuming `total`/`more`/`before` instead of truncating at `100`. | `FlowgramIO-UI/src/features/conversations/api.ts:210,214,230; InboxPage.tsx; Thread.tsx` |
| QA-215 | **Low** | No bulk actions in Inbox or search/filter controls in Comments tab | Multi-select bulk mark-done/assign/read in Inbox and search/unreplied/hidden filters on post comments. | `FlowgramIO-UI/src/features/conversations/pages/InboxPage.tsx:135-193,315-326` |
| QA-216 | **Low** | No webhook delivery diagnostics viewer or Twilio number search/purchase flow in Channels | Recent webhook delivery health/errors viewer (`webhook_events`) and in-app Twilio number search/provisioning. | `ChannelsPage.tsx; PhonePanel.tsx:153-155` |

---

## 6. Hardcoded Branding Inventory (`BR-37`–`BR-44`)

*(Global navbar `FlowVerse` logo, Contact Consent copy `Consent.tsx:143`, and `<title>FlowVerse</title>` are already tracked under `BR-06`, `BR-24`, and `BR-33`.)*

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-37 | Module 7 (Public Test Phone Title) | `document.title = "FlowVerse test phone"` | `FlowgramIO-UI/src/features/calls/public/TestPhonePage.tsx:32` | [20-public-test-phone-invalid.png](../images/m7/20-public-test-phone-invalid.png) |
| BR-38 | Module 7 (`localStorage` Key) | `fv.phoneLinkBase` | `FlowgramIO-UI/src/features/calls/studio/phoneLink.ts:6` | — |
| BR-39 | Module 7 (Channels UI Copy) | `FlowVerse forgets the access token...`, `Meta is not sending this channel's messages to FlowVerse yet.` | `FlowgramIO-UI/src/features/conversations/pages/ChannelsPage.tsx:249,281` | — |
| BR-40 | Module 7 (ConnectDialog UI Copy) | `FLOWVERSE_MASTER_KEY`, `FlowVerse reads which Page it is for.`, `FlowVerse subscribes the app to its messages.` | `FlowgramIO-UI/src/features/conversations/components/ConnectDialog.tsx:118,204,206` | [09-connect-token-error.png](../images/m7/09-connect-token-error.png) |
| BR-41 | Module 7 (PhonePanel UI — 10 strings) | `FlowVerse uses the numbers you already have in Twilio...`, `Use with FlowVerse`, `FlowVerse stores these encrypted...` (+7 strings) | `FlowgramIO-UI/src/features/conversations/components/PhonePanel.tsx:63,131,174,194,231,301,356,445,446,473` | [06-channels-1440.png](../images/m7/06-channels-1440.png), [10-twilio-connect-dialog.png](../images/m7/10-twilio-connect-dialog.png) |
| BR-42 | Module 7 (Thread SMS Opt-Out) | `This number opted out of texts: FlowVerse will not text it until they reply START.` | `FlowgramIO-UI/src/features/conversations/components/Thread.tsx:151` | — |
| BR-43 | Module 7 (Messaging Go Errors) | `...reach FlowVerse`, `...check that webhooks...`, `...not in use with FlowVerse` (API & Twilio SMS webhook responses) | `Flowgram-Core-GO-Services-Based-Engine/services/messaging/internal/service/(service.go:325|telephony.go:155,532,660)` | — |
| BR-44 | Module 7 (Messaging & Voice Configs) | `FLOWVERSE_MASTER_KEY`, `FLOWVERSE_URL` | `services/messaging/internal/(store/store.go:29|config/config.go:14,20)` & `services/voice/internal/config/config.go:15` | — |

---

## 7. Fixture Retention & Hygiene Verification

- **Retained QA Fixtures (per updated instruction: *"Don't remove QA things from now on."*):**
  - `[QA-M7-001] Voice Receptionist` retained in **Draft** state (`/agents/ce81412a-4c91-4cf9-a091-e65eebdc3583`).
  - Studio test call `9e35ab5e-8bba-4a34-99ae-e795be1a8553` (`Completed`, `Test`, `20s`) and invalid-phone validation row `2cb81022-f258-4ade-8c8c-d089f49e25c7` (`Not allowed`) retained in `/conversations/calls`.
  - CRM E.164 Contact consent inspected read-only without saving modifications.
- **Safety & Tab Hygiene:** Pre-existing channels/Twilio baseline untouched (`preExistingChannelsUntouched: true`), zero live messages or paid phone calls placed, dedicated Chrome QA tab closed cleanly (`tabClosed: true`, `qaTabsRemaining: []`), and zero repository files modified.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **25 / 27** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-190 — Shared `Dialog` component ignores `Escape` key across all five Module 7 modals
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: `Escape` closes the active modal. Actual: All 5 modals stayed open while `CallDrawer` closed.

![QA-190 — 08-connect-channel-dialog.png](../images/m7/08-connect-channel-dialog.png)

### QA-191 — Free browser-speech Studio test call displays estimated Twilio cost (`~$0.09`)
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Hide Twilio cost or show `Free (test)` when `call.test === true`. Actual: Displayed `Twilio cost: ~$0.09` beneath `Test call · browser speech`.

![QA-191 — 18-call-drawer-1440.png](../images/m7/18-call-drawer-1440.png)

### QA-192 — Malformed phone number in `PlaceCallDialog` persists a permanent `'Not allowed'` row in Call History
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Inline / HTTP 400 rejection without DB insertion. Actual: Permanently persisted row `2cb81022-...` (`'Not allowed'`).

![QA-192 — 14-place-call-validation.png](../images/m7/14-place-call-validation.png)

### QA-193 — Uncaught Clipboard `NotAllowedError` promise rejection in Meta app settings copy buttons
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Catch clipboard errors gracefully without throwing. Actual: Uncaught `NotAllowedError: Document is not focused.`

![QA-193 — 07-meta-setup.png](../images/m7/07-meta-setup.png)

### QA-194 — `InboxPage` race condition on invalid thread deep link fires wasted `404` then hides error behind `no-channels` gate
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Wait for `channels` before mounting `<Thread>` or surface invalid-thread notice. Actual: Fires `GET /api/conversations/0000... -> 404` then swaps to `inbox-no-channels`.

![QA-194 — 04-inbox-invalid-thread.png](../images/m7/04-inbox-invalid-thread.png)

### QA-195 — `InboxPage` polls `GET /api/conversations` every 5s even with zero channels or while viewing `Comments` tab
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Pause list polling when `live.length === 0` or `tab === "comments"`. Actual: Polls unconditionally alongside `CommentsList`.

![QA-195 — 01-inbox-1440.png](../images/m7/01-inbox-1440.png)

### QA-196 — Inbox search and filter state is not persisted in URL search params (lost on reload)
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Persist `q`, `status`, `filter`, and `channel` in URL. Actual: Reload resets Inbox filters back to defaults (`status: open`, `filter: all`).

![QA-196 — 02-inbox-filters.png](../images/m7/02-inbox-filters.png)

### QA-197 — Voice WebSocket endpoints lack `Origin` validation, read deadlines, and constant-time token comparison, and pass tokens in URL query strings
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Validate `Origin` (or frame-based auth), enforce read deadlines, and use `subtle.ConstantTimeCompare`. Actual: Tokens pass in `?token=...`, `Upgrade` skips `Origin`, no `Read` deadline, non-constant-time `!=`.

![QA-197 — 16-public-phone-call-390.png](../images/m7/16-public-phone-call-390.png)

### QA-199 — `PlaceCallDialog` lists all workspace agents (including non-voice agents) and defaults to a non-voice agent
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Filter/prioritize voice-capable agents. Actual: Defaulted to `'Comment moderation'` across all workspace agents.

![QA-199 — 13-place-call-dialog.png](../images/m7/13-place-call-dialog.png)

### QA-200 — `TestPhonePage` does not validate pairing token on load; invalid tokens take ~15s of retries after click to report failure
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Detect invalid tokens immediately without ~15s retry loop. Actual: Shows `'Get calls here'` until clicked, then backs off `1s->2s->4s->8s`.

![QA-200 — 20-public-test-phone-invalid.png](../images/m7/20-public-test-phone-invalid.png)

### QA-202 — Inbox empty-state copy is inaccurate for both `Comments` tab and SMS channels
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Tab-aware copy (mentioning post comments on Comments tab and SMS on Messages tab). Actual: Both tabs show Facebook/Instagram/WhatsApp Messages-only text.

![QA-202 — 01-inbox-1440.png](../images/m7/01-inbox-1440.png)

### QA-203 — Public `PhoneCallPage` missing-token screen is flush-left at top edge
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Center error vertically and horizontally like `TestPhonePage`. Actual: Renders flush-left at top edge with no padding.

![QA-203 — 21-public-call-notoken.png](../images/m7/21-public-call-notoken.png)

### QA-204 — Public phone call avatar initials include leading punctuation (`'[V'`)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Strip leading punctuation before taking initials (`'QV'`/`'VR'`). Actual: Renders `'[V'`.

![QA-204 — 16-public-phone-call-390.png](../images/m7/16-public-phone-call-390.png)

### QA-205 — Invalid `CallDrawer` displays raw uncapitalized backend error string
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Friendly capitalized `'Call not found'` error with icon/action. Actual: Displays plain lowercase `'call not found'`.

![QA-205 — 22-calls-invalid-drawer.png](../images/m7/22-calls-invalid-drawer.png)

### QA-206 — `CallsPage` subtitle and `CallDrawer` `'WHY IT CALLED'` heading mismatch test/incoming calls
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Clarify test calls vs CRM/Inbox and use neutral `'Reason'`/`'Purpose'` heading. Actual: Claims every call is in CRM/Inbox and shows `'WHY IT CALLED'` on incoming calls.

![QA-206 — 12-calls-1440.png](../images/m7/12-calls-1440.png)

### QA-207 — Channels empty state omits WhatsApp and `ConnectDialog` exposes raw backend env-var names
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Mention WhatsApp consistently, surface WhatsApp top-level, and hide raw env vars. Actual: Empty state omits WhatsApp; dialog shows `META_APP_ID`, `INSTAGRAM_APP_ID`, `FLOWVERSE_MASTER_KEY`.

![QA-207 — 08-connect-channel-dialog.png](../images/m7/08-connect-channel-dialog.png)

### QA-208 — `PlaceCallDialog` error styling is inconsistent with other Module 7 dialogs
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Standard rounded red alert banner matching other dialogs. Actual: Plain unboxed red text below textarea.

![QA-208 — 14-place-call-validation.png](../images/m7/14-place-call-validation.png)

### QA-209 — Collapsed `60px` icon-only sidebar on tablet/mobile has no expand toggle or drawer
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Mobile drawer toggle and tablet expand control to read labels & reclaim mobile width. Actual: Fixed `60px` icon rail remains permanently visible with zero toggle.

![QA-209 — 01-inbox-768.png](../images/m7/01-inbox-768.png)

### QA-210 — Hardcoded `FlowVerse` / `fv.*` branding across public Test Phone title, `phoneLink` storage key, `Channels`/`Connect`/`PhonePanel`/`Thread` UI copy, and messaging/voice backend errors & env configs (`BR-37`–`BR-44`)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: White-labeled titles, keys, notices, errors & config variables. Actual: Hardcodes `'FlowVerse test phone'`, `'fv.phoneLinkBase'`, ~17 UI copy strings, and messaging/voice Go strings & env vars.

![QA-210 — 06-channels-1440.png](../images/m7/06-channels-1440.png)

### QA-211 — No UI to initiate a new outbound SMS/message conversation from Inbox
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: `'New message'` compose flow for outbound SMS/WhatsApp conversations. Actual: Zero compose UI exists in `InboxPage`.

![QA-211 — 01-inbox-1440.png](../images/m7/01-inbox-1440.png)

### QA-212 — No file/image attachments, canned responses, WhatsApp templates, or internal notes in `Thread` composer
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Attachment upload, canned replies, WhatsApp templates, and internal notes. Actual: Plain textarea + Send button only.

![QA-212 — 01-inbox-1440.png](../images/m7/01-inbox-1440.png)

### QA-213 — No filter to hide Test calls, delete test/blocked call rows, or export call logs
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Exclude/include Test calls toggle, delete test/blocked rows, and CSV export. Actual: Only search/direction/status/agent filters exist.

![QA-213 — 12-calls-1440.png](../images/m7/12-calls-1440.png)

### QA-214 — No pagination / load-more UI for Inbox conversations, Comments, or older Thread messages
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Infinite scroll or `'Load older'` pagination consuming `total`/`more`. Actual: Truncates silently at `100` items.

![QA-214 — 01-inbox-1440.png](../images/m7/01-inbox-1440.png)

### QA-215 — No bulk actions in Inbox or search/filter controls in Comments tab
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Multi-select bulk assign/done/read and comment search/status filters. Actual: Comments only has a channel dropdown; no bulk Inbox actions.

![QA-215 — 01-inbox-1440.png](../images/m7/01-inbox-1440.png)

### QA-216 — No webhook delivery diagnostics viewer or Twilio number search/purchase flow in Channels
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Inspect recent `webhook_events` errors and search/buy Twilio numbers in-app. Actual: Sends users to Twilio Console with zero webhook health log UI.

![QA-216 — 06-channels-1440.png](../images/m7/06-channels-1440.png)

### Code / API Audit Findings (No UI Screenshot)

- **QA-198** (*Edge Case*, **Low**): Inbox conversations, comments, and thread messages silently cap at 100 items with no pagination controls
- **QA-201** (*Edge Case*, **Low**): Meta Graph API client passes access tokens in URL query strings instead of `Authorization: Bearer` headers

<!-- VISUAL_GALLERY_END -->
