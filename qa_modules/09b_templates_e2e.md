# Module 9B — Built-in Templates Deep E2E QA (All 4 Templates & 22 Workflows/Agents)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Act as the test sub-agent for this task. Act as the Real-UI browser ... (`codex/gpt-6.2-sol`, `medium`)  
**Visual Pixel & Code Audit — Reviewer 1:** Act as the review sub-agent for this task. Perform a comprehensive, ... (`antigravity/gemini-4-neon`, `medium`)  
**Visual Pixel & Code Audit — Reviewer 2:** Module 9B Step B (gpt-6.2-sol High) — Visual Pixel & Code Audit (Buil... (`codex/gpt-6.2-sol`, `high`)  
**Summary Counts:** **12 Scenarios** (`6 PASS`, `4 FAIL`, `2 BLOCKED`) · **22 Built-in Workflows/Agents Audited** · **36 Screenshots Audited by Both Models** · **31 New Deduplicated Findings** (`12 Bug`, `8 Edge Case`, `6 UI/UX`, `5 Missing Feature` — `8 High`, `17 Med`, `5 Low`, `1 Nit`) · **1 New Branding Entry (`BR-53`)** · **16 Cross-Referenced Existing Findings**

---

## 1. Header & Coverage Scope

- **Installed Built-in Systems Exercised (`22` Total Workflows/Agents):**
  - `Appointments & reminders` (`6` workflows: `confirm`, `remind-day`, `remind-hour`, `moved`, `cancelled`, `follow-up`).
  - `Content planner` (`1` workflow: `draft-posts`).
  - `E-commerce store` (`6` workflows + `3` AI agents: `shopify-orders`, `woo-orders`, `cart-detector`, `custom-orders`, `custom-carts`, `custom-cart-check`, `support-agent`, `cart-agent`, `post-purchase-agent`, plus `4` CRM objects & `2` pipelines).
  - `Social DM & Comments` (`4` workflows + `2` AI agents: `dm-assistant`, `comment-to-dm`, `story-thanks`, `human-button`, `follow-up`, `moderation`).
- **Dual-Model Independent Review Synthesis:** Both `gemini-4-neon` (`medium`) and `gpt-6.2-sol` (`high`) independently inspected all **36** screenshots and traced every worker/gateway/UI path. Both converged on the top structural blockers (`QA-268`–`QA-277`, `QA-284`–`QA-286`, `QA-288`–`QA-289`); `gpt-6.2-sol` (`high`) uniquely surfaced `6` deep concurrency/state-machine edge cases (`QA-278`–`QA-283`, `QA-287`) plus `QA-297`–`QA-298`, while `gemini-4-neon` (`medium`) uniquely flagged `3` visual/UI gaps (`QA-290`–`QA-292`), `BR-53`, and `QA-294`–`QA-296`. All overlapping findings from Modules 1–9 (`16` IDs) were strictly deduplicated into the Cross-Reference table below.

---

## 2. Complete 12-Scenario Real-UI Execution Log (`M9E-01`–`M9E-12`)

| # | Template / Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M9E-01 | `Appointments` | Checklist (`6/6` Running, SMTP `Connected`) & execution history for all 6 workflows | **PASS** | All `6` Booking workflows listed and historical calendar-triggered executions confirmed for `5` (`follow-up` first tested in `M9E-02`); cross-referenced `QA-257`, `QA-261`, `QA-266`, `BR-05`. | [01-appointments-checklist.png](../images/m9b/01-appointments-checklist.png) |
| M9E-02 | `Appointments` | Live Test runs (`remind-day`, `remind-hour`, `follow-up`) -> QA Gmail verification + audit all 6 | **FAIL** | All 3 test emails arrived cleanly in our QA Gmail inbox (`sent: true`), **but** all 3 emails re-confirmed raw JSON `hostNames` (`QA-004`), and `Booking: confirmation` flashed raw `'smtp credential'` / blank `'Choose a credential…'` while checklist showed `Running` (`QA-268`). Blank `Where:` edge case logged (`QA-286`). | [02-appointments-testrun-remind-day.png](../images/m9b/02-appointments-testrun-remind-day.png), [03-appointments-testrun-followup.png](../images/m9b/03-appointments-testrun-followup.png), [04-appointments-gmail-received.png](../images/m9b/04-appointments-gmail-received.png) |
| M9E-03 | `Content planner` | Checklist (`1/1` Running, `my-openrouter-key`), history & graph audit | **FAIL** | Historical Nov 26 run re-confirmed `gpt-image-1` `400` (`QA-217`), code audit exposed `content-create-draft` discarding paid AI text on image failure (`QA-269`), and workflow auto-activated (`activate: true`) with hardcoded bakery prompt (`QA-275`). | [05-content-planner-checklist.png](../images/m9b/05-content-planner-checklist.png), [06-content-planner-workflow.png](../images/m9b/06-content-planner-workflow.png) |
| M9E-04 | `Content planner` | Live `Test run` (`schedule-trigger` -> `ai-agent` -> `content-create-draft` -> `/content`) | **BLOCKED** | `schedule-trigger` succeeded, then `Write the post` failed immediately with `LLM_AUTH: OpenAI-compatible API refused the API key (401): API key expired.`; `Put it on the planner` skipped (`0` drafts created). Logged expired-key & channel-check gaps (`QA-287`, `QA-294`, `QA-298`). | [07-content-planner-testrun-result.png](../images/m9b/07-content-planner-testrun-result.png), [08-content-planner-posts-after.png](../images/m9b/08-content-planner-posts-after.png), [08a-content-planner-after.png](../images/m9b/08a-content-planner-after.png) |
| M9E-05 | `E-commerce` | Checklist (`3/9` Running, `2/5` Connected), 4 CRM objects, 2 pipelines & execution history | **PASS** | Verified all `9` workflows/agents, Customer/Order/Cart/Ticket objects, `Order lifecycle` & `Support` pipelines, and green 15-min `mark abandoned carts` runs; cross-referenced `QA-122`, `QA-125`, `QA-261`, `QA-266`. | [09-ecommerce-executions-history.png](../images/m9b/09-ecommerce-executions-history.png), [09a-ecommerce-checklist.png](../images/m9b/09a-ecommerce-checklist.png), [09b-ecommerce-order-lifecycle.png](../images/m9b/09b-ecommerce-order-lifecycle.png), [09c-ecommerce-support-pipeline.png](../images/m9b/09c-ecommerce-support-pipeline.png) |
| M9E-06 | `E-commerce` | Live HMAC security probes on Cart & Order webhooks (`POST` no-sig / bad-sig, `GET`) | **PASS** | Both live endpoints returned `401` (`missing`/`invalid` `X-Signature-256`) and `405` on `GET` with zero CRM contamination (unwired CRM validation failure path logged under `QA-273`). | Verified in `ui_findings.json` (`M9E-06`) & [09a-ecommerce-checklist.png](../images/m9b/09a-ecommerce-checklist.png) |
| M9E-07 | `E-commerce` | `Custom store: receive carts` Test run + replay idempotency & CRM `/crm/cart` check | **PASS** | Created `qa_m9e2e_cart_001` (`5490 PKR`, `Open`), replay updated same record to `5990 PKR` with `created: false` (`Mark open` skipped cleanly, `0` duplicates). Noted empty Phone consent (`QA-113`) & optional-key risk (`QA-282`). | [10-ecommerce-cart-testrun.png](../images/m9b/10-ecommerce-cart-testrun.png), [11-ecommerce-crm-cart-open.png](../images/m9b/11-ecommerce-crm-cart-open.png) |
| M9E-08 | `E-commerce` | `Custom store: mark abandoned carts` sweep transitioning stale `Open` cart -> `Abandoned` | **PASS** | `stale` query matched `qa_m9e2e_cart_001` (`startedAt > 1h`) and `Mark abandoned` updated CRM status to `Abandoned` (`limit: 100` cap logged in `QA-285`). | [12-ecommerce-abandon-testrun.png](../images/m9b/12-ecommerce-abandon-testrun.png), [13-ecommerce-crm-cart-abandoned.png](../images/m9b/13-ecommerce-crm-cart-abandoned.png) |
| M9E-09 | `E-commerce` | `Custom store: receive orders` 7-node chain, Customer link, Cart recovery & replay | **FAIL** | All 7 nodes succeeded, linked `[QA-M9E2E] Ada Khan`, transitioned `qa_m9e2e_cart_001` (`Abandoned -> Recovered`), and idempotently updated `QA-9001` fulfillment, **but** `QA-9001` stayed in pipeline stage `'New'` even when `paid`/`fulfilled` (`QA-272`), `items` array was discarded (`QA-284`), and Kanban `'Paid'` header mixed currencies (`QA-292`). | [14-ecommerce-order-testrun.png](../images/m9b/14-ecommerce-order-testrun.png), [15-ecommerce-crm-order-customer.png](../images/m9b/15-ecommerce-crm-order-customer.png), [15a-ecommerce-crm-customer.png](../images/m9b/15a-ecommerce-crm-customer.png), [15b-ecommerce-order-board.png](../images/m9b/15b-ecommerce-order-board.png), [16-ecommerce-crm-cart-recovered.png](../images/m9b/16-ecommerce-crm-cart-recovered.png) |
| M9E-10 | `E-commerce` | Unconnected Shopify/WooCommerce sync graphs & `Support`/`Cart`/`Post-purchase` agents | **BLOCKED** | Store & WhatsApp credentials unconnected and Support agent live test blocked at `401 LLM_AUTH` expired key (`QA-288`, `QA-294`). Code audit surfaced page-1 truncation & cursor loss (`QA-274`), missing `placedAt` in Woo (`QA-278`), decoupled `mark_reminded` (`QA-283`), and WhatsApp template validation gaps (`QA-297`). | [17-ecommerce-shopify-woo-graph.png](../images/m9b/17-ecommerce-shopify-woo-graph.png), [17a-ecommerce-shopify-sync.png](../images/m9b/17a-ecommerce-shopify-sync.png), [17b-ecommerce-shopify-abandonment.png](../images/m9b/17b-ecommerce-shopify-abandonment.png), [18-ecommerce-support-agent-test.png](../images/m9b/18-ecommerce-support-agent-test.png), [19-ecommerce-cart-postpurchase-agents.png](../images/m9b/19-ecommerce-cart-postpurchase-agents.png), [19a-ecommerce-abandoned-cart-agent.png](../images/m9b/19a-ecommerce-abandoned-cart-agent.png) |
| M9E-11 | `Social DM` | Checklist (`6/6` Running), `Follow up once`, synthetic trigger flows & DM/Moderation agents | **FAIL** | `Follow up once` skipped cleanly (`0` candidates), DM/Moderation Agent tests stopped at `401 LLM_AUTH` (`QA-288`), and `Talk to a person` confirmed `Tell them` failure skips `Hand off` (`QA-270`). Audit surfaced public-before-DM (`QA-271`), `'how much'` moderation race (`QA-276`), follow-up dedup/limit/batch bugs (`QA-277`, `QA-279`, `QA-280`), literal `'(write your offer here)'` (`QA-275`), and mid-word toolbar truncation (`QA-289`). | [20-social-checklist.png](../images/m9b/20-social-checklist.png), [21-social-followup-testrun.png](../images/m9b/21-social-followup-testrun.png), [22-social-dm-agent-test.png](../images/m9b/22-social-dm-agent-test.png), [23-social-moderation-agent-test.png](../images/m9b/23-social-moderation-agent-test.png), [23a-social-moderation-price-test.png](../images/m9b/23a-social-moderation-price-test.png), [24-social-workflows-testrun.png](../images/m9b/24-social-workflows-testrun.png), [24a-social-story-testrun.png](../images/m9b/24a-social-story-testrun.png), [24b-social-handoff-testrun.png](../images/m9b/24b-social-handoff-testrun.png) |
| M9E-12 | Hygiene & Telemetry | Browser HTTP/console/exception check, fixture retention, zero external spam & tab close | **PASS** | `0` browser HTTP/console/exception errors, `0` native dialogs, `0` stranger emails, `0` real WhatsApp/Meta messages, `0` reinstalled templates, QA tab closed (`tabClosed: true`, `qaTabsRemaining: []`), all `3` Git repos clean. | Verified in `ui_findings.json` & repo checks |

---

## 3. Functional Bugs & Edge Cases (`QA-268`–`QA-287`)

| ID | Category | Severity | Source | Title | Repro Steps | Expected vs Actual | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-268 | Bug | **High** | Both | `CredentialPicker` flashes empty `'Choose a credential…'` & raw type key while loading and hides deleted-credential warnings | `M9E-01`–`02`: Open `Booking: confirmation` in Builder after checklist showed `6/6 Running`. | **Expected:** Loading state + deleted-key alert even if `list.length===0`.<br>**Actual:** Flashed `'smtp credential'` / blank `'Choose a credential…'`. | `CredentialPicker.tsx:34-58,68-81,92`; `install.go:468-480,504-513`; `credentials.go:128-136` | [01-appointments-checklist.png](../images/m9b/01-appointments-checklist.png) |
| QA-269 | Bug | **High** | Both | `content-create-draft` runs `GenerateImage` before `CreatePost` and aborts on image error, discarding paid AI copy | `M9E-03`–`04`: Trigger `Draft a post three times a week` when image API rejects (`400 gpt-image-1`). | **Expected:** Save AI-generated caption as Draft with image retry/note.<br>**Actual:** Aborts workflow before `CreatePost`, losing paid LLM copy. | `services/worker/internal/native/content.go:200-205,224-231,240-249`; `content-planner.json:75-81` | [07-content-planner-testrun-result.png](../images/m9b/07-content-planner-testrun-result.png), [08-content-planner-posts-after.png](../images/m9b/08-content-planner-posts-after.png) |
| QA-270 | Bug | **High** | Both | Social `'Talk to a person'` wires `meta-send-message` before `conversation-handoff`, skipping bot pause on send failure | `M9E-11`: Run `Talk to a person` when `Tell them` fails (`MESSAGING_INVALID`). | **Expected:** Pause bot & notify team regardless of ack delivery.<br>**Actual:** `Hand off` skipped (`0` inputs), leaving bot active. | `social.json:249-278`; `services/worker/internal/native/messaging.go:154-164,225-239` | [24b-social-handoff-testrun.png](../images/m9b/24b-social-handoff-testrun.png) |
| QA-271 | Bug | **High** | Both | Social `'Comment keyword: reply and DM'` posts public `"We've sent you a message."` before attempting `meta-private-reply` | `M9E-11`: Audit `comment-to-dm` edge order vs Meta DM failures. | **Expected:** Attempt `meta-private-reply` first; post public reply only on DM success.<br>**Actual:** False public promise posted before DM is sent. | `social.json:170-197`; `messaging.go:183-205`; `conversations.go:439-454` | [24-social-workflows-testrun.png](../images/m9b/24-social-workflows-testrun.png) |
| QA-272 | Bug | **High** | Both | E-commerce order sync workflows hardcode stage `'New'` and `crm-upsert-record` never updates pipeline stage on updates | `M9E-09`–`10`: Create `paid` order `QA-9001`, then update `fulfillmentStatus` -> `fulfilled`. | **Expected:** Map payment/fulfillment status to `Paid`/`Fulfilled`/`Cancelled` stage.<br>**Actual:** `QA-9001` stayed in `'New'` across create and replay. | `ecommerce.json:305-333,420,505,675`; `services/worker/internal/native/crm.go:474-489` | [15-ecommerce-crm-order-customer.png](../images/m9b/15-ecommerce-crm-order-customer.png), [15b-ecommerce-order-board.png](../images/m9b/15b-ecommerce-order-board.png) |
| QA-273 | Bug | **High** | Both | Custom store webhooks can return HTTP `200` after rejected CRM writes due to unwired `failed` ports | `M9E-06`,`07`,`09`: Audit `crmUpsert` `failed` routing vs `custom-carts` & `custom-orders`. | **Expected:** Return HTTP `400`/`422` immediately when CRM rejects an order/cart payload.<br>**Actual:** Unwired `failed` ports trigger `respond='immediately'` / generic `200` ack. | `crm.go:425-433,475-503`; `ecommerce.json:744-769,864-877`; `hooks.go:287-291,306-309,338-354` | [09a-ecommerce-checklist.png](../images/m9b/09a-ecommerce-checklist.png), [14-ecommerce-order-testrun.png](../images/m9b/14-ecommerce-order-testrun.png) |
| QA-274 | Bug | **High** | Both | Shopify & WooCommerce sync workflows read only page 1 (`250`/`100`) and advance `previousAt` across failed runs | `M9E-10`: Audit `shopify-orders`, `woo-orders`, `cart-detector`, `declarative.go`, `scheduler.go`. | **Expected:** Paginate all pages and advance watermark only on success.<br>**Actual:** Single-page fetch truncates; `previousAt` advances even after failed runs. | `ecommerce.json:391-395,476-479,559-562`; `integrations.go:69-122`; `declarative.go:72-99`; `scheduler.go:119-138` | [17-ecommerce-shopify-woo-graph.png](../images/m9b/17-ecommerce-shopify-woo-graph.png), [17a-ecommerce-shopify-sync.png](../images/m9b/17a-ecommerce-shopify-sync.png), [17b-ecommerce-shopify-abandonment.png](../images/m9b/17b-ecommerce-shopify-abandonment.png) |
| QA-275 | Bug | **Medium** | Both | Built-in templates auto-activate live workflows containing sample bakery prompt and `"(write your offer here)"` DM | `M9E-03`,`11`: Connect AI key to Content planner / Social and check `Running` state. | **Expected:** Stay paused or collect real business copy before auto-activating.<br>**Actual:** Auto-publishes bakery prompt and literal `"(write your offer here)"` DM. | `content-planner.json:40,61`; `social.json:157,184`; `install.go:395-399,552-558` | [05-content-planner-checklist.png](../images/m9b/05-content-planner-checklist.png), [20-social-checklist.png](../images/m9b/20-social-checklist.png) |
| QA-276 | Bug | **Medium** | Both | Social `'Comment moderation'` omits `'how much'` from skip list and relies on LLM prompt instead of trigger exclusion | `M9E-11`: Compare `comment-to-dm` keywords vs `moderation` trigger/instructions. | **Expected:** Deterministic trigger exclusion including `'how much'`.<br>**Actual:** Both workflows fire on `'how much'` and keyword comments invoke redundant LLM calls. | `social.json:165,344-361`; `messagingtrigger.go:95-122,149-184` | [23a-social-moderation-price-test.png](../images/m9b/23a-social-moderation-price-test.png) |
| QA-277 | Bug | **Medium** | Both | Social `'Follow up once'` lacks sent-followup dedup and caps at `limit: 50` including `botPaused` chats | `M9E-11`: Audit `follow-up` query in `social.json`, `messaging.go`, `store/conversations.go`. | **Expected:** Deduplicate sent follow-ups, skip `botPaused` chats, and drain all eligible chats.<br>**Actual:** Overlapping runs can double-send; `>50` backlog ages past `21h` permanently. | `social.json:281-334`; `messaging.go:269-298`; `store/conversations.go:237-262,392-398` | [21-social-followup-testrun.png](../images/m9b/21-social-followup-testrun.png) |
| QA-278 | Bug | **Medium** | Sol High | WooCommerce order sync omits `placedAt` needed by `Post-purchase agent` to skip orders `>2 days` old | `M9E-10`: Compare `woo-orders` vs `shopify-orders` fields & `post-purchase-agent`. | **Expected:** Map WooCommerce creation date to `placedAt`.<br>**Actual:** `placedAt` is omitted in `woo-orders`, rendering blank in agent prompt. | `ecommerce.json:499-517` vs `:431-433,1189-1190`; `pkg/expr/expr.go:258-294` | [17-ecommerce-shopify-woo-graph.png](../images/m9b/17-ecommerce-shopify-woo-graph.png), [19-ecommerce-cart-postpurchase-agents.png](../images/m9b/19-ecommerce-cart-postpurchase-agents.png) |
| QA-279 | Bug | **Medium** | Sol High | Two `'Follow up once'` quick replies (`"Yes, please"`, `"No, thanks"`) have no built-in trigger handler | `M9E-11`: Audit `quickReplies` in `social.json` vs `inbound.go` & `messagingtrigger.go`. | **Expected:** Route quick-reply taps cleanly.<br>**Actual:** `quick_reply` is excluded from `when='text'` and only `HUMAN` payload exists. | `social.json:44-49,239-247,316-320`; `inbound.go:231-233,465-473`; `messagingtrigger.go:189-206` | [21-social-followup-testrun.png](../images/m9b/21-social-followup-testrun.png) |
| QA-280 | Edge Case | **Medium** | Sol High | One unsupported conversation (e.g., SMS) or send failure stops the entire `'Follow up once'` batch | `M9E-11`: Audit `conversation-find` channel filter + `meta-send-message` batch error loop. | **Expected:** Filter to supported channels and isolate per-item send errors.<br>**Actual:** Blank channel includes SMS (which rejects quickReplies) and aborts batch on first error. | `social.json:300-320`; `messaging.go:60-79,154-160,269-279`; `conversations.go:253-255` | [21-social-followup-testrun.png](../images/m9b/21-social-followup-testrun.png) |
| QA-281 | Edge Case | **Medium** | Sol High | Out-of-order custom-store cart arriving after its order creates an `Open` cart that ages into `Abandoned` | `M9E-07`–`09`: Send order first, then delayed cart webhook with same `cartId`. | **Expected:** Reconcile against existing orders referencing `cartId`.<br>**Actual:** Late cart starts `Open` and later transitions `Abandoned` -> erroneous reminder. | `ecommerce.json:713-769,819-876,909-943`; `crm.go:307-319` | [11-ecommerce-crm-cart-open.png](../images/m9b/11-ecommerce-crm-cart-open.png), [16-ecommerce-crm-cart-recovered.png](../images/m9b/16-ecommerce-crm-cart-recovered.png) |
| QA-282 | Edge Case | **Medium** | Sol High | E-commerce order, cart & customer deduplication breaks when optional match keys are empty | `M9E-07`,`09`: Replay payloads missing `email` or `externalId`. | **Expected:** Enforce required external identifiers or reject keyless events.<br>**Actual:** Optional schema keys + empty-key skip in `crmUpsert` append duplicate records. | `ecommerce.json:69-90,117-127,658-678,824-833`; `crm.go:445-452,464-501` | [15-ecommerce-crm-order-customer.png](../images/m9b/15-ecommerce-crm-order-customer.png), [15a-ecommerce-crm-customer.png](../images/m9b/15a-ecommerce-crm-customer.png) |
| QA-283 | Edge Case | **Medium** | Sol High | Abandoned cart agent's `mark_reminded` tool is decoupled from `send_reminder` WhatsApp delivery success | `M9E-10`: Audit `cart-agent` tool declarations & `agent.go` loop. | **Expected:** Update status to `Reminded` only after confirmed delivery.<br>**Actual:** LLM can call `mark_reminded` even if `send_reminder` failed or was simulated. | `ecommerce.json:1085,1091-1138`; `agent.go:325-345,374-395`; `agent_run.go:575-591` | [19a-ecommerce-abandoned-cart-agent.png](../images/m9b/19a-ecommerce-abandoned-cart-agent.png) |
| QA-284 | Edge Case | **Medium** | Both | Custom store `'receive orders'` sample payload includes line items (`items`) completely discarded by CRM schema & mapping | `M9E-05`,`09`: Inspect Order `QA-9001` after submitting sample `items` array. | **Expected:** Persist SKU/product/quantity/price on Order.<br>**Actual:** `items` dropped between hook input and CRM record. | `ecommerce.json:109-187,676-689,787-794` | [09b-ecommerce-order-lifecycle.png](../images/m9b/09b-ecommerce-order-lifecycle.png), [15-ecommerce-crm-order-customer.png](../images/m9b/15-ecommerce-crm-order-customer.png) |
| QA-285 | Edge Case | **Medium** | Both | Custom store `'mark abandoned carts'` caps `crm-find-records` at `limit: 100` per 15-minute run without pagination | `M9E-08`: Audit `custom-cart-check` & `crm-find-records` execution. | **Expected:** Drain all stale carts >1h old cleanly.<br>**Actual:** Single page capped at `100` carts per 15m tick. | `ecommerce.json:899-943`; `crm.go:292-319,329-374` | [09-ecommerce-executions-history.png](../images/m9b/09-ecommerce-executions-history.png), [12-ecommerce-abandon-testrun.png](../images/m9b/12-ecommerce-abandon-testrun.png) |
| QA-286 | Edge Case | **Low** | Both | Appointments emails render blank `'Where:'` on no-location bookings; `Post-purchase agent` lacks empty-phone guard | `M9E-02`,`10`: Audit `appointments.json` bodies & `post-purchase-agent`. | **Expected:** Omit blank `Where:` line and skip WhatsApp send when phone empty.<br>**Actual:** Emits bare `'Where:'` line; phoneless orders invoke WhatsApp tool blindly. | `appointments.json:60,97,134,170,206,243`; `booking.go:444-453`; `ecommerce.json:1189,1200` | [04-appointments-gmail-received.png](../images/m9b/04-appointments-gmail-received.png), [19-ecommerce-cart-postpurchase-agents.png](../images/m9b/19-ecommerce-cart-postpurchase-agents.png) |
| QA-287 | Edge Case | **Low** | Sol High | Content Planner `ai-agent` accepts valid JSON with wrong schema shape, deferring failure to `content-create-draft` | `M9E-04`: Audit `agent.go` JSON output parsing vs `content.go`. | **Expected:** Validate required keys at `Write the post`.<br>**Actual:** Unmarshals into `any`; fails downstream with `'write the caption'`. | `agent.go:289-304`; `content.go:212-215`; `content-planner.json:63,75-79` | — |

---

## 4. Pixel-Level UI/UX Polish Audit & Cross-Referenced Existing Findings (`QA-288`–`QA-293`)

### New UI/UX Polish Findings (`QA-288`–`QA-293`)
| ID | Severity | Source | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|
| QA-288 | **Medium** | Both | Raw internal error codes (`LLM_AUTH`, `MESSAGING_INVALID`) exposed in Agent Studio and Workflow Builder without credential name or fix link | `M9E-04`,`10`,`11`: Support agent, Social DM, Comment moderation, Story mention. | `AgentRun.tsx:53`; `TestChat.tsx:115-126,310-313`; `NodePanel.tsx:717`; `llm.go:74` | [18-ecommerce-support-agent-test.png](../images/m9b/18-ecommerce-support-agent-test.png), [22-social-dm-agent-test.png](../images/m9b/22-social-dm-agent-test.png), [23-social-moderation-agent-test.png](../images/m9b/23-social-moderation-agent-test.png), [24a-social-story-testrun.png](../images/m9b/24a-social-story-testrun.png) |
| QA-289 | **Medium** | Both | Workflow Builder top-bar failure pill clips long error messages mid-word without ellipsis (`'...write to the cha'`) | `M9E-11`: `Story mention` & `Talk to a person` Test run error pill. | `FlowgramIO-UI/src/features/workflow-builder/canvas/BuilderView.tsx:347-351` | [24a-social-story-testrun.png](../images/m9b/24a-social-story-testrun.png), [24b-social-handoff-testrun.png](../images/m9b/24b-social-handoff-testrun.png) |
| QA-290 | **Low** | Neon | Workflow Builder `'Fields *'` JSON expression chip preview wraps awkwardly and clips at bottom in Shopify/WooCommerce nodes | `M9E-10`: Order CRM upsert node inspector. | `FlowgramIO-UI` `NodePanel` JSON expression preview | [17-ecommerce-shopify-woo-graph.png](../images/m9b/17-ecommerce-shopify-woo-graph.png), [17a-ecommerce-shopify-sync.png](../images/m9b/17a-ecommerce-shopify-sync.png) |
| QA-291 | **Low** | Neon | Agent Studio `TestChat` uses hardcoded `'Hi, can I return a mug?'` placeholder across unrelated agents with cramped Instructions box | `M9E-10`–`11`: `Social DM assistant` & `Comment moderation` `/agents/:id`. | `FlowgramIO-UI/src/features/agents/components/TestChat.tsx:224` & `Instructions` box | [18-ecommerce-support-agent-test.png](../images/m9b/18-ecommerce-support-agent-test.png), [22-social-dm-agent-test.png](../images/m9b/22-social-dm-agent-test.png), [23-social-moderation-agent-test.png](../images/m9b/23-social-moderation-agent-test.png) |
| QA-292 | **Nit** | Neon | Orders Kanban board `'Paid'` column mixes uncurrencied (`2,500`) and `PKR 15,000` amounts into `'PKR 17,500 total'` | `M9E-09`: `/crm/order` Kanban Board view. | `ObjectPage.tsx` column total aggregation | [15b-ecommerce-order-board.png](../images/m9b/15b-ecommerce-order-board.png) |
| QA-293 | **Low** | Neon | Hardcoded `flowverse.local` fallback `Message-ID` domain in outbound SMTP emails (`BR-53`) | `M9E-02`: `messageID()` in worker email native node. | `Flowgram-Core-GO-Services-Based-Engine/services/worker/internal/native/email.go:103` | [04-appointments-gmail-received.png](../images/m9b/04-appointments-gmail-received.png) |

### Cross-Referenced Existing Findings (Deduplicated)
| Existing ID | Re-Confirmed Scenarios | Verification Note |
|---|---|---|
| `QA-004` | `M9E-01`, `M9E-02` | Re-confirmed live in all 3 Gmail emails (`["[QA-TEST-001] Mateen Host"]`). |
| `QA-113` | `M9E-07`–`09` | Empty `Phone consent` card heading on Order & Abandoned cart records (`11`, `13`, `15`, `16`) vs populated Customer (`15a`). |
| `QA-122`, `QA-125` | `M9E-05` | British `'Colour'` label & truncated `'Link to rec'`/`customerNam` in CRM schema (`09b`, `09c`). |
| `QA-159` | `M9E-02`–`11` | `NodePanel` tab-bar scrollbar arrow artifact (`03`, `06`, `12`, `17`, `24a`). |
| `QA-207` | `M9E-11` | `No channels yet` prompt mentions Facebook/Instagram and omits WhatsApp. |
| `QA-217` | `M9E-03`, `M9E-04` | Historical Content Planner run failed `400 gpt-image-1` (Nov 26). |
| `QA-234` | `M9E-04` | Full-width stacked filter dropdowns on Content > Posts (`08`). |
| `QA-257`, `QA-261`, `QA-266` | `M9E-01`,`03`,`05`,`10`,`11` | Empty `In your CRM` cards, raw UUID checklist breadcrumbs, and static `Connected` cards with no credential swap UI. |
| `BR-05`, `BR-49`–`BR-52` | `M9E-01`–`11` | Existing template branding (`Outside FlowVerse`, `FLOWVERSE_WEBHOOK_SECRET`, `flowverse.template/v1`, `appointments.json:2,20`). |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-294`–`QA-298`)

| ID | Severity | Source | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|---|
| QA-294 | **High** | Neon | No credential health check or expired-key alert banner on template checklists and agents | Surface expired/invalid (`401`/`403`) credential warning badges on checklists/agents with one-click Test / Rotate key instead of staying green `'Connected'`. | `InstallPage.tsx` checklist readiness (`05`, `18`, `20`) |
| QA-295 | **Medium** | Neon | No dry-run / simulated external delivery toggle for Workflow Builder test runs | `'Simulate external sends'` toggle matching Agent Studio's `'Really send'` checkbox so flows can be dry-tested safely without live Meta/WhatsApp/SMTP calls. | Workflow Builder Test run vs `TestChat.tsx` (`24`, `24a`, `24b`) |
| QA-296 | **Medium** | Neon | No template setup customization inputs during install before auto-activating workflows | Prompt for business description, offer copy, and locale before auto-publishing templates. | `content-planner.json:61`; `social.json:184`; `install.go:395-399,552-558` |
| QA-297 | **Medium** | Sol High | No WhatsApp message-template approval validation or custom template mapping in E-commerce setup | Verify `en_US` templates (`support_update`, `cart_reminder`, `order_thanks`) and allow mapping custom approved templates. | `ecommerce.json:19,1022-1206`; `integrations.go:168-186`; `install.go:223-259` |
| QA-298 | **Medium** | Sol High | Template checklists cannot verify required external channels, showing `100%` progress with zero channels connected | Surface missing FB/IG/WhatsApp channels as actionable readiness gates alongside credential slots. | `social.json:18-21`; `content-planner.json:18-21`; `InstallPage.tsx:34-54` |

---

## 6. Hardcoded Branding Inventory (`BR-53`)

*(Existing template bundle & checklist branding `BR-05` and `BR-49`–`BR-52` were re-verified and are not duplicated here.)*

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-53 | Module 9B (Outbound SMTP Fallback `Message-ID` Domain) | `domain := "flowverse.local"` | `Flowgram-Core-GO-Services-Based-Engine/services/worker/internal/native/email.go:103` | [04-appointments-gmail-received.png](../images/m9b/04-appointments-gmail-received.png) |

---

## 7. Fixture Retention & Hygiene Verification

- **Retained QA Fixtures (per *"Don't remove QA things from now on."*):**
  - Customer: `[QA-M9E2E] Ada Khan` (`qa-m9e2e-ada@example.test`, `+923001234567`, Karachi)
  - Cart: `qa_m9e2e_cart_001` (`Open` -> `Abandoned` -> `Recovered`, `5990.00 PKR`)
  - Order: `QA-9001` (`qa_m9e2e_ord_001`, linked to Ada Khan, updated `fulfillmentStatus: "fulfilled"`)
- **Safety & Hygiene Confirmed:** `3` QA emails delivered solely to our own QA Gmail inbox (`0` stranger emails), `0` real WhatsApp or Meta messages sent, `0` built-in templates reinstalled, `0` browser HTTP/console/exception errors or native dialogs, dedicated Chrome QA tab closed (`tabClosed: true`, `qaTabsRemaining: []`), and `git status --short` completely clean across `FlowgramIO-UI`, `Flowgram-Core-GO-Services-Based-Engine`, and `PGNEXT-BFF-LAYER`.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **30 / 31** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-268 — CredentialPicker flashes empty 'Choose a credential…' and raw type key while loading, hiding missing-credential warnings and leaving checklists unable to verify credential health
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: CredentialPicker should display a loading state (or preserve bound credential ID/label) until credentials load, warn if a bound ID was deleted even when list.length === 0, and checklists should reflect credential readiness accurately. Actual: On 'Booking: confirmation' in M9E-02, CredentialPicker flashed raw 'smtp credential' with blank 'Choose a credential…' (value '') while checklist reported 6 of 6 Running; missing-credential warning is suppressed when filtered list is empty.

![QA-268 — 01-appointments-checklist.png](../images/m9b/01-appointments-checklist.png)

### QA-269 — content-create-draft runs GenerateImage before CreatePost and aborts on image error, permanently discarding paid AI-generated post copy
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Preserve the generated title/caption/instagramCaption as a text Draft (recording any image error/note for retry) instead of discarding upstream AI output. Actual: contentCreateDraft calls draw(ctx, in, prompt, 'square') before cc.CreatePost(...) and returns immediately on error, leaving zero draft saved in Content > Planner/Posts.

![QA-269 — 07-content-planner-testrun-result.png](../images/m9b/07-content-planner-testrun-result.png)
![QA-269 — 08-content-planner-posts-after.png](../images/m9b/08-content-planner-posts-after.png)
![QA-269 — 08a-content-planner-after.png](../images/m9b/08a-content-planner-after.png)

### QA-270 — Social 'Talk to a person' workflow wires meta-send-message before conversation-handoff, skipping pauseBot/handoff whenever acknowledgement fails
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Execute conversation-handoff first (or regardless of acknowledgement send outcome) so pauseBot=true and needsHuman=true are guaranteed when a customer asks for a human. Actual: 'Tell them' failed (MESSAGING_INVALID) and 'Hand off' was skipped with 0 inputs, leaving the bot unpaused and the team unnotified.

![QA-270 — 24b-social-handoff-testrun.png](../images/m9b/24b-social-handoff-testrun.png)

### QA-271 — Social 'Comment keyword: reply and DM' posts public "We've sent you a message." before attempting meta-private-reply
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Send meta-private-reply first and only publish the public confirmation comment after private DM delivery succeeds. Actual: comment-to-dm wires trigger -> public -> dm, posting a false public confirmation whenever private reply fails (7-day limit, privacy settings, or API error).

![QA-271 — 24-social-workflows-testrun.png](../images/m9b/24-social-workflows-testrun.png)

### QA-272 — E-commerce order sync workflows hardcode stage 'New' and crm-upsert-record never updates pipeline stage on order updates
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Map financialStatus/fulfillmentStatus to Order lifecycle pipeline stages ('Paid', 'Fulfilled', 'Cancelled') on both create and update. Actual: Paid order QA-9001 was placed in stage 'New' on both Detail and Board views, and remained in 'New' after fulfillmentStatus updated to 'fulfilled'.

![QA-272 — 15-ecommerce-crm-order-customer.png](../images/m9b/15-ecommerce-crm-order-customer.png)
![QA-272 — 15b-ecommerce-order-board.png](../images/m9b/15b-ecommerce-order-board.png)

### QA-273 — Custom store webhooks can return HTTP 200 after rejected CRM writes because crmUpsert routes errors to an unwired 'failed' port
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Wire CRM upsert 'failed' ports to respond-to-webhook returning HTTP 400/422 immediately and report cart persistence errors before acknowledging. Actual: crmUpsert exits cleanly to 'failed' with 0 items on 'main'; unwired 'failed' ports cause custom-carts (respond='immediately') and custom-orders (skipped reply fallback) to return HTTP 200 to the store.

![QA-273 — 09a-ecommerce-checklist.png](../images/m9b/09a-ecommerce-checklist.png)
![QA-273 — 14-ecommerce-order-testrun.png](../images/m9b/14-ecommerce-order-testrun.png)

### QA-274 — Shopify and WooCommerce sync workflows read only page 1 (250/100 limit) and advance previousAt across failed runs
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Paginate all API pages and persist a durable high-watermark cursor updated only after successful completion. Actual: RunDeclarative issues one HTTP call per item without pagination, and scheduler advances {{ trigger.previousAt }} regardless of previous execution failure, silently losing orders.

![QA-274 — 17-ecommerce-shopify-woo-graph.png](../images/m9b/17-ecommerce-shopify-woo-graph.png)
![QA-274 — 17a-ecommerce-shopify-sync.png](../images/m9b/17a-ecommerce-shopify-sync.png)
![QA-274 — 17b-ecommerce-shopify-abandonment.png](../images/m9b/17b-ecommerce-shopify-abandonment.png)

### QA-275 — Built-in templates auto-activate live workflows containing sample bakery prompt and '(write your offer here)' DM copy
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Keep templates paused or collect business/offer inputs before automatically running customer-facing DMs and scheduled drafts. Actual: Connecting an AI key auto-publishes bakery draft generation ('open every day from 7 to 7') and customer-facing DMs with literal '(write your offer here)'.

![QA-275 — 05-content-planner-checklist.png](../images/m9b/05-content-planner-checklist.png)
![QA-275 — 20-social-checklist.png](../images/m9b/20-social-checklist.png)

### QA-276 — Social 'Comment moderation' omits 'how much' from prompt skip list and relies on LLM filtering instead of trigger exclusion
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Exclude keyword triggers deterministically at the trigger level (including 'how much') so keyword comments never race with Comment moderation. Actual: comment-to-dm matches 'price, info, link, how much', whereas moderation triggers on all comments and asks the LLM to skip only 'price, info or link'—omitting 'how much' and risking double-replies or hiding.

![QA-276 — 23a-social-moderation-price-test.png](../images/m9b/23a-social-moderation-price-test.png)
![QA-276 — 24-social-workflows-testrun.png](../images/m9b/24-social-workflows-testrun.png)

### QA-277 — Social 'Follow up once' lacks sent-followup deduplication and caps at limit 50 including botPaused chats
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Track per-conversation follow-up state, exclude botPaused chats, and process all eligible conversations rather than losing excess chats past 21h. Actual: No followup_sent flag exists (overlapping runs within [20h,21h) resend), botPaused conversations are not excluded, and >50 eligible chats silently age past the 21h window.

![QA-277 — 21-social-followup-testrun.png](../images/m9b/21-social-followup-testrun.png)

### QA-278 — WooCommerce order sync omits placedAt timestamp needed by Post-purchase agent to skip old orders
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Map WooCommerce order creation date to placedAt so Post-purchase agent's 2-day cutoff functions consistently. Actual: woo-orders omits placedAt (unlike shopify-orders at :431-433), leaving placedAt blank in the agent prompt.

![QA-278 — 17-ecommerce-shopify-woo-graph.png](../images/m9b/17-ecommerce-shopify-woo-graph.png)
![QA-278 — 19-ecommerce-cart-postpurchase-agents.png](../images/m9b/19-ecommerce-cart-postpurchase-agents.png)

### QA-279 — Two 'Follow up once' quick replies ('Yes, please' and 'No, thanks') have no built-in trigger handler
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Handle all offered quick-reply payloads or restrict follow-up quick replies to handled triggers. Actual: inbound.go maps button taps to kind='quick_reply', which messagingtrigger excludes from when='text' and only routes to payload triggers; social.json only configures payload='HUMAN'.

![QA-279 — 21-social-followup-testrun.png](../images/m9b/21-social-followup-testrun.png)

### QA-280 — One unsupported conversation (e.g., SMS) or send failure can stop the entire 'Follow up once' batch
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Restrict follow-up lookup to quick-reply-capable channels and isolate per-item send failures so remaining conversations still execute. Actual: follow-up queries with blank channel (including SMS), SMS rejects quickReplies, and meta-send-message aborts the batch on the first non-skipped error.

![QA-280 — 21-social-followup-testrun.png](../images/m9b/21-social-followup-testrun.png)

### QA-281 — Out-of-order custom-store cart arriving after its order can create an Open cart that ages into Abandoned
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Check whether an order referencing cartId already exists before leaving a late cart webhook in Open state. Actual: If an order webhook arrives first, findCart finds nothing; a delayed cart webhook later creates an Open cart that ages into Abandoned and triggers a false reminder.

![QA-281 — 11-ecommerce-crm-cart-open.png](../images/m9b/11-ecommerce-crm-cart-open.png)
![QA-281 — 16-ecommerce-crm-cart-recovered.png](../images/m9b/16-ecommerce-crm-cart-recovered.png)

### QA-282 — E-commerce order, cart, and customer deduplication breaks when optional match keys are empty
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Require source external identifiers or reject payloads missing match keys instead of silently appending duplicate records. Actual: Customer primary field and custom order externalId are optional in schema, and crmUpsert skips lookup on empty match values, appending duplicates on replays.

![QA-282 — 15-ecommerce-crm-order-customer.png](../images/m9b/15-ecommerce-crm-order-customer.png)
![QA-282 — 15a-ecommerce-crm-customer.png](../images/m9b/15a-ecommerce-crm-customer.png)

### QA-283 — Abandoned cart agent's mark_reminded tool is decoupled from WhatsApp send_reminder success
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Transition cart status to Reminded only after a real send_reminder delivery succeeds. Actual: mark_reminded is a separate CRM update tool exposed alongside send_reminder, allowing an LLM turn to mark a cart Reminded after a failed or simulated send.

![QA-283 — 19a-ecommerce-abandoned-cart-agent.png](../images/m9b/19a-ecommerce-abandoned-cart-agent.png)

### QA-284 — Custom store 'receive orders' sample payload includes line items ('items') completely discarded by CRM schema and mapping
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Persist line items/order summary on the Order CRM record so fulfillment and AI Support/Post-purchase agents can inspect purchased items. Actual: items array is present in hook/sample input but discarded because ecommerce.json Order schema and crm-upsert-record mapping have no items field.

![QA-284 — 09b-ecommerce-order-lifecycle.png](../images/m9b/09b-ecommerce-order-lifecycle.png)
![QA-284 — 15-ecommerce-crm-order-customer.png](../images/m9b/15-ecommerce-crm-order-customer.png)

### QA-285 — Custom store 'mark abandoned carts' caps crm-find-records at limit 100 per 15-minute run without pagination
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Paginate/drain all stale Open carts >1h old across large batches rather than capping each 15m tick at 100 records. Actual: Sweep queries a single fixed page of limit: 100 without offset/total handling, growing a backlog when >100 carts abandon per 15m window.

![QA-285 — 09-ecommerce-executions-history.png](../images/m9b/09-ecommerce-executions-history.png)
![QA-285 — 12-ecommerce-abandon-testrun.png](../images/m9b/12-ecommerce-abandon-testrun.png)

### QA-286 — Appointments emails render blank 'Where:' on no-location bookings, and Post-purchase agent lacks empty-phone guard
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Conditionally omit 'Where:' when location is empty, and instruct Post-purchase agent to skip WhatsApp thank-you when phone is missing. Actual: No-location bookings emit bare 'Where:' lines in emails, and post-purchase-agent omits the missing-phone guard included in cart-agent.

![QA-286 — 04-appointments-gmail-received.png](../images/m9b/04-appointments-gmail-received.png)
![QA-286 — 19-ecommerce-cart-postpurchase-agents.png](../images/m9b/19-ecommerce-cart-postpurchase-agents.png)

### QA-288 — Raw internal error codes (LLM_AUTH, MESSAGING_INVALID) exposed in Agent Studio and Workflow Builder without credential name or fix link
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Display a plain-English error naming the bound credential (e.g. 'my-openrouter-key') with a direct link to rotate/update it in Credentials or Model settings. Actual: UI copies raw internal enum prefixes ('LLM_AUTH:', 'MESSAGING_INVALID') verbatim without naming the credential or linking to fix it.

![QA-288 — 18-ecommerce-support-agent-test.png](../images/m9b/18-ecommerce-support-agent-test.png)
![QA-288 — 22-social-dm-agent-test.png](../images/m9b/22-social-dm-agent-test.png)
![QA-288 — 23-social-moderation-agent-test.png](../images/m9b/23-social-moderation-agent-test.png)
![QA-288 — 24a-social-story-testrun.png](../images/m9b/24a-social-story-testrun.png)

### QA-289 — Workflow Builder top-bar failure pill clips long error messages mid-word without ellipsis
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Use clean text-overflow ellipsis with tooltip or expandable diagnostic popover in the toolbar error pill. Actual: Failure badge cuts off abruptly mid-word ('...they have to write to the cha') without ellipsis or way to view full text from toolbar.

![QA-289 — 24a-social-story-testrun.png](../images/m9b/24a-social-story-testrun.png)
![QA-289 — 24b-social-handoff-testrun.png](../images/m9b/24b-social-handoff-testrun.png)

### QA-290 — Workflow Builder 'Fields *' JSON expression chip preview wraps awkwardly and clips at bottom in Shopify/WooCommerce nodes
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Render nested JSON expression chips cleanly inline or in a non-clipped scrollable preview container. Actual: Awkward mid-quote line breaks and bottom-edge clipping appear below 'Fields *'.

![QA-290 — 17-ecommerce-shopify-woo-graph.png](../images/m9b/17-ecommerce-shopify-woo-graph.png)
![QA-290 — 17a-ecommerce-shopify-sync.png](../images/m9b/17a-ecommerce-shopify-sync.png)

### QA-291 — Agent Studio TestChat uses hardcoded 'Hi, can I return a mug?' placeholder across unrelated agents with a cramped Instructions box
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Show trigger/agent-appropriate test placeholders and an auto-sizing or taller Instructions textarea. Actual: Social DM assistant and Comment moderation both display 'Hi, can I return a mug?' while Instructions only shows ~3.5 lines.

![QA-291 — 18-ecommerce-support-agent-test.png](../images/m9b/18-ecommerce-support-agent-test.png)
![QA-291 — 22-social-dm-agent-test.png](../images/m9b/22-social-dm-agent-test.png)
![QA-291 — 23-social-moderation-agent-test.png](../images/m9b/23-social-moderation-agent-test.png)

### QA-292 — Orders Kanban board column header sums uncurrencied amounts with PKR currency ('PKR 17,500 total')
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Group column totals by currency or indicate uncurrencied records explicitly. Actual: 'Paid' column adds [QA-TEST-009] (2,500) + PKR 15,000 into 'PKR 17,500 total'.

![QA-292 — 15b-ecommerce-order-board.png](../images/m9b/15b-ecommerce-order-board.png)

### QA-293 — Hardcoded flowverse.local fallback Message-ID domain in outbound SMTP emails (BR-53)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Use a configurable/white-labeled fallback domain instead of hardcoded flowverse.local. Actual: When From lacks an '@' domain, messageID() defaults to 'flowverse.local'.

![QA-293 — 04-appointments-gmail-received.png](../images/m9b/04-appointments-gmail-received.png)

### QA-294 — No credential health check or expired-key alert banner on template checklists and agents
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Surface an expired/invalid credential warning badge on checklists and agents with one-click Test / Rotate key. Actual: All 4 installed checklists show green 'Connected' even while live runs fail 401 ('API key expired').

![QA-294 — 05-content-planner-checklist.png](../images/m9b/05-content-planner-checklist.png)
![QA-294 — 18-ecommerce-support-agent-test.png](../images/m9b/18-ecommerce-support-agent-test.png)
![QA-294 — 20-social-checklist.png](../images/m9b/20-social-checklist.png)

### QA-295 — No dry-run / simulated external delivery toggle for Workflow Builder test runs
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Provide a 'Simulate external sends' toggle in Workflow Builder Test run to validate logic without live Meta/WhatsApp/SMTP calls. Actual: Workflow Builder Test run always performs real external sends, causing dry tests to fail on synthetic IDs.

![QA-295 — 24-social-workflows-testrun.png](../images/m9b/24-social-workflows-testrun.png)
![QA-295 — 24a-social-story-testrun.png](../images/m9b/24a-social-story-testrun.png)
![QA-295 — 24b-social-handoff-testrun.png](../images/m9b/24b-social-handoff-testrun.png)

### QA-296 — No template setup customization inputs during install before auto-activating workflows
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Prompt for key setup variables (business description, offer text) during install or hold activation until customized. Actual: Setup relies on post-install prose warnings while workflows immediately go Running with bakery/placeholder copy.

![QA-296 — 05-content-planner-checklist.png](../images/m9b/05-content-planner-checklist.png)
![QA-296 — 20-social-checklist.png](../images/m9b/20-social-checklist.png)

### QA-297 — No WhatsApp message-template approval validation or custom template mapping during E-commerce setup
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Verify en_US WhatsApp template approval/variable shape before enabling agents and let operators map custom approved templates. Actual: Three en_US template names are hardcoded in tool configs with only setup prose validation.

![QA-297 — 09a-ecommerce-checklist.png](../images/m9b/09a-ecommerce-checklist.png)
![QA-297 — 19-ecommerce-cart-postpurchase-agents.png](../images/m9b/19-ecommerce-cart-postpurchase-agents.png)

### QA-298 — Template checklists cannot verify required external channels, showing 100% progress even with zero connected channels
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Surface missing Facebook/Instagram/WhatsApp channel prerequisites as actionable readiness checks in install progress. Actual: Checklists report 1 of 1 and 6 of 6 Running (full green bars) while Planner/Agents warn zero channels are connected.

![QA-298 — 05-content-planner-checklist.png](../images/m9b/05-content-planner-checklist.png)
![QA-298 — 20-social-checklist.png](../images/m9b/20-social-checklist.png)
![QA-298 — 22-social-dm-agent-test.png](../images/m9b/22-social-dm-agent-test.png)

### Code / API Audit Findings (No UI Screenshot)

- **QA-287** (*Edge Case*, **Low**): Content Planner ai-agent accepts valid JSON with wrong schema shape, deferring failure to content-create-draft

<!-- VISUAL_GALLERY_END -->
