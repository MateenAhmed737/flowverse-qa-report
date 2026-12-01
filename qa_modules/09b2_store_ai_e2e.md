# Module 9B-2 — Store Sync & Live AI Re-Tests (WooCommerce, Shopify & 5 Agents)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Module 9B-2 Step A — Shopify/WooCommerce Setup & Re-Test Blocked AI/S... (`codex/gpt-6.2-sol`, `medium`)  
**Follow-Up Execution (`M9B2-04B` & `M9B2-04C`):** Module 9B-2 Follow-Up (M9B2-04B) — Shopify Abandoned Checkout E2E (`codex/gpt-6.2-sol`, `medium`) · Module 10 Step A-2 — Authenticated Chrome CDP E2E QA (M10-01..M10-16)... (`codex/gpt-6.2-sol`, `medium`)  
**Visual Pixel & Code Audit — Reviewer 1:** Module 9B-2 Step B (gemini-4-neon Medium) — Visual Pixel & Code Audit... (`antigravity/gemini-4-neon`, `medium`)  
**Visual Pixel & Code Audit — Reviewer 2:** Module 9B-2 Step B (gpt-6.2-sol High) — Visual Pixel & Code Audit (St... (`codex/gpt-6.2-sol`, `high`)  
**Follow-Up Visual & Code Audit (`M9B2-04B/C`):** Module 10 + M9B2-04B/C Step B (gemini-4-neon Medium) — Single Visual ... (`antigravity/gemini-4-neon`, `medium`)  
**Summary Counts:** **12 Scenarios** (`3 PASS`, `8 FAIL`, `1 BLOCKED`) · **46 Screenshots Audited** · **19 New Deduplicated Findings** (`7 Bug`, `2 Edge Case`, `7 UI/UX`, `3 Missing Feature` — `4 High`, `10 Med`, `5 Low`, `0 Nit`) · **1 New Branding Entry (`BR-54`)** · **18 Cross-Referenced Existing Findings**

---

## 1. Header & Dual-Model Audit Synthesis

- **Scope Executed (`11` Scenarios `M9B2-01`–`M9B2-11`):**
  - Connected live external **WooCommerce (`mutethumb.s6-tastewp.com`)** and **Shopify Dev Store (`fernfield-goods.myshopify.com`)** credentials to FlowVerse's E-commerce store checklist (`/templates/installs/992543b0-5693-409d-92fb-8505c2c53091`).
  - Re-tested **all 3 previously blocked store sync workflows** (`WooCommerce: sync orders`, `Shopify: sync orders`, `Shopify: find abandoned carts`) and **Content Planner's `Plan with AI`** product import against real catalogs.
  - Re-tested **`Draft a post three times a week`** and **all 5 AI agents** (`Support agent`, `Abandoned cart agent`, `Post-purchase agent`, `Social DM assistant`, `Comment moderation`) live via the updated **OpenRouter** API key (`my-openrouter-key`) with **"Really send" UNCHECKED**.
- **Dual-Model Independent Review Synthesis:** Both `gemini-4-neon` (`medium`) and `gpt-6.2-sol` (`high`) converged on **identical final scenario verdicts (`3 PASS / 7 FAIL / 1 BLOCKED`)**, independently traced the exact same 8 core bugs/edge cases & 3 missing features (`QA-299`–`QA-306`, `QA-314`–`QA-316`), and caught complementary UI/UX & runtime details (`gpt-6.2-sol` high spotted `QA-307` simulated handoff badge omission & `QA-309` missing disclosure chevron, while `gemini-4-neon` medium caught `QA-308` muted dry-run copy, `QA-310` store image hint gap, `QA-311` Orders table email clipping at `1440px`, and `QA-312` TestChat top-bubble clipping under the sticky header). Both models independently verified that `"Failed"` in `shopifyPlan` was solely the static Planner Legend (`FlowgramIO-UI/src/features/content/pages/PlannerPage.tsx:246-250`) rather than a failed draft.

---

## 2. Complete 11-Scenario Real-UI Execution Log (`M9B2-01`–`M9B2-11`)

| # | Area | Scenario | Verdict | Observed Outcome & Notes | Proof (`m9b2/shots/`) |
|---|---|---|---|---|---|
| M9B2-01 | WooCommerce Setup | WooCommerce active, permalinks, `[QA-M9B2] Artisan Mug` + order `#15`, REST key & checklist `Running` | **PASS** | TasteWP WooCommerce `11.3.1` configured (`/%postname%/`), REST API `200`, `[QA-M9B2] Mute Thumb WooCommerce` connected (`4 of 9 running`), raw UUID breadcrumb (`QA-261`). | [01-woocommerce-active.png](../images/m9b2/01-woocommerce-active.png), [02-woocommerce-product.png](../images/m9b2/02-woocommerce-product.png), [04-woocommerce-checklist-running.png](../images/m9b2/04-woocommerce-checklist-running.png), [14-woocommerce-rest-key-list.png](../images/m9b2/14-woocommerce-rest-key-list.png) |
| M9B2-02 | WooCommerce Sync | `WooCommerce: sync orders` 4-node run, CRM Customer/Order link & replay idempotency | **PASS** | `woo-15` linked to `[QA-M9B2] Bilal Woo` (`0` replay duplicates); confirmed `QA-141` (stale invalid-JSON notice), `QA-272` (`New`), `QA-278` (blank `placedAt`), `QA-284` (dropped `line_items`), and new `QA-305` (`processing` copied into `Payment`, `Fulfilment` blank). | [05-woocommerce-test-run.png](../images/m9b2/05-woocommerce-test-run.png), [07-woo-crm-customer.png](../images/m9b2/07-woo-crm-customer.png), [22-woo-crm-order.png](../images/m9b2/22-woo-crm-order.png) |
| M9B2-03 | Shopify Setup | `Fernfield Goods` dev store, Protected Customer Data setup, order `#1001` & checklist `Running` | **PASS** | Human verification completed; Protected Customer Data enabled (`200` on orders/checkouts), `[QA-M9B2] Fernfield Artisan Mug` + order `#1001` verified, checklist `6 of 9 running`. Logged `QA-304` (sunset `2024-10`), `QA-314` (no 24h refresh), `QA-315` (undocumented scopes/403). | [03-shopify-dev-store.png](../images/m9b2/03-shopify-dev-store.png), [06-shopify-existing-app-scopes.png](../images/m9b2/06-shopify-existing-app-scopes.png), [08-shopify-user-verification.png](../images/m9b2/08-shopify-user-verification.png), [25-shopify-dev-customer-data.png](../images/m9b2/25-shopify-dev-customer-data.png), [26-shopify-checklist-running.png](../images/m9b2/26-shopify-checklist-running.png), [36-shopify-product-fixture.png](../images/m9b2/36-shopify-product-fixture.png) |
| M9B2-04 | Shopify Sync | `Shopify: sync orders` + `Shopify: find abandoned carts` against `/password` storefront | **BLOCKED** | Order sync (`placedAt` set, `created: false` replay) passed cleanly; abandoned-checkout query returned `0` rows because `/password` blocked creating a storefront checkout. Logged `QA-306` (`city`/fallback phone) & `QA-311` (table width). | [27-shopify-order-test-run.png](../images/m9b2/27-shopify-order-test-run.png), [28-shopify-order-replay.png](../images/m9b2/28-shopify-order-replay.png), [29-shopify-storefront-password.png](../images/m9b2/29-shopify-storefront-password.png), [30-shopify-abandoned-cart-test-run.png](../images/m9b2/30-shopify-abandoned-cart-test-run.png), [31-shopify-cart-crm.png](../images/m9b2/31-shopify-cart-crm.png), [32-shopify-crm-customer.png](../images/m9b2/32-shopify-crm-customer.png), [33-shopify-crm-order.png](../images/m9b2/33-shopify-crm-order.png) |
| M9B2-04B/C | Shopify Abandoned Checkout Follow-Up | Storefront password unlocked, checkout abandoned (`[QA-M9B2] Zara Cart`, `$26.00`), immediate (`04B`) + `3.5h` delayed (`04C`) `Shopify: find abandoned carts` runs & CRM Cart verification | **FAIL** | Storefront unlocked cleanly (`38`) and abandoned checkout reached Standard/Express shipping rates (`39`), **but** legacy REST `GET /checkouts.json` returned `200 []` both immediately (`04B`) and `3.5h` later (`04C`) with `Cart`/`New cart?`/`Mark abandoned` skipped and `/crm/cart` showing `0` matching rows (`QA-317`; replay remained blocked). | [38-shopify-storefront-unlocked.png](../images/m9b2/38-shopify-storefront-unlocked.png), [39-shopify-abandoned-checkout-form.png](../images/m9b2/39-shopify-abandoned-checkout-form.png), [40-shopify-abandoned-cart-success.png](../images/m9b2/40-shopify-abandoned-cart-success.png), [41-shopify-abandoned-cart-nodes.png](../images/m9b2/41-shopify-abandoned-cart-nodes.png), [42-shopify-crm-cart-abandoned.png](../images/m9b2/42-shopify-crm-cart-abandoned.png), [43-shopify-abandoned-cart-recheck.png](../images/m9b2/43-shopify-abandoned-cart-recheck.png) |
| M9B2-05 | Content Workflow | `Draft a post three times a week` live OpenRouter re-test | **FAIL** | OpenRouter (`my-openrouter-key`) succeeded in `2,871 ms` (`Meet Our Sourdough`), then `content-create-draft` failed `400: The model 'gpt-image-1' does not exist.` and discarded the draft (`QA-217`, `QA-269`). | [12-content-workflow-run.png](../images/m9b2/12-content-workflow-run.png) |
| M9B2-06 | `Plan with AI` | WooCommerce & Shopify product-backed text-only plans + Media photo import | **FAIL** | Created text drafts (`Feature Artisan Mug` & `Product Spotlight: Aroid Potting Mix`), **but** imported `0` product photos into `/content/media` due to exact-title lookup misses (`QA-303`) with no product selector/hints (`QA-310`, `QA-316`); `"Failed"` in UI text capture was static Planner Legend. | [13-plan-ai-woo-configuration.png](../images/m9b2/13-plan-ai-woo-configuration.png), [15-plan-ai-woo-created.png](../images/m9b2/15-plan-ai-woo-created.png), [16-plan-ai-media.png](../images/m9b2/16-plan-ai-media.png), [34-plan-ai-shopify-configuration.png](../images/m9b2/34-plan-ai-shopify-configuration.png), [35-plan-ai-shopify-created.png](../images/m9b2/35-plan-ai-shopify-created.png), [37-plan-ai-shopify-posts.png](../images/m9b2/37-plan-ai-shopify-posts.png) |
| M9B2-07 | Support Agent | `Support agent` Example-record vs real QA ticket dry run (`Really send` OFF) | **FAIL** | Grounded QA ticket found `QA-9001` & simulated WhatsApp, **but** default `'An example record'` queried `'example order number'`, failed `add_note`, and hallucinated success (`QA-302`), while grounded dry-run wrote a real CRM note (`QA-300`). | [17-support-agent.png](../images/m9b2/17-support-agent.png), [17-support-agent-grounded.png](../images/m9b2/17-support-agent-grounded.png) |
| M9B2-08 | Cart & Post-Purchase | `Abandoned cart agent` & `Post-purchase agent` dry runs (`Really send` OFF) | **FAIL** | Simulated sends mutated real CRM state (`qa_m9e2e_cart_001 -> Reminded`, `'Notified customer'` note on `woo-15`: `QA-300`, `QA-283`); no-phone order still attempted `send_thanks` (`QA-286`); `processing` misreported as pending payment (`QA-305`); datetime shifted `5h` (`QA-107`). | [18-cart-with-phone.png](../images/m9b2/18-cart-with-phone.png), [19-cart-without-phone.png](../images/m9b2/19-cart-without-phone.png), [20-post-purchase-woo.png](../images/m9b2/20-post-purchase-woo.png), [21-post-purchase-old.png](../images/m9b2/21-post-purchase-old.png), [23-cart-crm-reminded.png](../images/m9b2/23-cart-crm-reminded.png), [24-post-purchase-without-phone.png](../images/m9b2/24-post-purchase-without-phone.png) |
| M9B2-09 | Social DM Agent | `Social DM assistant` multi-turn disclosure, contact save & handoff dry run | **FAIL** | Disclosed automation & simulated handoff, **but** `save_contact_details` failed `4x` (missing `recordId`, `QA-301`), `reply` looped `4x` (`4` stacked bubbles) & `hand_off` `2x` (`QA-299`), simulated handoff lacked badge (`QA-307`), header clipped top bubble (`QA-312`). | [09-social-dm-first.png](../images/m9b2/09-social-dm-first.png), [10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png) |
| M9B2-10 | Moderation Agent | `Comment moderation` spam, `"price"`, and `"how much is this?"` dry runs | **FAIL** | Spam simulated `hide_comment` and `"price"` took `0` tool calls, **but** `"how much is this?"` triggered simulated `reply_publicly` — live-confirming `QA-276`; also confirmed `QA-184` & `QA-291`. | [11-moderation-1.png](../images/m9b2/11-moderation-1.png), [11-moderation-2.png](../images/m9b2/11-moderation-2.png), [11-moderation-3.png](../images/m9b2/11-moderation-3.png) |
| M9B2-11 | Hygiene & Security | Telemetry, zero real sends, repo cleanliness & TasteWP password rotation notice | **FAIL** | `0` real sends, `0` console errors, `0` FlowVerse page exceptions, all `3` Git repos clean, fixtures retained; marked FAIL due to `7` third-party page exceptions (TasteWP backup plugin / Shopify dev) and TasteWP banner exposing admin password in one earlier tool response (excluded from artifacts). | Verified in `ui_findings.json` & repo checks |

---

## 3. New Functional Bugs & Edge Cases (`QA-299`–`QA-306`, `QA-317`)

| ID | Category | Severity | Source | Title | Repro Steps | Expected vs Actual | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-299 | Bug | **High** | Both | Social DM assistant repeats `reply` (`4x`) & `hand_off` (`2x`) in one turn and renders `4` stacked duplicate bubbles | `M9B2-09`: Turn 1 email+phone message & Turn 2 human request (`Really send` OFF). | **Expected:** One reply/handoff max per turn; handoff stops loop; single bubble.<br>**Actual:** `4` stacked reply bubbles + `2` handoff calls. | `social.json:60-75,120-126`; `agent.go:247-258,317-348`; `agent_run.go:547-561,575-591`; `util.ts:11-20`; `TestChat.tsx:74-78,253,274-283` | [09-social-dm-first.png](../images/m9b2/09-social-dm-first.png), [10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png) |
| QA-300 | Bug | **High** | Both | Agent Studio dry-run (`Really send` OFF) executes live CRM writes, mutating real carts to `Reminded` and logging false `'Notified customer'` notes | `M9B2-07`–`08`: Run cart/post-purchase agent on real records (`Really send` OFF). | **Expected:** Simulate/isolate CRM writes during dry-run.<br>**Actual:** Moved real cart to `Reminded`; logged `'Notified customer'` on `woo-15`. | `agent_run.go:41-54,575-591`; `crm.go:190,250,475-489`; `TestChat.tsx:53-57,165-194` | [18-cart-with-phone.png](../images/m9b2/18-cart-with-phone.png), [20-post-purchase-woo.png](../images/m9b2/20-post-purchase-woo.png), [22-woo-crm-order.png](../images/m9b2/22-woo-crm-order.png), [23-cart-crm-reminded.png](../images/m9b2/23-cart-crm-reminded.png) |
| QA-301 | Bug | **Medium** | Both | Social DM `TestChat` sends no CRM `contact.recordId` (`meta-message-trigger` omits record picker), failing `save_contact_details` every turn | `M9B2-09`: Send email/phone in Social DM `TestChat`. | **Expected:** Provide synthetic writable contact fixture or simulate cleanly.<br>**Actual:** `save_contact_details` failed red every turn (`4x` across `2` turns). | `TestChat.tsx:56-57,80-92,153-163`; `social.json:91-96`; `crm.go:73-77,165-170` | [09-social-dm-first.png](../images/m9b2/09-social-dm-first.png), [10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png) |
| QA-302 | Bug | **High** | Both | `TestChat` default `'An example record'` ignores typed input, queries `'example order number'`, omits `item.at`, and fails `add_note` while agent claims success | `M9B2-07`: Send `QA-9001` query in Support agent default `'An example record'` mode. | **Expected:** Inject tester message into coherent sample ticket and simulate `add_note`.<br>**Actual:** Queried `'example order number'`, failed `add_note`, lied `"I've noted that..."`. | `TestChat.tsx:102-106,274-283`; `ecommerce.json:971-972,1000-1005,1086,1190`; `agent.go:106-116,209-210,289-304`; `crm/store/store.go:422-426` | [17-support-agent.png](../images/m9b2/17-support-agent.png), [17-support-agent-grounded.png](../images/m9b2/17-support-agent-grounded.png) |
| QA-303 | Bug | **Medium** | Both | `Plan with AI` fails to import WooCommerce & Shopify product photos due to strict `byTitle` exact match and missing IDs in prompt | `M9B2-06`: Run `Plan with AI` (`Draw image` OFF) for stores with mug photos. | **Expected:** Match product reliably and attach imported photo to draft.<br>**Actual:** Shortened product titles missed `byTitle`, leaving `0` photos in `/content/media`. | `content/service/service.go:846-849,877-905`; `content/ai/ai.go:271-276,293-311` | [02-woocommerce-product.png](../images/m9b2/02-woocommerce-product.png), [16-plan-ai-media.png](../images/m9b2/16-plan-ai-media.png), [36-shopify-product-fixture.png](../images/m9b2/36-shopify-product-fixture.png), [37-plan-ai-shopify-posts.png](../images/m9b2/37-plan-ai-shopify-posts.png) |
| QA-304 | Bug | **Medium** | Both | Shopify credential & Content store sync default to retired Admin API version `'2024-10'` and silently accept fall-forward (`'2026-01'`) | `M9B2-03`: Inspect Shopify cred defaults & `servedApiVersion` header. | **Expected:** Supported default version (`2026-01`+) & version-mismatch warning.<br>**Actual:** Requests `2024-10` and silently runs on `2026-01`. | `credtypes.go:41`; `integrations.go:30-37,69-92`; `httpauth.go:190`; `content/ai/ai.go:408-415` | [06-shopify-existing-app-scopes.png](../images/m9b2/06-shopify-existing-app-scopes.png) |
| QA-305 | Bug | **Medium** | Both | WooCommerce sync copies paid `'processing'` lifecycle status into CRM `Payment` and leaves `Fulfilment` blank, causing Post-purchase agent to say payment is pending | `M9B2-02`,`08`: Sync paid `processing` order `woo-15` -> run Post-purchase agent. | **Expected:** Separate paid `Payment` vs `Fulfilment` status.<br>**Actual:** `Payment='processing'`, `Fulfilment=''`; agent claims awaiting payment. | `ecommerce.json:171-179,506-516,1189-1190` | [05-woocommerce-test-run.png](../images/m9b2/05-woocommerce-test-run.png), [20-post-purchase-woo.png](../images/m9b2/20-post-purchase-woo.png), [22-woo-crm-order.png](../images/m9b2/22-woo-crm-order.png) |
| QA-306 | Edge Case | **Medium** | Both | Shopify order sync omits Customer `city` mapping and lacks phone fallback when top-level `order.phone` is empty | `M9B2-04`: Compare Shopify Customer mapping in `ecommerce.json` vs schema. | **Expected:** Map permitted `city` and `customer`/`billing`/`shipping` phone fallback.<br>**Actual:** `city` unmapped entirely; `phone` reads only `item.phone`. | `ecommerce.json:405-410,421-433`; `crm.go:445-450`; `node-registry/outputs.go:39-48` | [25-shopify-dev-customer-data.png](../images/m9b2/25-shopify-dev-customer-data.png), [28-shopify-order-replay.png](../images/m9b2/28-shopify-order-replay.png), [32-shopify-crm-customer.png](../images/m9b2/32-shopify-crm-customer.png) |
| QA-317 | Edge Case | **Medium** | Neon (M10 Step B) | Shopify abandoned-checkout node relies on legacy REST `/checkouts.json` without GraphQL fallback, diagnostic guidance, or checkout phone fallbacks | `M9B2-04B`/`04C`: Abandon Shopify checkout through shipping rates, then run `Shopify: find abandoned carts` immediately and `3.5h` later. | **Expected:** Return abandoned checkout, upsert CRM Cart (`Abandoned`), or guide GraphQL `abandonedCheckouts`.<br>**Actual:** Legacy `GET /checkouts.json` returned `200 []` both times (`Cart` skipped; replay blocked). | `integrations.go:79-94`; `ecommerce.json:553-582` (`576` `item.phone` only); `scheduler.go:124-129` | [39-shopify-abandoned-checkout-form.png](../images/m9b2/39-shopify-abandoned-checkout-form.png), [40-shopify-abandoned-cart-success.png](../images/m9b2/40-shopify-abandoned-cart-success.png), [41-shopify-abandoned-cart-nodes.png](../images/m9b2/41-shopify-abandoned-cart-nodes.png), [42-shopify-crm-cart-abandoned.png](../images/m9b2/42-shopify-crm-cart-abandoned.png), [43-shopify-abandoned-cart-recheck.png](../images/m9b2/43-shopify-abandoned-cart-recheck.png) |

---

## 4. Pixel-Level UI/UX Polish (`QA-307`–`QA-313`) & Cross-Referenced Existing Findings

### New UI/UX Polish Findings (`QA-307`–`QA-313`)
| ID | Severity | Source | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|
| QA-307 | **Medium** | Sol High | Agent Studio `TestChat` presents simulated hand-off as a completed live transfer (`'Handed off to a person: the agent decided.'`) | `M9B2-09`: Human request with `Really send` OFF. | `agent_run.go:575-586,750-752`; `TestChat.tsx:285-288` | [10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png) |
| QA-308 | **Medium** | Neon | `TestChat` dry-run notice underplays live CRM mutations in low-contrast 12px muted text without badging real CRM-write tool chips | `M9B2-07`–`08`: Dry-run on real ticket/cart/order. | `TestChat.tsx:190-194` | [17-support-agent-grounded.png](../images/m9b2/17-support-agent-grounded.png), [18-cart-with-phone.png](../images/m9b2/18-cart-with-phone.png), [20-post-purchase-woo.png](../images/m9b2/20-post-purchase-woo.png) |
| QA-309 | **Low** | Sol High | Agent Studio `TestChat` collapsible tool rows omit any visible chevron/disclosure indicator despite setting `aria-expanded` | `M9B2-07`,`09`: Collapsible failed/simulated tool chips. | `TestChat.tsx:354-389` | [09-social-dm-first.png](../images/m9b2/09-social-dm-first.png), [10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png), [17-support-agent.png](../images/m9b2/17-support-agent.png) |
| QA-310 | **Low** | Neon | `Plan with AI` modal does not explain automatic store product photo import or indicate which catalog products have photos | `M9B2-06`: WooCommerce & Shopify `Plan with AI` modal. | `PlanDialog.tsx:137-167` | [13-plan-ai-woo-configuration.png](../images/m9b2/13-plan-ai-woo-configuration.png), [34-plan-ai-shopify-configuration.png](../images/m9b2/34-plan-ai-shopify-configuration.png) |
| QA-311 | **Low** | Neon | CRM Orders table clips Email mid-address and pushes Stage/Created into horizontal scroll at `1440px` desktop | `M9B2-04`: `/crm/order` at `1440×900`. | `FlowgramIO-UI/src/features/crm/pages/ObjectPage.tsx` | [33-shopify-crm-order.png](../images/m9b2/33-shopify-crm-order.png) |
| QA-312 | **Low** | Neon | `TestChat` auto-scroll clips top of first user bubble under sticky header after multi-step tool expansion | `M9B2-09`: Social DM Turn 1 with `7` chips & `4` bubbles. | `TestChat.tsx:70-72` | [09-social-dm-first.png](../images/m9b2/09-social-dm-first.png) |
| QA-313 | **Low** | Both | Hardcoded `"provider": "flowverse"` identifier in Node Registry declarative integrations (`BR-54`) | `M9B2-02`,`04`: Declarative store & WhatsApp integration definitions. | `services/node-registry/internal/service/integrations.go:14` | [05-woocommerce-test-run.png](../images/m9b2/05-woocommerce-test-run.png), [27-shopify-order-test-run.png](../images/m9b2/27-shopify-order-test-run.png) |

### Cross-Referenced Existing Findings (`18` Deduplicated IDs)
| Existing ID | Re-Confirmed Scenarios | Live / Code Confirmation Note |
|---|---|---|
| `QA-107` | `M9B2-08` | Fresh `Placed at` entered as `2026-11-27T10:58` (PKT) shifted `5h` backward to `2026-11-27T05:58` (`FieldInput.tsx:34-38`). |
| `QA-141` | `M9B2-02` | Stale red invalid-JSON notice stayed beside green `Succeeded` badge (`05-woocommerce-test-run.png`). |
| `QA-159` | `M9B2-02`, `04`, `05`, `07`–`10` | Tiny scrollbar arrows recurred on `NodePanel` & `AgentPage` tab strips (`AgentPage.tsx:811,830`). |
| `QA-184` | `M9B2-08`, `10` | Single-tool runs rendered `'1 tool calls'` (`11-moderation-1/3.png`, `19-cart-without-phone.png`, `21-post-purchase-old.png`). |
| `QA-217`, `QA-269` | `M9B2-05` | Live OpenRouter re-test generated caption cleanly, then failed `400 gpt-image-1` and discarded draft (`12-content-workflow-run.png`). |
| `QA-224` | `M9B2-06` | `PlanPosts` discarded FB/IG caption variants with `0` channels connected (`service.go:795-811`). |
| `QA-227` | `M9B2-06` | `11/27–12/03` at `1/week` estimated `'About 2 posts, as drafts'` while backend created `1` (`13`, `34`). |
| `QA-234` | `M9B2-06` | Full-width vertically stacked filter `<select>`s on `/content/posts` (`37-plan-ai-shopify-posts.png`). |
| `QA-261` | `M9B2-01`, `03` | Raw install UUID `992543b0-...` in checklist breadcrumb (`04`, `26`). |
| `QA-272` | `M9B2-02`, `04` | WooCommerce `processing` and Shopify `paid` orders both landed in stage `'New'` (`22`, `33`). |
| `QA-276` | `M9B2-10` | Comment moderation ignored `'price'`, **but** replied publicly to `'how much is this?'` (`11-moderation-3.png`). |
| `QA-278` | `M9B2-02`, `08` | WooCommerce `woo-15` landed with blank `Placed at`, preventing 2-day cutoff checks (`20`, `22`). |
| `QA-283` | `M9B2-08` | `Abandoned cart agent` dry-run called `mark_reminded()` independently, advancing real cart `qa_m9e2e_cart_001` to `Reminded` (`18`, `23`). |
| `QA-284` | `M9B2-02`, `04` | Both WooCommerce & Shopify upstream orders included `line_items`, dropped before CRM `Order` upsert (`05`, `28`). |
| `QA-286` | `M9B2-08` | `Post-purchase agent` attempted simulated `send_thanks` on `[QA-M9B2] Order without phone` (`24`). |
| `QA-291` | `M9B2-07`–`10` | `'Hi, can I return a mug?'` placeholder & cramped `Instructions` box persisted across unrelated agents (`09`–`11`). |
| `BR-06` | `M9B2-01`–`10` | Console `FlowVerse` top-left navbar logo present across all in-app captures. |

---

## 5. Missing Basic Features (`QA-314`–`QA-316`)

| ID | Severity | Source | Missing Feature | Expected World-Class Capability | Code / Gap Location | Proof |
|---|---|---|---|---|---|---|
| QA-314 | **High** | Both | No Shopify OAuth or Client Credentials automatic token refresh (24h token expiry breaks sync daily) | Support Shopify OAuth / Dev Dashboard Client Credentials (`clientId` + `clientSecret`) auto-renewal before `86399s` expiry so sync runs unattended. | `credtypes.go:37-43`; `integrations.go:30-37`; `content/ai/ai.go:408-415`; `docs-site/docs/concepts/credentials.md:13` | [06-shopify-existing-app-scopes.png](../images/m9b2/06-shopify-existing-app-scopes.png) |
| QA-315 | **Medium** | Both | No Shopify setup guidance for required Admin API scopes or Protected Customer Data (`403`) prerequisite | Explicit UI/Doc checklist listing required scopes (`read_orders`, `read_customers`, `read_products`) and Protected Customer Data prerequisite to prevent immediate `403` failures. | `credtypes.go:37-43`; `ecommerce.json:18-32`; `integrations.go:79-92`; `docs-site/docs/concepts/(credentials\|templates).md` | [06-shopify-existing-app-scopes.png](../images/m9b2/06-shopify-existing-app-scopes.png), [25-shopify-dev-customer-data.png](../images/m9b2/25-shopify-dev-customer-data.png) |
| QA-316 | **Medium** | Both | No catalog product selector (by stable ID) or image-availability preview in `'Plan with AI'` modal | Browse/select exact catalog products by stable ID with photo-availability badges rather than blind `limit=20` prompt dumps. | `PlanDialog.tsx:33,60-63,136-159`; `content/service/service.go:818-831` | [13-plan-ai-woo-configuration.png](../images/m9b2/13-plan-ai-woo-configuration.png), [34-plan-ai-shopify-configuration.png](../images/m9b2/34-plan-ai-shopify-configuration.png), [37-plan-ai-shopify-posts.png](../images/m9b2/37-plan-ai-shopify-posts.png) |

---

## 6. Hardcoded Branding Inventory (`BR-54`)

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-54 | Module 9B-2 (Node Registry Declarative Integrations) | `"provider": "flowverse"` | `Flowgram-Core-GO-Services-Based-Engine/services/node-registry/internal/service/integrations.go:14` | [05-woocommerce-test-run.png](../images/m9b2/05-woocommerce-test-run.png), [27-shopify-order-test-run.png](../images/m9b2/27-shopify-order-test-run.png) |

---

## 7. Retained Fixtures, Hygiene & Actionable Follow-Ups

- **Retained Fixtures in `Main` & Sandboxes:**
  - Credentials: `[QA-M9B2] Mute Thumb WooCommerce` & `[QA-M9B2] Shopify Dev Store` connected on E-commerce checklist (`6 of 9 running`).
  - Synced CRM Records: `[QA-M9B2] Bilal Woo` + `woo-15`, `[QA-M9B2] Sana Shopify` + `#1001`, `[QA-M9B2] QA-9001 support request`, `[QA-M9B2]` cart & post-purchase fixtures, plus AI-planned drafts (`Feature Artisan Mug`, `Product Spotlight: Aroid Potting Mix`).
- **Safety & Hygiene Confirmed:** `0` real WhatsApp/Meta/SMS sends, `0` console errors, `0` FlowVerse page exceptions, `0` native dialogs, and `git status --short` completely clean (`""`) across `FlowgramIO-UI`, `Flowgram-Core-GO-Services-Based-Engine`, and `PGNEXT-BFF-LAYER`.
- **Actionable Follow-Ups:**
  1. **Security Notice:** Rotate the WordPress `admin` password on `Mute Thumb` (`mutethumb.s6-tastewp.com`) since TasteWP's setup banner surfaced it in one browser tool response during Step A (all screenshots and `ui_findings.json` exclude the secret).
  2. **Shopify Abandoned Checkout Follow-Up (`M9B2-04B` & `M9B2-04C`):** Unlocked `fernfield-goods.myshopify.com`, created an abandoned checkout (`[QA-M9B2] Zara Cart`, `qa-m9b2-cart@example.test`, `$26.00`), and ran `Shopify: find abandoned carts` immediately (`M9B2-04B`) and `3.5h` later (`M9B2-04C`). Both runs returned `200 []` from legacy REST `GET /checkouts.json` (`QA-317`), skipping CRM Cart creation and blocking replay. Note also that `Fernfield Ops` `client_credentials` tokens expire every ~24 hours (`QA-314`).

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **19 / 19** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-299 — Social DM assistant repeats reply (4x) and hand_off (2x) in one turn because custom conversation-handoff never sets stopped and TestChat renders each reply as a duplicate bubble
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Execute at most one outbound reply and one terminal hand_off per inbound turn even when another tool fails; set stopped on conversation-handoff; render one assistant bubble per reply. Actual: Turn 1 executed 4 identical simulated reply calls alternating with 3 failed contact saves and rendered 4 stacked duplicate reply bubbles (7 tool calls, 4,217 tokens); Turn 2 called hand_off twice (1,772 tokens).

![QA-299 — 09-social-dm-first.png](../images/m9b2/09-social-dm-first.png)
![QA-299 — 10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png)

### QA-300 — Agent Studio dry-run ('Really send' OFF) executes live CRM writes, mutating real CRM carts to Reminded and logging false 'Notified customer' notes on real orders and tickets
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Dry-run test mode ('Really send' OFF) should simulate or isolate mutating CRM tools (crm-update-record, crm-add-activity, crm-upsert-record) so QA never mutates live CRM statuses or audit notes with unsent notifications. Actual: WhatsApp send_reminder/send_thanks showed SIMULATED, yet real CRM cart qa_m9e2e_cart_001 transitioned to status='Reminded' and WooCommerce order 15 stored a permanent Workflow note claiming 'Notified customer'.

![QA-300 — 18-cart-with-phone.png](../images/m9b2/18-cart-with-phone.png)
![QA-300 — 20-post-purchase-woo.png](../images/m9b2/20-post-purchase-woo.png)
![QA-300 — 22-woo-crm-order.png](../images/m9b2/22-woo-crm-order.png)
![QA-300 — 23-cart-crm-reminded.png](../images/m9b2/23-cart-crm-reminded.png)

### QA-301 — Social DM TestChat sends no CRM contact.recordId (meta-message-trigger omits record picker), causing save_contact_details to fail on every test turn
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: TestChat should bind a synthetic/isolated contact fixture with a valid test recordId or simulate crm-update-record cleanly during meta-message-trigger tests. Actual: Every save_contact_details call failed red ('failed') across both turns because TestChat left contact.recordId undefined while running crm-update-record live against crm.go.

![QA-301 — 09-social-dm-first.png](../images/m9b2/09-social-dm-first.png)
![QA-301 — 10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png)

### QA-302 — TestChat default 'An example record' mode for CRM-triggered agents ignores typed user input, queries 'example order number', omits item.at, and fails add_note (empty recordId) while agent falsely claims success
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Example-record mode should incorporate the tester's prompt into ticket data (and include item.at for Post-purchase), simulate add_note cleanly, or require selecting/populating ticket fields. Actual: TestChat sent record.data={orderNumber:'example order number'} and empty recordId (putting prompt only in ignored top-level item.message), failing add_note while the agent falsely claimed 'I've noted that...'.

![QA-302 — 17-support-agent.png](../images/m9b2/17-support-agent.png)
![QA-302 — 17-support-agent-grounded.png](../images/m9b2/17-support-agent-grounded.png)

### QA-303 — Plan with AI fails to import WooCommerce and Shopify product photos into /content/media because PlanPosts requires an exact lowercased title match while the prompt omits product IDs and exact-title constraints
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Match store products reliably by stable ID (or exact-title constraint) and download product photos into /content/media attached to the generated drafts. Actual: LLM shortened titles ('Artisan Mug', 'Aroid Potting Mix'), missing PlanPosts' exact byTitle lookup; both drafts saved without images and 0 product photos appeared in /content/media.

![QA-303 — 02-woocommerce-product.png](../images/m9b2/02-woocommerce-product.png)
![QA-303 — 16-plan-ai-media.png](../images/m9b2/16-plan-ai-media.png)
![QA-303 — 36-shopify-product-fixture.png](../images/m9b2/36-shopify-product-fixture.png)
![QA-303 — 37-plan-ai-shopify-posts.png](../images/m9b2/37-plan-ai-shopify-posts.png)

### QA-304 — Shopify credential and Content store sync default to retired Admin API version '2024-10' and silently accept upstream fall-forward ('2026-01')
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Default to a currently supported Shopify Admin API version (e.g. '2026-01') and surface a warning when Shopify falls forward to a different served version. Actual: Default '2024-10' is sunset; live requests with '2024-10' silently served '2026-01' without any UI or workflow diagnostic.

![QA-304 — 06-shopify-existing-app-scopes.png](../images/m9b2/06-shopify-existing-app-scopes.png)

### QA-305 — WooCommerce order sync maps paid fulfillment lifecycle status ('processing') directly into CRM Payment (financialStatus) and leaves Fulfilment blank, causing Post-purchase agent to misreport paid orders as awaiting payment confirmation
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Derive independent Payment (paid/pending via date_paid/needs_payment) and Fulfilment lifecycle fields rather than copying Woo status='processing' into Payment and leaving Fulfilment blank. Actual: woo-15 stored Payment='processing' and Fulfilment=blank; Post-purchase agent told customer 'Your payment is currently processing... Awaiting payment confirmation'.

![QA-305 — 05-woocommerce-test-run.png](../images/m9b2/05-woocommerce-test-run.png)
![QA-305 — 20-post-purchase-woo.png](../images/m9b2/20-post-purchase-woo.png)
![QA-305 — 22-woo-crm-order.png](../images/m9b2/22-woo-crm-order.png)

### QA-306 — Shopify order sync omits Customer city mapping and lacks fallback to customer/billing/shipping phone when top-level order.phone is empty
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Map permitted Customer city (from default_address/billing_address) and fall back to customer.phone/billing_address.phone/shipping_address.phone when order.phone is empty. Actual: Shopify Customer mapping in ecommerce.json omits city altogether (unlike WooCommerce and Custom store) and checks only top-level {{ item.phone }}, dropping available fallback phone numbers.

![QA-306 — 25-shopify-dev-customer-data.png](../images/m9b2/25-shopify-dev-customer-data.png)
![QA-306 — 28-shopify-order-replay.png](../images/m9b2/28-shopify-order-replay.png)
![QA-306 — 32-shopify-crm-customer.png](../images/m9b2/32-shopify-crm-customer.png)

### QA-307 — Agent Studio TestChat presents simulated hand-off as a completed live transfer ('Handed off to a person: the agent decided.')
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Display a clear '(Simulated)' indicator on the amber hand-off notice when dry-run mode is active so testers know no real conversation pause/transfer happened. Actual: Both hand_off tool chips show SIMULATED, yet TestChat displays plain 'Handed off to a person: the agent decided.'

![QA-307 — 10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png)

### QA-308 — TestChat dry-run notice underplays live CRM mutations in low-contrast 12px muted text without distinguishing real CRM-write chips from simulated send chips
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Render an explicit amber warning banner when a real CRM record is selected and badge mutating CRM tools ('REAL CRM WRITE') distinctly from simulated sends. Actual: Only low-contrast 12px gray helper copy states 'Look-ups, searches and CRM changes are real.', and mark_reminded/add_note have no visual warning badge.

![QA-308 — 17-support-agent-grounded.png](../images/m9b2/17-support-agent-grounded.png)
![QA-308 — 18-cart-with-phone.png](../images/m9b2/18-cart-with-phone.png)
![QA-308 — 20-post-purchase-woo.png](../images/m9b2/20-post-purchase-woo.png)

### QA-309 — Agent Studio TestChat collapsible tool rows omit any visible chevron/disclosure indicator despite setting aria-expanded
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Render a clear chevron/caret icon on collapsible tool chips so users know they can click to inspect full parameters and error responses. Actual: Collapsible buttons truncate arguments mid-string and show no visible expand/collapse icon.

![QA-309 — 09-social-dm-first.png](../images/m9b2/09-social-dm-first.png)
![QA-309 — 10-social-dm-handoff.png](../images/m9b2/10-social-dm-handoff.png)
![QA-309 — 17-support-agent.png](../images/m9b2/17-support-agent.png)

### QA-310 — Plan with AI modal does not explain automatic store product photo import or indicate which catalog products have usable photos
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Clarify how store product photos behave when 'Draw an image for each post' is off, and indicate catalog products with available images. Actual: Modal shows only a store dropdown and 'Draw an image for each post' checkbox without any hint on store photo reuse.

![QA-310 — 13-plan-ai-woo-configuration.png](../images/m9b2/13-plan-ai-woo-configuration.png)
![QA-310 — 34-plan-ai-shopify-configuration.png](../images/m9b2/34-plan-ai-shopify-configuration.png)

### QA-311 — CRM Orders table clips Email mid-address and pushes Stage/Created into horizontal scroll at 1440px desktop
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Fit core Orders columns (Order number, Source, Customer, Email, Stage, Created) cleanly within a 1440px desktop viewport without mid-email clipping. Actual: Email clips at the right edge ('qa-m9b2-shopify@example.tes') and Stage/Created columns are pushed off-screen into horizontal scroll.

![QA-311 — 33-shopify-crm-order.png](../images/m9b2/33-shopify-crm-order.png)

### QA-312 — TestChat auto-scroll clips the top of the first user bubble under the sticky header after multi-step tool expansion
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Preserve clean top padding/scroll margin below the sticky TestChat header when scrolling long turns. Actual: scrollIntoView({ block: 'end' }) pushes the first user message bubble halfway under the sticky header divider.

![QA-312 — 09-social-dm-first.png](../images/m9b2/09-social-dm-first.png)

### QA-313 — Hardcoded "provider": "flowverse" identifier in Node Registry declarative integrations (BR-54)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Use a white-labeled or configurable provider namespace instead of hardcoded "flowverse". Actual: services/node-registry/internal/service/integrations.go:14 stamps "provider": "flowverse" across declarative integrations.

![QA-313 — 05-woocommerce-test-run.png](../images/m9b2/05-woocommerce-test-run.png)
![QA-313 — 27-shopify-order-test-run.png](../images/m9b2/27-shopify-order-test-run.png)

### QA-314 — No Shopify OAuth or Client Credentials automatic token refresh (modern Shopify Dev Dashboard 24h tokens expire daily and break sync)
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Support Shopify OAuth or Client Credentials grant (clientId + clientSecret) with automatic pre-expiry token renewal so Shopify sync workflows run unattended past 24 hours. Actual: Shopify credential only stores a static shpat_ accessToken with no OAuth/Client Credentials exchange or refresh mechanism.

![QA-314 — 06-shopify-existing-app-scopes.png](../images/m9b2/06-shopify-existing-app-scopes.png)

### QA-315 — No Shopify setup guidance for required Admin API scopes or Protected Customer Data (403) prerequisite
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Document exact Admin REST scopes (read_orders, read_customers, read_products) and Shopify's Protected Customer Data approval requirement directly in the Shopify credential form, template setup checklist, and Docs. Actual: Orders and checkouts endpoints return HTTP 403 Protected Customer Data errors with no setup explanation or error guidance in FlowVerse.

![QA-315 — 06-shopify-existing-app-scopes.png](../images/m9b2/06-shopify-existing-app-scopes.png)
![QA-315 — 25-shopify-dev-customer-data.png](../images/m9b2/25-shopify-dev-customer-data.png)

### QA-316 — No catalog product selector (by stable ID) or image-availability preview in 'Plan with AI' modal
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Allow browsing and selecting specific store products by stable product ID with photo-availability badges rather than relying on ambiguous up-to-20 product dumps and free-text title matching. Actual: Users can only choose the store credential (blindly feeding up to 20 products into the prompt) with no product picker or photo indicator, causing Shopify to feature an unintended catalog item without a photo.

![QA-316 — 13-plan-ai-woo-configuration.png](../images/m9b2/13-plan-ai-woo-configuration.png)
![QA-316 — 34-plan-ai-shopify-configuration.png](../images/m9b2/34-plan-ai-shopify-configuration.png)
![QA-316 — 37-plan-ai-shopify-posts.png](../images/m9b2/37-plan-ai-shopify-posts.png)

### QA-317 — Shopify abandoned-checkout node relies on legacy REST /checkouts.json without GraphQL fallback, diagnostic guidance, or checkout phone fallbacks
**Category:** Edge Case · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Abandoned checkout is returned, upserted into CRM Cart, marked Abandoned, and replayable idempotently (or clear guidance explains Shopify's GraphQL abandonedCheckouts and abandonment eligibility). Actual: Legacy REST GET /checkouts.json returned 200 [] both immediately and 3.5h later; Cart, New cart?, and Mark abandoned skipped and replay was blocked.

![QA-317 — 39-shopify-abandoned-checkout-form.png](../images/m9b2/39-shopify-abandoned-checkout-form.png)
![QA-317 — 40-shopify-abandoned-cart-success.png](../images/m9b2/40-shopify-abandoned-cart-success.png)
![QA-317 — 41-shopify-abandoned-cart-nodes.png](../images/m9b2/41-shopify-abandoned-cart-nodes.png)
![QA-317 — 42-shopify-crm-cart-abandoned.png](../images/m9b2/42-shopify-crm-cart-abandoned.png)
![QA-317 — 43-shopify-abandoned-cart-recheck.png](../images/m9b2/43-shopify-abandoned-cart-recheck.png)

<!-- VISUAL_GALLERY_END -->
