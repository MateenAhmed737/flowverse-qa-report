# Module 6 — AI Agents, Knowledge Base & Approvals (Deep QA Report)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A v2):** Module 6 Step A (v2) — Real-UI QA (AI Agents, Knowledge Base & Approv... (`codex/gpt-6.2-sol`)  
**Visual Pixel & Code Audit (Step B):** Module 6 Step B — Visual Pixel & Code Audit (AI Agents, Knowledge Bas... (`antigravity/gemini-4-neon`)  
**Summary Counts:** **16 Scenarios** (`9 PASS`, `7 FAIL`, `0 BLOCKED`) · **33 Screenshots Audited** · **26 Findings** (`11 Bug`, `3 Edge Case`, `9 UI/UX`, `3 Missing Feature` — `7 High`, `11 Med`, `6 Low`, `2 Nit`) · **4 Module 6 Hardcoded Branding Entries (`BR-33`–`BR-36`)**

---

## 1. Header & Coverage Scope

- **Routes Audited:** `/agents` (Agents directory, `+ New agent` `CreateAgentDialog`), `/agents/:id` (6 triggers, Instructions, Knowledge sources, Capabilities, Advanced manual tools `ToolEditor`, Rules, Model & OpenRouter selection, `TestChat`, `Activity`, per-agent `Approvals`, `Voice` / `Talk to it` tab, Save / On-Off lifecycle), `/agents/knowledge` (FAQ, Document, Website, Products CSV sources, Chunks viewer `ChunksDialog`, Reindex, Delete `ConfirmationDialog`, `Try a question` hybrid search & `Search by meaning` settings), `/agents/approvals` (`Waiting` & `All` tabs, Decline with note & Approve decisions), and invalid UUID `/agents/00000000-0000-0000-0000-000000000000`.
- **Viewports Tested:** Desktop (`1440×900`), Tablet (`768×1024`), Mobile (`390×844`).
- **Codebases Inspected:** `FlowgramIO-UI/src/(features/agents/**|features/sites/components/Dialog.tsx|shared/components/common/ConfirmationDialog.tsx|shared/services/http/gatewayAuth.ts|index.html)`, `Flowgram-Core-GO-Services-Based-Engine/services/knowledge/(go.mod|internal/{store/store.go,service/service.go,extract/pdf.go,fetch/fetch.go}|db/schema/000001_knowledge.up.sql)`, `services/worker/internal/native/agent_run.go`, `services/execution/internal/repository/repository.go`, `services/workflow/internal/service/service.go`, and `services/gateway/(cmd/server/main.go|internal/handler/{knowledge,workflow,execution_list}.go)`.
- **Test Tag Prefix:** `[QA-M6-001]`, `[QA-M6-FAQ]`, `[QA-M6-DOC]`, `[QA-M6-PROD]`.

---

## 2. Complete 16-Scenario Real-UI Execution Log

| # | Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M6-01 | Agents Directory | Baseline directory, management controls & responsive layouts across 3 viewports | **FAIL** | Baseline `9` agents and `0` pending approvals badge loaded at `1440px`, **but** `390px` clipped `+ New agent` and pushed `Status`/`Last run` off-screen (`QA-178`), `768px` clipped columns behind wide icon-only sidebar (`QA-178`, `QA-180`), all agents falsely showed `Never run` (`QA-165`), and search/filter/sort/duplicate/delete controls are absent (`QA-187`, `QA-188`). | [01-agents-1440.png](../images/m6/01-agents-1440.png), [01-agents-768.png](../images/m6/01-agents-768.png), [01-agents-390.png](../images/m6/01-agents-390.png) |
| M6-02 | Create Agent | 8 job templates, blank-name validation, `[QA-M6-001]` literal name & mobile layout | **PASS** | All 8 job templates (`job-support`..`job-blank`), whitespace-name disable validation, desktop/mobile dialog layouts, and literal `[QA-M6-001] Support Agent <Test> & "Quotes"` persistence across hard reload passed cleanly. | [02-create-agent-dialog.png](../images/m6/02-create-agent-dialog.png), [02-create-agent-mobile.png](../images/m6/02-create-agent-mobile.png), [03-agent-detail-1440.png](../images/m6/03-agent-detail-1440.png) |
| M6-03 | Agent Config | 6 triggers, rules, capabilities & OpenRouter `openai/gpt-4o-mini` across viewports | **PASS** | Trigger switching (`manual`), rules, capabilities, OpenRouter `my-openrouter-key` (`444 models`), and Save persisted across hard reload; minor mid-word header input clipping at `768px`/`390px` (`QA-181`) and unreset prefixed model IDs (`QA-177`). | [04-agent-config-768.png](../images/m6/04-agent-config-768.png), [05-agent-config-390.png](../images/m6/05-agent-config-390.png), [06-agent-model-rules.png](../images/m6/06-agent-model-rules.png) |
| M6-04 | Knowledge Directory | Baseline source & `Search by meaning` settings across 3 viewports | **PASS** | `[QA-TEST-008] Dental FAQ` baseline and `Search by meaning` (`On`, `my-openrouter-key`) rendered cleanly across `1440`/`768`/`390` viewports; minor `1 passages` pluralization nit (`QA-184`) and wide tablet rail (`QA-180`). | [07-knowledge-1440.png](../images/m6/07-knowledge-1440.png), [07-knowledge-768.png](../images/m6/07-knowledge-768.png), [07-knowledge-390.png](../images/m6/07-knowledge-390.png) |
| M6-05 | FAQ Source | Create `[QA-M6-FAQ]`, add/remove Q&A pairs, Ready state & `ChunksDialog` | **PASS** | Added/removed Q&A rows, saved 2 pairs (`QAM6-RET-45`, `Mars`), indexed to `Ready` (`2 passages · 2 searchable by meaning`), persisted on reload, and displayed chunks clearly. | [08-knowledge-add-faq.png](../images/m6/08-knowledge-add-faq.png), [09-knowledge-chunks-dialog.png](../images/m6/09-knowledge-chunks-dialog.png) |
| M6-06 | Document & Products | Upload `[QA-M6-DOC]` `.md` file & `[QA-M6-PROD]` CSV; reindex & reload | **PASS** | Both sources indexed to `Ready` and survived reindex + hard reload (`QA-172` PDF bomb & `QA-173` store SSRF identified via backend code audit). | [10-knowledge-doc-upload.png](../images/m6/10-knowledge-doc-upload.png), [11-knowledge-products-csv.png](../images/m6/11-knowledge-products-csv.png) |
| M6-07 | Website Source | Crawl controls, `maxPages` (`1..500`) bounds & invalid URL rejection | **PASS** | Bounds (`1..500`), follow-links toggle, and `"not-a-valid-url" is not a web address (https://...)` (`400`) validation feedback worked cleanly (`QA-173` sitemap fan-out noted in code audit). | [12-knowledge-website.png](../images/m6/12-knowledge-website.png) |
| M6-08 | Knowledge Search | `Try a question` exact token, product query & absent gibberish query | **FAIL** | Exact matches appeared, **but** nonsensical `'zzz_nonexistent_qam6_xyz'` returned **5 unrelated passages** (`3` falsely marked `words + meaning`) instead of `'Nothing found'` (`QA-164`: `_` split + OR-prefix `'qam6':*` + `0.2` cosine floor), and badge wrapped on long titles (`QA-185`). | [13-knowledge-search-hits.png](../images/m6/13-knowledge-search-hits.png) |
| M6-09 | Agent RAG Chat | Multi-turn Test chat citing `[QA-M6-FAQ]` & `[QA-M6-DOC]`, steps & reset | **PASS** | Both turns searched KB and cited sources with token counts (`788`/`925 tokens`), and `New chat` reset cleanly; OpenRouter `$` cost omitted (`QA-175`), `1 tool calls` nit (`QA-184`), and uncancellable poll loop (`QA-174`). | [14-agent-test-chat-rag.png](../images/m6/14-agent-test-chat-rag.png), [15-agent-test-chat-steps.png](../images/m6/15-agent-test-chat-steps.png) |
| M6-10 | Manual Tools & Sim | Advanced `set_fields` tool & simulated `send_email` with `SIMULATED` pill | **PASS** | `set_fields` and simulated `send_email` (`SIMULATED` pill, `1 simulated`) executed properly; raw `keepOnlySet` key label (`QA-182`) and misleading `Publish the changes...` notice on Paused agent (`QA-176`) logged. | [16-agent-tools-editor.png](../images/m6/16-agent-tools-editor.png), [17-agent-tool-call-trace.png](../images/m6/17-agent-tool-call-trace.png) |
| M6-11 | Human Approvals | `Ask a person first` gating, Decline with note & Approve across 3 viewports | **FAIL** | Decline (`QAM6-APPROVAL-TWO`) and Approve (`QAM6-APPROVAL-ONE`) persisted in `All`, **but** dry-run TestChat created real workspace approvals for non-sending tools (`QA-167`), card headlines leaked `fields: map[qaMarker:...]` (`QA-166`), and `390px` crushed Note input to `~38px` `'No'` (`QA-179`). | [18-approvals-1440.png](../images/m6/18-approvals-1440.png), [18-approvals-768.png](../images/m6/18-approvals-768.png), [19-approvals-390.png](../images/m6/19-approvals-390.png), [20-approval-decided.png](../images/m6/20-approval-decided.png) |
| M6-12 | Activity & Lifecycle | 8 runs in `Activity`, Activate/Pause toggle & directory `Last run` parity | **FAIL** | `Activity` listed all 8 runs and Active/Paused toggle persisted, **but** `/agents` directory falsely showed `Never run` after 8 runs (`QA-165`) and expanded Activity output leaked raw Go `map[qaMarker:...]` (`QA-166`). | [21-agent-history.png](../images/m6/21-agent-history.png), [22-agent-published-active.png](../images/m6/22-agent-published-active.png) |
| M6-13 | Voice, Dirty Guard & 404 | Voice trigger UI, unsaved edit navigation & `/agents/0000...` invalid UUID | **FAIL** | Voice UI (`ElevenLabs`/`Google`/`Amazon`, `Deepgram`/`Google`, `Talk to it`) rendered cleanly, **but** Back link discarded unsaved edits with zero warning (`QA-169`) and invalid UUID rendered bare `'no such workflow'` with no recovery path (`QA-171`). | [23-agent-voice-tab.png](../images/m6/23-agent-voice-tab.png), [24-invalid-agent-route.png](../images/m6/24-invalid-agent-route.png) |
| M6-14 | Modals & Escape | Escape dismissal across 5 dialogs & styled Delete confirmation | **FAIL** | Styled confirmation dialog appeared with zero native dialogs, **but** `Escape` closed `NodePicker` only and left `CreateAgentDialog`, `AddSourceDialog`, `ChunksDialog`, and `ConfirmationDialog` open (`QA-170`). | [25-knowledge-delete-confirm.png](../images/m6/25-knowledge-delete-confirm.png) |
| M6-15 | Network & Branding | Console errors, 4xx/5xx requests & FlowVerse/Flowgram branding audit | **PASS** | Zero unexpected console errors or 5xx responses (only intentional negative `400` invalid URL & `404` invalid agent UUID); branding/storage keys inventoried (`BR-33`–`BR-36`). | Verified in `ui_findings.json` & code audit |
| M6-16 | Cleanup | Restore Agents, Knowledge & Approvals baselines & close QA tab | **FAIL** | Knowledge sources deleted via UI and QA agent deleted via authorized API fallback (zero UI delete button `QA-187`), restoring Agents (`9`), Knowledge (`[QA-TEST-008]`), and Waiting approvals (`0`), **but** 2 decided QA approval rows remained orphaned in `All` linking to 404 (`QA-168`). Dedicated tab closed cleanly. | [26-cleanup-agents.png](../images/m6/26-cleanup-agents.png), [27-cleanup-knowledge.png](../images/m6/27-cleanup-knowledge.png) |

---

## 3. Functional Bugs & Edge Cases (`QA-164`–`QA-177`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-164 | Bug | **High** | Nonsensical knowledge search query returns 5 unrelated hits including 3 falsely marked `'words + meaning'` | Open `/agents/knowledge` with `Search by meaning` On, enter `'zzz_nonexistent_qam6_xyz'` in `Try a question`, click `Search`. | **Expected:** Return `0` hits (`'Nothing found'`).<br>**Actual:** Returned 5 passages (3 `words + meaning`, 2 `meaning`). | Hybrid search in M6-08. | `services/knowledge/internal/store/store.go:325-338,348-354` splits `_` into OR-prefix `'qam6':*`, and `service.go:541-547` uses permissive `0.2` cosine floor. | [13-knowledge-search-hits.png](../images/m6/13-knowledge-search-hits.png) |
| QA-165 | Bug | **High** | Agents directory falsely shows `'Never run'` for agents with recent runs | Run agent `[QA-M6-001]` 8 times, reload `/agents`, inspect `Last run`. | **Expected:** Display latest run status, relative time & mode.<br>**Actual:** All agents including `[QA-M6-001]` showed `'Never run'`. | 8 runs in Activity; `GET /executions?limit=100` fetches full JSONB blobs. | `AgentsPage.tsx:25-43,82,145-154` fetches workspace-wide `limit=100` instead of per-agent latest runs, swallows errors, and omits loading state; `execution/repository.go:31-36` loads full JSONB blobs. | [01-agents-1440.png](../images/m6/01-agents-1440.png) |
| QA-166 | Bug | **Medium** | Raw Go `map[...]` formatting leaked into Approval summaries and Activity run outputs | Trigger `Ask a person first` `set_fields` tool with `qaMarker`, inspect `/agents/approvals` and Agent `Activity`. | **Expected:** Clean human-readable text or formatted JSON.<br>**Actual:** Rendered `'fields: map[qaMarker:QAM6-APPROVAL-TWO]'` in cards and `'Done, as approved: ... map[...]'` in Activity. | `POST /api/knowledge/approvals/:id/decide -> 200`. | `services/worker/internal/native/agent_run.go:695,720-734,787` (`argSummary()` uses `fmt.Sprint(v)` on maps + unsafe `s[:160]` byte slice). | [18-approvals-1440.png](../images/m6/18-approvals-1440.png) |
| QA-167 | Bug | **Medium** | Non-sending tools with `'Ask a person first'` bypass TestChat simulation and create real workspace approvals | Enable `'Ask a person first'` on `set_fields`, leave `Really send` unchecked in `TestChat`, trigger `set_fields`. | **Expected:** Dry-run TestChat simulates approval without polluting workspace queue or executing live.<br>**Actual:** Created 2 real pending approvals in workspace queue. | 2 live pending approvals created during `simulate: true`. | `services/worker/internal/native/agent_run.go:575-590` gates simulation on `r.test != nil && sends && ...`, falling through for non-sending tools. | [18-approvals-1440.png](../images/m6/18-approvals-1440.png) |
| QA-168 | Bug | **Medium** | Deleting an agent leaves orphaned approval rows whose agent links lead to 404 `'no such workflow'` | Delete agent `[QA-M6-001]`, open `/agents/approvals` -> `All`, click agent link. | **Expected:** Clean up/cancel/archive approvals or mark deleted agents gracefully.<br>**Actual:** Decided QA rows remained linking to 404 UUID. | `GET /api/workflows/:deletedId -> 404`. | `services/workflow/internal/service/service.go:185-194` ignores `approvals` in `knowledge` DB (`000001_knowledge.up.sql:54-76`); `ApprovalsList.tsx:115` links unconditionally. | [20-approval-decided.png](../images/m6/20-approval-decided.png) |
| QA-169 | Bug | **Medium** | No unsaved-changes guard on `AgentPage` allows silent loss of edits on navigation | Edit Description on `/agents/:id`, do not Save, click in-app Back arrow. | **Expected:** Prompt to confirm discarding unsaved changes.<br>**Actual:** Exited directly to `/agents` and discarded edit silently. | 0 styled or native prompts on Back navigation. | `FlowgramIO-UI/src/features/agents/pages/AgentPage.tsx:146,199-203,430-432` lacks both `beforeunload` and React Router `useBlocker`. | [03-agent-detail-1440.png](../images/m6/03-agent-detail-1440.png) |
| QA-170 | Bug | **Medium** | `Escape` key does not dismiss `CreateAgentDialog`, `AddSourceDialog`, `ChunksDialog`, or `ConfirmationDialog` | Open any of the 4 dialogs on `/agents` or `/agents/knowledge` and press `Escape`. | **Expected:** `Escape` closes every open modal and restores focus.<br>**Actual:** Only `NodePicker` closed; all 4 ignored `Escape`. | Repro verified in M6-14. | `sites/components/Dialog.tsx:13-46` lacks `Escape` handler/`aria-modal`/focus trap; `ConfirmationDialog.tsx:59` omits `dismissible` / `Escape` listener. | [02-create-agent-dialog.png](../images/m6/02-create-agent-dialog.png) |
| QA-171 | Bug | **Medium** | Invalid agent route renders bare `'no such workflow'` error with no recovery path | Visit `/agents/00000000-0000-0000-0000-000000000000`. | **Expected:** Friendly `'Agent not found'` card with `'Back to Agents'` CTA.<br>**Actual:** Blank page showing only red banner `'no such workflow'`. | `GET /api/workflows/0000...` & `/graph` `404`. | `AgentPage.tsx:205` renders raw gRPC `{loadError}` paragraph with no heading or back link. | [24-invalid-agent-route.png](../images/m6/24-invalid-agent-route.png) |
| QA-172 | Edge Case | **High** | PDF extractor vulnerable to multi-stream decompression bomb (unbounded cumulative RAM allocation) | Code audit of `pdf.go` `pdfStreams()` FlateDecode parser across multi-stream PDFs. | **Expected:** Strict cumulative byte cap across entire PDF & close zlib readers.<br>**Actual:** Caps 64 MiB per stream only; 100 streams can allocate `6.4 GiB` RAM simultaneously (`zlib.NewReader` never closed). | Code audit verified. | `services/knowledge/internal/extract/pdf.go:50-93` (`out [][]byte` unbounded accumulation). | Code audit verified |
| QA-173 | Edge Case | **High** | SSRF bypass via Shopify/WooCommerce product sync client & unbounded sitemap fan-out in knowledge fetcher | Code audit of `fetch.go` `Products()` sync HTTP client & recursive sitemap parser. | **Expected:** Enforce private-IP dialer guard on store sync and cap child sitemaps + origin.<br>**Actual:** `Products()` uses unguarded `c.api`; sitemaps allow cross-origin URLs & unbounded child sitemap recursion. | Code audit verified. | `services/knowledge/internal/fetch/fetch.go:73,143-147,243-272,355-374,510,538`. | Code audit verified |
| QA-174 | Bug | **Medium** | `TestChat` polling loop lacks unmount/reset cancellation and hangs silently after `216s` timeout | Code audit of `TestChat.tsx` `follow()` (`240 × 900ms`) during `'New chat'` reset or unmount. | **Expected:** Cancel in-flight polling on unmount/reset and surface timeout message.<br>**Actual:** Continues updating stale state; exits loop silently leaving `'Thinking...'`. | Code audit verified. | `FlowgramIO-UI/src/features/agents/components/TestChat.tsx:115-127,180-183`. | Code audit verified |
| QA-175 | Bug | **Medium** | `RunCost` hides monetary cost for OpenRouter/prefixed models and `Activity` applies current model to historical runs | Run `openai/gpt-4o-mini` via OpenRouter and inspect `TestChat` & `Activity` footers. | **Expected:** Normalize model prefixes for cost and read each run's stored model.<br>**Actual:** Monetary cost absent (`788 tokens`); `Activity` hardcodes `gpt-4o-mini` fallback for current config. | Token counts shown (`788`/`925`/`822`/`941`); `$` cost absent. | `FlowgramIO-UI/src/features/agents/jobs.ts:697-711` (`estimateCost`) & `AgentPage.tsx:862`. | [14-agent-test-chat-rag.png](../images/m6/14-agent-test-chat-rag.png) |
| QA-176 | Bug | **Medium** | Saving a Paused agent displays `'Publish the changes...'` notice when no Publish button is rendered | Publish an agent, pause it (`Off`), edit, and click `Save`. | **Expected:** Render Publish button when published+dirty or tailor notice for Paused.<br>**Actual:** Shows `'Saved. Publish the changes...'` while hiding `Publish changes`. | Observed in M6-10 (`17-agent-tool-call-trace.png`). | `AgentPage.tsx:223-224,335,464` checks `published` for banner but gates button on `active`. | [17-agent-tool-call-trace.png](../images/m6/17-agent-tool-call-trace.png) |
| QA-177 | Edge Case | **Low** | Switching between OpenRouter/OpenAI and Anthropic credentials fails to reset provider-prefixed model names | Code audit of credential switch logic when model is `openai/gpt-4o-mini` or `anthropic/claude-sonnet-4-5`. | **Expected:** Reset or validate incompatible prefixed model names.<br>**Actual:** Only resets `gpt*`/`claude*`, retaining incompatible OpenRouter prefixes. | Code audit verified. | `FlowgramIO-UI/src/features/agents/pages/AgentPage.tsx:249-252`. | [06-agent-model-rules.png](../images/m6/06-agent-model-rules.png) |

---

## 4. Pixel-Level UI/UX Polish Audit (`QA-178`–`QA-186`)

### Visual Review Highlights Across All 33 Screenshots
- **Mobile (`390×844` — `01-agents-390.png`, `02-create-agent-mobile.png`, `05-agent-config-390.png`, `07-knowledge-390.png`, `19-approvals-390.png`):** `AgentsPage` horizontally clips `+ New agent` (showing only `+` and a sliver) and pushes `Status`/`Last run` off-screen (`QA-178`). On `ApprovalsList`, the `Note (optional)` input collapses to `~38px` (`'No'`) next to `Decline` and `Approve` (`QA-179`). Agent detail header inputs clip mid-word (`Support Ag`, `...on Wh`, `QA-181`).
- **Tablet (`768×1024` — `01-agents-768.png`, `04-agent-config-768.png`, `07-knowledge-768.png`, `18-approvals-768.png`):** Left navigation renders as a wide `~163–248px` centered icon-only column (`QA-180`), squeezing main content so the `Agents` table hides `Status`/`Last run` (`QA-178`).
- **Desktop (`1440×900` — 24 captures):** Layout and typography are generally crisp, marred by `Never run` table falsification (`QA-165`), raw Go `map[...]` strings (`QA-166`), raw `keepOnlySet` camelCase checkbox label (`QA-182`), raw JSON result dump in decided approval footers + unstyled `'Full run details'` link (`QA-183`), `'1 passages'` / `'1 tool calls'` grammar nits (`QA-184`), and wrapped `'words + meaning'` badge on long FAQ search titles (`QA-185`).

| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-178 | **High** | Agents directory clips `+ New agent` button and table columns at `390px` mobile and `768px` tablet | `/agents` at `390×844` and `768×1024`. | `AgentsPage.tsx:46-78,104-161` | [01-agents-390.png](../images/m6/01-agents-390.png), [01-agents-768.png](../images/m6/01-agents-768.png) |
| QA-179 | **High** | Approvals note input is crushed to `~38px` (`'No'`) on `390px` mobile | `/agents/approvals` -> `Waiting` with pending item at `390×844`. | `ApprovalsList.tsx:160-168` (`flex-1 min-w-0` without narrow full-width basis) | [19-approvals-390.png](../images/m6/19-approvals-390.png) |
| QA-180 | **Medium** | Tablet `768px` left navigation rail wastes `~160–190px` with centered icon-only buttons | `/agents`, `/agents/knowledge`, `/agents/approvals` at `768×1024`. | Shell sidebar layout (`src/app`) | [01-agents-768.png](../images/m6/01-agents-768.png), [07-knowledge-768.png](../images/m6/07-knowledge-768.png), [18-approvals-768.png](../images/m6/18-approvals-768.png) |
| QA-181 | **Low** | Agent detail header and description inputs clip mid-word at `390px` and `768px` | `/agents/:id` with long name `[QA-M6-001]...` at `390px` / `768px`. | `AgentPage.tsx:436-446,510-520` | [05-agent-config-390.png](../images/m6/05-agent-config-390.png), [04-agent-config-768.png](../images/m6/04-agent-config-768.png) |
| QA-182 | **Low** | Raw internal camelCase field key `'keepOnlySet'` displayed as checkbox label in `ToolEditor` | Open `/agents/:id` -> Advanced `set_fields` parameter panel. | `ToolEditor.tsx:180-186` | [16-agent-tools-editor.png](../images/m6/16-agent-tools-editor.png) |
| QA-183 | **Low** | Raw JSON result string dumped on approved Approval cards and subtle `'Full run details'` link in `Activity` | `/agents/approvals` -> `All` & expanded `Activity` item. | `ApprovalsList.tsx:155; Activity.tsx:178-180` | [20-approval-decided.png](../images/m6/20-approval-decided.png), [21-agent-history.png](../images/m6/21-agent-history.png) |
| QA-184 | **Nit** | Pluralization bugs: `'1 passages'` and `'1 tool calls'` | `/agents/knowledge` (`1`-passage source) & `TestChat`/`Activity` footers. | `KnowledgePage.tsx:140,262; TestChat.tsx:318; Activity.tsx:159` | [07-knowledge-1440.png](../images/m6/07-knowledge-1440.png), [14-agent-test-chat-rag.png](../images/m6/14-agent-test-chat-rag.png) |
| QA-185 | **Nit** | Knowledge search `'words + meaning'` badge wraps onto its own line on long hit titles | Search `'QA Blue Mug'` on `/agents/knowledge` and view FAQ result row. | `KnowledgePage.tsx:266-272` | [13-knowledge-search-hits.png](../images/m6/13-knowledge-search-hits.png) |
| QA-186 | **Low** | Hardcoded `FlowVerse` / `Flowgram` branding in `<title>`, event/storage prefixes, Knowledge crawler User-Agent (`FlowVerseBot/1.0`), and Knowledge Go module path (`BR-33`–`BR-36`) | Inspect browser title, `gatewayAuth.ts`, `fetch.go`, and `services/knowledge/go.mod` (`BR-06` tracks shell logo). | `index.html:7; gatewayAuth.ts:93; fetch.go:28,341; services/knowledge/go.mod:1` | [01-agents-1440.png](../images/m6/01-agents-1440.png) |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-187`–`QA-189`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|
| QA-187 | **High** | No UI control to delete an agent (neither on Agents directory nor on Agent detail page) | Row menu and Agent detail header delete action with confirmation dialog (`DELETE /api/workflows/:id` already exists). | `AgentsPage.tsx`, `AgentPage.tsx` vs `gateway/internal/handler/workflow.go:169-186` |
| QA-188 | **Medium** | Agents directory lacks search, status filter, sort, and duplicate controls | Search by name/description, filter by Active/Paused/Draft, column sorting, and one-click Duplicate. | `FlowgramIO-UI/src/features/agents/pages/AgentsPage.tsx:45-162` |
| QA-189 | **Low** | No edit or bulk management controls for Knowledge sources and no archive/clear control for historical Approvals | Edit/rename FAQ pairs, URL lists, and source titles via UI (`PATCH /knowledge/sources/{id}` exists) and filter/archive decided Approval records. | `KnowledgePage.tsx:152-162` vs `handler/knowledge.go:106-113`; `ApprovalsList.tsx` |

---

## 6. Hardcoded Branding Inventory (`BR-33`–`BR-36`)

*(Topbar `FlowVerse` logo and `FLOWVERSE_URL`/`FLOWVERSE_*` gateway config are already tracked under `BR-06` and `BR-31`.)*

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-33 | Module 6 (Document Title) | `<title>FlowVerse</title>` | `FlowgramIO-UI/index.html:7` | [01-agents-1440.png](../images/m6/01-agents-1440.png) |
| BR-34 | Module 6 (Event & Storage Namespace) | `flowverse:dev-otp` & `flowverse.*` (`currentWorkspaceId`, `currentOrganizationId`, `recentPages`, `home.days`) | `FlowgramIO-UI/src/shared/services/http/gatewayAuth.ts:93` & runtime `localStorage` | — |
| BR-35 | Module 6 (Knowledge Web Crawler) | `FlowVerseBot/1.0 (knowledge base; +https://flowverse.app)` & `flowversebot` robots matcher | `Flowgram-Core-GO-Services-Based-Engine/services/knowledge/internal/fetch/fetch.go:28,341` | — |
| BR-36 | Module 6 (Knowledge Go Module) | `github.com/RedFC/Flowgram-Core-GO-Services-Based-Engine/services/knowledge` | `Flowgram-Core-GO-Services-Based-Engine/services/knowledge/go.mod:1` | — |

---

## 7. Cleanup & Hygiene Verification

- **Partial Cleanup (`cleanup.verifiedClean === false`, Baselines Restored with 1 Orphaned Historical Approval Limitation):**
  - Deleted all 3 QA knowledge sources (`[QA-M6-FAQ]`, `[QA-M6-DOC]`, `[QA-M6-PROD]`) via UI (`ConfirmationDialog`).
  - Confirmed zero Agent UI delete controls (`QA-187`), paused `[QA-M6-001] Support Agent <Test> & "Quotes" Revised`, and removed it via authorized `DELETE /api/workflows/:id` (`X-Workspace-ID` header -> HTTP `200 {"success":true}`).
  - Post-cleanup hard reloads verified baseline restoration for **Agents** (`9` agents), **Knowledge** (sole source `[QA-TEST-008] Dental FAQ`), and **Pending Approvals** (`Waiting: 0`), while `Approvals -> All` retained the two historical decided QA rows (`Declined` & `Done`) linked to the deleted UUID (`QA-168`). ([26-cleanup-agents.png](../images/m6/26-cleanup-agents.png), [27-cleanup-knowledge.png](../images/m6/27-cleanup-knowledge.png))
  - Dedicated CDP tab closed cleanly (`tabClosed: true`, `qaTabsRemaining: []`). Zero repository files modified.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **23 / 26** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-164 — Nonsensical knowledge search query returns 5 unrelated hits including 3 falsely marked 'words + meaning'
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Return 0 hits (`'Nothing found'`). Actual: Returned 5 passages (3 `words + meaning`, 2 `meaning`).

![QA-164 — 13-knowledge-search-hits.png](../images/m6/13-knowledge-search-hits.png)

### QA-165 — Agents directory falsely shows 'Never run' for agents with recent runs
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Show actual latest run status, relative time & mode. Actual: All agents including `[QA-M6-001]` displayed `'Never run'`.

![QA-165 — 01-agents-1440.png](../images/m6/01-agents-1440.png)

### QA-166 — Raw Go `map[...]` formatting leaked into Approval summaries and Activity run outputs
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Human-readable text or formatted JSON. Actual: Rendered `'fields: map[qaMarker:QAM6-APPROVAL-TWO]'` in cards and `'Done, as approved: ... map[...]'` in Activity.

![QA-166 — 18-approvals-1440.png](../images/m6/18-approvals-1440.png)

### QA-167 — Non-sending tools with `'Ask a person first'` bypass TestChat simulation and create real workspace approvals
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Dry-run TestChat simulates approval prompt without live queue pollution. Actual: Created 2 real pending approvals in workspace Approvals queue.

![QA-167 — 18-approvals-1440.png](../images/m6/18-approvals-1440.png)

### QA-168 — Deleting an agent leaves orphaned approval rows whose agent links lead to 404 `'no such workflow'`
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Clean up/cancel approvals or handle deleted agent gracefully. Actual: Decided rows remained in `All` linking to deleted 404 UUID.

![QA-168 — 20-approval-decided.png](../images/m6/20-approval-decided.png)

### QA-169 — No unsaved-changes guard on `AgentPage` allows silent loss of edits on navigation
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Prompt to confirm discarding edits. Actual: Exited directly to `/agents` and silently discarded changes.

![QA-169 — 03-agent-detail-1440.png](../images/m6/03-agent-detail-1440.png)

### QA-170 — `Escape` key does not dismiss `CreateAgentDialog`, `AddSourceDialog`, `ChunksDialog`, or `ConfirmationDialog`
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: `Escape` closes dialog and restores focus. Actual: Only `NodePicker` closed; all 4 dialogs stayed open.

![QA-170 — 02-create-agent-dialog.png](../images/m6/02-create-agent-dialog.png)

### QA-171 — Invalid agent route renders bare `'no such workflow'` error with no recovery path
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Friendly `'Agent not found'` state with `'Back to Agents'` link. Actual: Blank page showing only red bar `'no such workflow'`.

![QA-171 — 24-invalid-agent-route.png](../images/m6/24-invalid-agent-route.png)

### QA-175 — `RunCost` hides monetary cost for OpenRouter/prefixed models and `Activity` applies current model to historical runs
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Normalize provider prefixes for cost & use recorded model per run. Actual: Dollar estimate absent; `Activity` hardcodes `gpt-4o-mini` fallback for current config.

![QA-175 — 14-agent-test-chat-rag.png](../images/m6/14-agent-test-chat-rag.png)

### QA-176 — Saving a Paused agent displays `'Publish the changes...'` notice when no Publish button is rendered
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Show Publish button when published+dirty or tailor notice for Paused. Actual: Banner instructs `'Publish the changes...'` while `Publish changes` is hidden.

![QA-176 — 17-agent-tool-call-trace.png](../images/m6/17-agent-tool-call-trace.png)

### QA-177 — Switching between OpenRouter/OpenAI and Anthropic credentials fails to reset provider-prefixed model names
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Clear/validate incompatible provider-prefixed model names on credential change. Actual: Only checks unprefixed `gpt*`/`claude*`, retaining incompatible prefixes.

![QA-177 — 06-agent-model-rules.png](../images/m6/06-agent-model-rules.png)

### QA-178 — Agents directory clips `+ New agent` button and table columns at `390px` mobile and `768px` tablet
**Category:** UI/UX · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: CTA wraps cleanly and `Status`/`Last run` remain legible without horizontal clipping. Actual: `390px` clips `+ New agent` & columns; `768px` hides `Status`/`Last run`.

![QA-178 — 01-agents-390.png](../images/m6/01-agents-390.png)
![QA-178 — 01-agents-768.png](../images/m6/01-agents-768.png)

### QA-179 — Approvals note input is crushed to `~38px` (`'No'`) on `390px` mobile
**Category:** UI/UX · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Note input spans full width above action buttons on narrow screens. Actual: `flex-1 min-w-0` shrinks input to `~38px` (`'No'`) next to buttons.

![QA-179 — 19-approvals-390.png](../images/m6/19-approvals-390.png)

### QA-180 — Tablet `768px` left navigation rail wastes `~160–190px` with centered icon-only buttons
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Compact `56–64px` icon rail or labeled sidebar without squeezing main content. Actual: Rail consumes `~163–248px` with centered label-less icons.

![QA-180 — 01-agents-768.png](../images/m6/01-agents-768.png)

### QA-181 — Agent detail header and description inputs clip mid-word at `390px` and `768px`
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Full-width name row on mobile or clean truncation with tooltip. Actual: Name & description clip mid-word (`Support Ag`, `& "Quote`).

![QA-181 — 05-agent-config-390.png](../images/m6/05-agent-config-390.png)

### QA-182 — Raw internal camelCase field key `'keepOnlySet'` displayed as checkbox label in `ToolEditor`
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Human-friendly label next to checkbox. Actual: Displays raw camelCase key `'keepOnlySet'`.

![QA-182 — 16-agent-tools-editor.png](../images/m6/16-agent-tools-editor.png)

### QA-183 — Raw JSON result string dumped on approved Approval cards and subtle `'Full run details'` link in `Activity`
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Formatted result preview + obvious link styling for `Full run details`. Actual: Dumps raw `Result: [{"fields":...}]`; `Full run details` blends in as muted text.

![QA-183 — 20-approval-decided.png](../images/m6/20-approval-decided.png)

### QA-184 — Pluralization bugs: `'1 passages'` and `'1 tool calls'`
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Singular `'1 passage'` and `'1 tool call'`. Actual: Displays `'1 passages'` and `'1 tool calls'`.

![QA-184 — 07-knowledge-1440.png](../images/m6/07-knowledge-1440.png)

### QA-185 — Knowledge search `'words + meaning'` badge wraps onto its own line on long hit titles
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Truncate title so match badge stays aligned on row 1. Actual: Badge wraps onto separate right-aligned line.

![QA-185 — 13-knowledge-search-hits.png](../images/m6/13-knowledge-search-hits.png)

### QA-186 — Hardcoded FlowVerse / Flowgram branding in document title, event/storage prefixes, Knowledge crawler User-Agent, and Knowledge Go module path (`BR-33`–`BR-36`)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Title, event/storage keys, crawler UA, and module path are white-labeled. Actual: Hardcodes `<title>FlowVerse</title>`, `flowverse:dev-otp` / `flowverse.*`, `FlowVerseBot/1.0`, and `Flowgram-.../services/knowledge`.

![QA-186 — 01-agents-1440.png](../images/m6/01-agents-1440.png)

### QA-187 — No UI control to delete an agent (neither on Agents directory nor on Agent detail page)
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Row menu and detail delete action with confirmation (`DELETE /api/workflows/:id` exists). Actual: Zero UI delete controls exist; cleanup required API fallback.

![QA-187 — 01-agents-1440.png](../images/m6/01-agents-1440.png)

### QA-188 — Agents directory lacks search, status filter, sort, and duplicate controls
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Search by name/description, filter by Active/Paused/Draft, column sorting, and duplicate action. Actual: Static list with none of those controls.

![QA-188 — 01-agents-1440.png](../images/m6/01-agents-1440.png)

### QA-189 — No edit or bulk management controls for Knowledge sources and no archive/clear control for historical Approvals
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Edit/rename FAQ pairs, URLs & titles (`PATCH /knowledge/sources/{id}` exists) and filter/archive decided Approvals. Actual: Only See passages / Read again / Delete on Knowledge; no filter or archive on Approvals.

![QA-189 — 07-knowledge-1440.png](../images/m6/07-knowledge-1440.png)

### Code / API Audit Findings (No UI Screenshot)

- **QA-172** (*Edge Case*, **High**): PDF extractor vulnerable to multi-stream decompression bomb (unbounded cumulative RAM allocation)
- **QA-173** (*Edge Case*, **High**): SSRF bypass via Shopify/WooCommerce product sync client & unbounded sitemap fan-out in knowledge fetcher
- **QA-174** (*Bug*, **Medium**): `TestChat` polling loop lacks unmount/reset cancellation and hangs silently after 216s timeout

<!-- VISUAL_GALLERY_END -->
