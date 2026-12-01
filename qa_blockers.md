# FlowVerse QA Blockers Register (`BLK-01`–`BLK-12`)

**Targets:** `https://flowverse.itssaad.dev/` (production Community Edition, Workspace `Main`) · `https://desktop-6m2bco8.taila840c8.ts.net/` (local Docker Compose + Tailscale Funnel, Workspace `d2f94dd0-addb-4d75-9f0f-7dd7a34d5009`)  
**Scope:** All `14` QA tracks (Modules `1`–`11` + Track `12` DFY Niche Templates) — the `16` blocked scenario rows, plus the testing, environment and platform defects that stopped them from reaching a verdict.  
**Sources:** `qa_modules/01`–`12`, `scratch/dfy_templates/functional_e2e_verified.json`, `scratch/goal_qa/**`.  
**Last verified:** `2026-12-02T03:45+05:00`

---

## 1. Summary Scorecard

| Metric | Count |
|---|---|
| Blockers registered | **12** |
| Severity split | **4 High** (`BLK-01`, `BLK-02`, `BLK-10`, `BLK-12`) · **5 Medium** (`BLK-03`, `BLK-04`, `BLK-05`, `BLK-09`, `BLK-11`) · **3 Low** (`BLK-06`, `BLK-07`, `BLK-08`) |
| Blocked scenario rows across 14 tracks | **16** |
| Rows unblocked during QA | **3** (`M7-02`–`M7-04`, unlocked on local Docker via Meta App `1697222435342717`) |
| Rows still blocked | **13** |
| Blockers that need only credentials / accounts | **5** (`BLK-01`–`BLK-05`) |
| Blockers that need test-harness or environment work | **4** (`BLK-06`–`BLK-09`) |
| Blockers that need product code fixes | **3** (`BLK-10`–`BLK-12`) |

**Blocked scenario map (all 16 rows):**

| Track | Module | Blocked rows | Blocker(s) |
|---|---|---|---|
| 1 | Calendar & Public Booking | `M1-06`, `M1-10`, `M1-18` | `BLK-03`, `BLK-07` |
| 2 | Forms & Funnels | `M2-10` | `BLK-08` |
| 7 | Conversations, Channels & Voice Calls | `M7-02`, `M7-03`, `M7-04` — *all three later unlocked* | `BLK-04` |
| 9B | Built-in Templates Deep E2E | `M9E-04`, `M9E-10` | `BLK-01`, `BLK-05` |
| 9B-2 | Store Sync & Live AI Re-Tests | `M9B2-04` | `BLK-05` |
| 12 | DFY Niche Templates | `D-02`, `M-02`, `D-03`, `M-03`, `M-04`, `M-05` | `BLK-04`, `BLK-01`, `BLK-02` |
| **Total** | | **16** | |

> Track 12 counts `D-01b` / `M-01b` (SMS branches) **inside** the `D-01a` / `M-01a` rows, not as separate rows — their email / CRM / stage paths passed and their SMS leg shares `M-05`'s Twilio blocker (`BLK-02`). That keeps the Track 12 ledger at `23` scenarios (`17 PASS / 0 FAIL / 6 BLOCKED`).

---

## 2. Blocker Register

| ID | Category | Severity | Impacted Tracks & Scenarios | Status | Unblock Action | Owner |
|---|---|---|---|---|---|---|
| `BLK-01` | External Credentials & Channels | **High** | Tracks `9B`, `12` — `M9E-04` (`Content planner` AI draft), `D-03` (`dental-dm-concierge`), `M-03` (`aesthetic-dm-concierge`), `M-04` (`after-hours-voice-receptionist`) | **OPEN** — no workspace LLM credential | Bind a workspace LLM key to `$credential:llm` (OpenAI or OpenRouter), then re-run each agent's Test Chat / `Test run`. The three Track 12 agents are already structurally verified (trigger + Knowledge Base + `5/5` and `3/3` tools); only live completions are missing. | Workspace Admin |
| `BLK-02` | External Credentials & Channels | **High** | Tracks `12` — `M-05` (`post-call-sms-followup`), plus the SMS branches of `D-01b` / `M-01b`; Track `12` `M-04` live inbound/Studio calls | **OPEN** — no Twilio number | Connect a Twilio account + SMS/Voice number under `/conversations/channels`, then replay the call-ended and with-phone form payloads. Without it `send-sms` fails **cleanly** with `MESSAGING_INVALID` and no message leaves the platform — correct boundary behaviour, not a regression. | Workspace Admin |
| `BLK-03` | External Credentials & Channels | Medium | Track `1` — `M1-06` | **OPEN** — OAuth apps unconfigured | Set `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` and `MICROSOFT_CLIENT_ID` / `MICROSOFT_CLIENT_SECRET`, register the redirect URIs shown on `/calendar/connections`, then run the two-way sync test (create → edit → delete on both sides). Code path was audited sound with UX/branding caveats. | DevOps / Workspace Admin |
| `BLK-04` | External Credentials & Channels | Medium | Track `12` — `D-02` (`comment-to-dm-offer`), `M-02` (`ig-comment-to-dm-glow`); Track `7` — `M7-02`, `M7-03`, `M7-04` | **PARTIALLY UNBLOCKED** — `M7-02`–`M7-04` passed on local Docker (Meta App `1697222435342717`); `D-02` / `M-02` still open | Post a real comment on the connected Facebook Page / `@flowverse_qa_sandbox`, capture the live webhook `commentId`, and replay it. Synthetic IDs stop cleanly at `MESSAGING_NOT_FOUND` on the live Graph API (`M7-02`–`M7-04` proved the full path once real channels were connected). | QA + Workspace Admin |
| `BLK-05` | External Credentials & Channels | Medium | Tracks `9B`, `9B-2` — `M9E-10`, `M9B2-04` | **OPEN** — external storefront gates | `M9B2-04`: remove the Shopify dev-store password gate at `/password` so an abandoned checkout can be created. `M9E-10`: connect WhatsApp Cloud API + WooCommerce/Shopify credentials in the 9B workspace. Both need a real external account, not code changes. | Workspace Admin |
| `BLK-06` | Environment, Test-Data & Safety | Low | Track `12` SMTP verification (all email assertions) | **MITIGATED** — workaround used | `WORKER_ALLOW_PRIVATE_NETWORK=false` correctly blocks local Mailpit / localhost SMTP as an SSRF guard. `WORKAROUND USED`: a public Ethereal SMTP/IMAP sandbox carried all `27` messages (`17` initial + `10` re-verify, `allClean: true`). Only unblock if a private-network test relay is genuinely required — the guard itself is working as designed. | Platform Eng |
| `BLK-07` | Environment, Test-Data & Safety | Low | Track `1` — `M1-10`, `M1-18` | **OPEN** — single-host install | `M1-10`: add a second active host in the workspace so round-robin allocation and collective availability can be exercised. `M1-18`: run the simultaneous same-slot race probe from a load harness that can issue two concurrent `POST`s. Both are harness/data gaps; the round-robin host pick outside the DB lock is already flagged as a code caveat. | QA + Platform Eng |
| `BLK-08` | Environment, Test-Data & Safety | Low | Track `2` — `M2-10` | **ACCEPTED** — deliberate safety guard | Executable XSS probing was intentionally skipped on the live production site `flowverse.itssaad.dev`. Inert angle brackets, ampersands and quotes were used instead, and the payload was audited in code: hosted-form SSR/Shadow DOM escaping is safe; the real defects are the `redirectUrl` open redirect (`QA-038`) and CSV formula injection (`QA-040`). Re-run only on an isolated staging host if an executable probe is required. | QA Lead |
| `BLK-09` | Environment, Test-Data & Safety | Medium | Track `12` — post-fix verification method for all `23` rows | **OPEN** — process gap, not a defect | DFY post-fix verification updated the `9` edited workflows **live** and validated `POST /api/templates/preview -> 200, problems: []` on both patched JSON bundles, rather than re-uploading them into a blank workspace through the Chrome `/templates` file picker. Admin Setup (SMTP / Calendar / Forms / Knowledge Base) was likewise performed with authenticated API calls. Add one clean-workspace re-import pass + a full Admin UI click-through to close the residual "does it install from scratch through the UI?" question. | QA Lead |
| `BLK-10` | Platform Bugs Blocking E2E | **High** | Track `12` — template import/install (blocks any bundle carrying a reserved CRM key); relates to `QA-245`, `QA-348` | **OPEN** — product bug | Make `Bundle.Validate()` run the CRM reserved-key check before Preview returns. `POST /api/templates/preview` currently answers `200` with `problems: []`, then install crashes mid-flight with `400` and leaves partial objects. Root cause: `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/bundle.go:182` never calls `services/crm/internal/store/validate.go:39` (`reservedFields`). DFY bundles dodged it by renaming `title` → `planName` / `packageName`. | Backend Eng (Gateway + CRM) |
| `BLK-11` | Platform Bugs Blocking E2E | Medium | Track `12` — credential rotation on installed bundles; relates to `QA-266`, `QA-350` | **OPEN** — product bug | Make `POST /api/templates/installs/{id}/connect` rebind already-connected node credentials, or return a non-`200` signal. Today it answers `200` and silently no-ops. Root cause: `Flowgram-Core-GO-Services-Based-Engine/services/gateway/internal/templates/install.go:531` skips every workflow whose `Missing` no longer contains the slot, so `bind()` never re-runs. | Backend Eng (Gateway) |
| `BLK-12` | Platform Bugs Blocking E2E | **High** | Track `10` local Docker OTP (`QA-339`); Track `2` / `12` form field keys (`QA-351`) | **PARTIALLY MITIGATED** — `QA-351` worked around in templates; `QA-339` open | `QA-339`: with `FLOWVERSE_SMTP_HOST` empty and `AUTH_DEV_RETURN_OTP=true`, the UI hides `DEV_OTP_EVENT` in production builds while `AuthnAuthz` suppresses stdout OTP logs — sign-in deadlocks. Fix by logging the OTP to stdout whenever SMTP is off. `QA-351`: forms enforce `^[a-z][a-z0-9_]{0,59}$` (`services/sites/src/api/formsrepo.ts:12`) while CRM custom fields and templates use camelCase, so `form-trigger` mappings drop silently. Mitigated in the DFY bundles with `default(item.fields.treatment_interest, item.fields.treatmentInterest)`; the engine/UI should accept camelCase or surface an explicit mapping error. | Backend Eng (AuthnAuthz + Sites) |

---

## 3. Unblock Order (Critical Path)

1. **`BLK-01` + `BLK-02` first.** One LLM key and one Twilio number convert `5` blocked Track 12 / 9B rows into pass/fail verdicts and complete the two DFY bundles end-to-end.
2. **`BLK-10` + `BLK-11` before publishing any new template.** Both are silent-success paths: Preview says clean and Connect says `200`, so a customer hits the failure, not QA.
3. **`BLK-04` next.** A single real comment on each connected channel closes `D-02` / `M-02` and re-proves the already-unlocked Track 7 path.
4. **`BLK-03` + `BLK-07` together.** Both are workspace-provisioning tasks (OAuth apps, second host) that unlock three Track 1 rows in one pass.
5. **`BLK-09` last.** The clean-workspace re-import is a confidence pass; it cannot change a verdict until the rows above are unblocked.

---

## 4. Owner Key

| Owner | Responsibility |
|---|---|
| Workspace Admin | Credentials, connected channels, OAuth app registration, storefront access |
| QA Lead | Safety decisions, harness scope, clean-workspace re-import acceptance |
| QA | Multi-host and concurrency probes, live comment replay |
| Backend Eng (Gateway + CRM) | `bundle.go`, `install.go`, `store/validate.go` |
| Backend Eng (AuthnAuthz + Sites) | OTP delivery path, form field-key schema |
| DevOps | Environment variables and provider app configuration |
| Platform Eng | Worker network policy, load harness |
