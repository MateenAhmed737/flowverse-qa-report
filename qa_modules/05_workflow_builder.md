# Module 5 — Workflow Builder & Execution Engine (Deep QA Report)

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Step A):** Module 5 Step A — Real-UI QA (Workflow Builder & Execution Engine) (`codex/gpt-6.2-sol`)  
**Visual Pixel & Code Audit (Step B):** Module 5 Step B — Visual Pixel & Code Audit (Workflow Builder & Execu... (`antigravity/gemini-4-neon`)  
**Summary Counts:** **18 Scenarios** (`16 PASS`, `2 FAIL`, `0 BLOCKED`) · **41 Screenshots Audited** · **25 Findings** (`6 Bug`, `5 Edge Case`, `11 UI/UX`, `3 Missing Feature` — `5 High`, `13 Med`, `6 Low`, `1 Nit`) · **7 Module 5 Hardcoded Branding Entries (`BR-26`–`BR-32`)**

---

## 1. Header & Coverage Scope

- **Routes Audited:** `/workflow-builder` (Dashboard KPIs, search, sort, workflows table), `/workflow-builder/:id` (Static ReactFlow canvas, `NodePicker`, `NodePanel`, `FieldPicker` expressions & `DataView`, `Test run` popover, pinning, reference check & Publish, Active/Paused toggle, `Runs` dropdown, `WebhookUrls`, `SchedulePreview`), `/workflow-builder/executions` (Executions table, filters, `?status=`/`?run=` deep links, `RunDetail` slide-over drawer & sub-workflow links), `/workflow-builder/credentials` (`CredentialDialog` write-only CRUD, `window.confirm()` delete), `/workflow-builder/nodes` (60-node `NodeCataloguePage` search, category/kind filters, `Technical details`), and invalid UUID `/workflow-builder/00000000-0000-0000-0000-000000000000`.
- **Viewports Tested:** Desktop (`1440×900`), Tablet (`768×1024`), Mobile (`390×844`).
- **Codebases Inspected:** `FlowgramIO-UI/src/(features/workflow-builder/**|layouts/WorkflowBuilderLayout.tsx|store/store.ts)`, `Flowgram-Core-GO-Services-Based-Engine/services/gateway/(config/config.go|internal/handler/{workflow,workflow_versions,webhook,schedule,trigger,execution,execution_list,credentials,expressions,sites}.go)`, `services/workflow/internal/(service/service.go|repository/versions.go|graph/validator.go|credentials/credentials.go)`, `services/execution/internal/(engine/plan.go|runner/runner.go|repository/repository.go)`, and `services/worker/internal/native/(http.go|logic.go)`.
- **Test Tag Prefix:** `[QA-M5-001]`–`[QA-M5-004]`, `[QA-M5-CRED]`.

---

## 2. Complete 18-Scenario Real-UI Execution Log

| # | Area | Scenario | Result | Observed Outcome & Notes | Proof |
|---|---|---|---|---|---|
| M5-01 | Dashboard | Workflows dashboard KPI cards, search & sort across 3 viewports; table actions audit | **PASS** | Baseline `24` workflows, KPI stats, live search, and sort (`Last updated`/`Name`/`Newest`) worked on desktop; `390px` stacked cards rendered vertical `divide-x` borders (`QA-153`), `768px` `md:grid-cols-5` overflowed KPI cards (`QA-151`), and table rows lack Rename/Delete/Duplicate/Status filter controls (`QA-161`, `QA-163`). | [01-workflows-1440.png](../images/m5/01-workflows-1440.png), [01-workflows-768.png](../images/m5/01-workflows-768.png), [01-workflows-390.png](../images/m5/01-workflows-390.png) |
| M5-02 | Create Workflow | Modal validation, mobile width & `[QA-M5-001]` HTML-safe persistence | **PASS** | Created `[QA-M5-001] Core Flow <Test> & "Quotes"`, navigated to `/workflow-builder/:id`, and persisted literally after reload. At `390px`, modal squeezed to `60vw` (~234px) left-aligned, and whitespace-only submit silently no-oped (`QA-152`; backend lacks blank check & wipes omitted descriptions `QA-148`). | [02-create-modal-desktop.png](../images/m5/02-create-modal-desktop.png), [02-create-modal-mobile.png](../images/m5/02-create-modal-mobile.png), [03-empty-canvas.png](../images/m5/03-empty-canvas.png) |
| M5-03 | Canvas Graph | Trigger picker, `+` add nodes, branched `If` (`true`/`false`), edge insert, rename & Save | **PASS** | Added `Manual` trigger, Set/branching `If`, downstream nodes on both `true`/`false` ports, mid-edge `+` insert, and node rename; full graph persisted after hard reload (`QA-157` minor lowercase category headers & exposed `POC HTTP Node` in picker). | [04-node-picker.png](../images/m5/04-node-picker.png), [05-canvas-branched-1440.png](../images/m5/05-canvas-branched-1440.png), [05-canvas-768.png](../images/m5/05-canvas-768.png), [05-canvas-390.png](../images/m5/05-canvas-390.png) |
| M5-04 | NodePanel & Expressions | Tabbed vs side-by-side layout persistence, `{ }` `FieldPicker` & `DataView` | **PASS** | Side-by-side vs tabs preference persisted in `localStorage`; `{ }` field & function insertion (`{{ round(...) }}`) worked, though inline live preview requires blurring and clicking the rendered reference chip (`QA-147`) and tiny vertical scrollbar arrows appear on tab bar (`QA-159`). | [06-node-panel-tabs.png](../images/m5/06-node-panel-tabs.png), [07-node-panel-sidebyside.png](../images/m5/07-node-panel-sidebyside.png), [08-expression-picker.png](../images/m5/08-expression-picker.png), [08-expression-picker-function-preview.png](../images/m5/08-expression-picker-function-preview.png) |
| M5-05 | Test Runs | Invalid JSON handling, single/multi-item branching, `Run data` & `Clear run` | **PASS** | Rejected `{bad` JSON and executed single/multi-item runs across branches with live rings & `Run data`; confirmed bug `QA-141` (stale invalid-JSON error banner stayed visible across subsequent succeeded runs) & `QA-156` (popover overlaps banner). | [09-test-input-error.png](../images/m5/09-test-input-error.png), [10-test-run-success.png](../images/m5/10-test-run-success.png), [11-node-run-data.png](../images/m5/11-node-run-data.png) |
| M5-06 | Sample Pinning | Pin output, edit sample JSON + invalid rejection, override toggle & Unpin | **PASS** | Action & trigger pinning, invalid sample rejection, test-run override checkbox, and Unpin removal all persisted cleanly across Save and hard reload. | [12-pinned-sample.png](../images/m5/12-pinned-sample.png) |
| M5-07 | Publish & State | Reference-check modal, jump-to-node, Publish, Active/Paused switch & `Runs` dropdown | **PASS** | Reference-check dialog listed broken refs & jumped to node, Publish enabled `Active`/`Paused` switch across Builder & Dashboard, and `Runs` dropdown reopened runs; confirmed bug `QA-142` (Publish accepts condition-less `If` node). | [13-reference-check-modal.png](../images/m5/13-reference-check-modal.png), [14-published-active.png](../images/m5/14-published-active.png), [15-runs-dropdown.png](../images/m5/15-runs-dropdown.png) |
| M5-08 | Failure Routing | `onError` (`stop`, `continue`, `errorOutput`), `Tries`/Wait/Timeout on failing HTTP node | **FAIL** | `stop` and `continue` worked, **but** in `errorOutput` mode the workflow succeeded while HTTP Request stayed `Failed` (`1 -> 0` outputs) and connected error-branch `No operation 4` ran with `0 -> 0` items (`QA-139`: `resolveInput` skips failed source steps). | [16-error-routing-canvas.png](../images/m5/16-error-routing-canvas.png), [17-failed-run-detail.png](../images/m5/17-failed-run-detail.png) |
| M5-09 | Cancel Execution | Cancel active `Delay` node run from toolbar | **PASS** | Running `Delay` execution transitioned to `Cancelled` cleanly when toolbar `Cancel` was clicked and downstream nodes did not run. | [18-cancel-running.png](../images/m5/18-cancel-running.png) |
| M5-10 | Webhook Trigger | Path validation, `:param` hints, `Listen for test event` & live/paused production webhook | **PASS** | Invalid path warning, `:itemId` hint, test listener POST receipt updating canvas to `Succeeded`, live `Production URL` 202 dispatch, and paused `404` rejection all worked cleanly. | [19-webhook-panel.png](../images/m5/19-webhook-panel.png), [20-webhook-received.png](../images/m5/20-webhook-received.png) |
| M5-11 | Schedule Trigger | Built-in schedules & custom valid/invalid cron preview + publish/pause | **PASS** | Valid and invalid cron expressions matched backend parser; `SchedulePreview` next-run list omits calendar years on annual schedules (`QA-158`). Immediately toggled `Paused`. | [21-schedule-preview-valid.png](../images/m5/21-schedule-preview-valid.png), [22-schedule-preview-invalid.png](../images/m5/22-schedule-preview-invalid.png) |
| M5-12 | Sub-Workflow | `run-workflow` parent calling published `workflow-call-trigger` child (`called-by` / `called-runs`) | **FAIL** | Sub-workflow ran and child `RunDetail` showed `called-by` parent backlink, **but** reopening parent drawer showed no visible `Runs it started` (`QA-140`: nested inside collapsed step accordion beneath tall Input/Output JSON). | [23-subworkflow-called-runs.png](../images/m5/23-subworkflow-called-runs.png) |
| M5-13 | Executions | `/workflow-builder/executions` filters, deep links & `RunDetail` drawer across viewports | **PASS** | Filters, `?status=`/`?run=` deep links, and step expansion worked on desktop; `390px` layout suffered severe sidebar collapse pushing `Refresh` off-screen (`QA-150`), `Escape` ignored (`QA-154`), and backend clamps `limit` at `200` with no pagination (`QA-144`, `QA-163`). | [24-executions-1440.png](../images/m5/24-executions-1440.png), [25-executions-390.png](../images/m5/25-executions-390.png), [26-run-detail-drawer.png](../images/m5/26-run-detail-drawer.png) |
| M5-14 | Credentials | Write-only secrets, create/edit/preserve secret, Builder `CredentialPicker` & delete | **PASS** | Created `[QA-M5-CRED] Test API Key`, confirmed write-only secret across reload, renamed leaving secret blank without losing stored token, saw it in Builder picker, and deleted via `window.confirm()`; flagged `390px` collapse (`QA-150`), ignored `Escape` (`QA-154`), and native confirm (`QA-155`). | [27-credentials-1440.png](../images/m5/27-credentials-1440.png), [28-credentials-390.png](../images/m5/28-credentials-390.png), [29-credential-dialog.png](../images/m5/29-credential-dialog.png) |
| M5-15 | Node Catalogue | 60-node catalogue search, Category/Runtime filters & `Technical details` persistence | **PASS** | Search, category/runtime dropdowns, and `flowverse.nodes.technical` persistence worked; noted `Ai`/`Crm`/`engine` casing inconsistencies and exposed internal `POC HTTP Node` (`QA-157`). | [30-node-catalogue-1440.png](../images/m5/30-node-catalogue-1440.png), [31-node-catalogue-tech.png](../images/m5/31-node-catalogue-tech.png), [32-node-catalogue-390.png](../images/m5/32-node-catalogue-390.png) |
| M5-16 | Editability & 404 | Dirty guard, missing workflow rename/delete UI & invalid UUID handling | **PASS** | `beforeunload` blocked dirty reloads, **but** React Router links bypass it (`QA-145`), missing workflow UUIDs silently redirected to `/` (`QA-146`), and workflow rename/delete/version-history UI is absent (`QA-161`, `QA-162`). | [33-invalid-workflow-route.png](../images/m5/33-invalid-workflow-route.png) |
| M5-17 | Network & Branding | 4xx/5xx audit, console errors & hardcoded FlowVerse/Flowgram strings | **PASS** | Zero unexpected app console/page errors; documented intentional negative `4xx` calls and inventoried all Module 5 branding strings (`BR-26`–`BR-32`). | Verified in `ui_findings.json` & code audit |
| M5-18 | Cleanup | Delete QA credentials via UI & QA workflows via API fallback; verify baselines | **PASS** | Deleted QA credential via UI and 5 QA workflows via authorized `DELETE /api/workflows/:id` (with `X-Workspace-ID`) after confirming zero UI workflow delete control; immediate reload briefly showed deleted items from `redux-persist` (`QA-143`), then settled cleanly at `24 workflows` and `10 credentials`. | [34-cleanup-workflows.png](../images/m5/34-cleanup-workflows.png), [35-cleanup-credentials.png](../images/m5/35-cleanup-credentials.png) |

---

## 3. Functional Bugs & Edge Cases (`QA-139`–`QA-149`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Console / Network | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|---|
| QA-139 | Bug | **High** | `onError: errorOutput` routes to error branch with 0 items because `resolveInput` skips failed source steps and no error item is emitted | Configure HTTP Request node with `Route to an "error" output`, attach downstream `No-op`, trigger 404 failure, inspect `RunDetail`. | **Expected:** Emit structured error item onto `error` port, pass it to error-branch node, and highlight edge.<br>**Actual:** Workflow succeeded, HTTP node showed `1 -> 0` outputs, and connected error-branch node ran with `0 -> 0` items. | Error step Succeeded `0 in / 0 out`; HTTP node Failed `HTTP_404` `1 in / 0 out`. | `services/execution/internal/engine/plan.go:240-248` activates `error` edge, but `runner.go:496-504` (`resolveInput`) skips `src.Status != engine.StatusSuccess` and `runner.go:375-386` stores empty outputs on failure (`StaticCanvas.tsx:369` also ignores failed edges). | [16-error-routing-canvas.png](../images/m5/16-error-routing-canvas.png) |
| QA-140 | Bug | **Medium** | Parent `RunDetail` omits `'Runs it started'` when reopened via child backlink because `called-runs` is hidden inside a collapsed step accordion | Execute parent calling sub-workflow, open child in `RunDetail`, and click `"the run that called it"`. | **Expected:** Surface `'Runs it started'` prominently at drawer level with child workflow name + link.<br>**Actual:** Opening parent drawer resets `open = null` and hides links inside collapsed `run-workflow` step beneath Input/Output JSON. | `GET /api/executions?parentExecutionId=<id>`. | `RunDetail.tsx:184,204-228` puts `called-runs` inside collapsed step accordion while `ExecutionsPage.tsx:202` remounts `key={selected.id}` with `open = null` and omits child workflow names. | [23-subworkflow-called-runs.png](../images/m5/23-subworkflow-called-runs.png) |
| QA-141 | Bug | **Medium** | Stale invalid-JSON error notice persists across subsequent successful test runs | Submit `{bad` JSON in `Test run`, then enter valid JSON and run single/multi-item tests. | **Expected:** Valid test run clears prior error banner.<br>**Actual:** Red invalid-JSON banner stayed visible beside green `Succeeded` badge. | Subsequent `POST /workflows/:id/trigger -> 200`. | `FlowgramIO-UI/src/features/workflow-builder/canvas/BuilderView.tsx:182-204` (`startTestRun`) sets error at line 193 but never clears `setNotice(null)` on valid runs when `!dirty`. | [09-test-input-error.png](../images/m5/09-test-input-error.png), [10-test-run-success.png](../images/m5/10-test-run-success.png) |
| QA-142 | Bug | **Medium** | Publish accepts invalid condition-less `If` node that fails at runtime with `VALIDATION_ERROR` | Add an `If` (`condition-node`) with 0 conditions, click `Publish`, then run a test. | **Expected:** Publish validates required node params and blocks condition-less `If` nodes.<br>**Actual:** Publish succeeded and runtime failed with `VALIDATION_ERROR: a condition node needs at least one condition`. | `POST /workflows/:id/publish -> 200`; runtime step `VALIDATION_ERROR`. | `services/workflow/internal/repository/versions.go:155-181` & `graph/validator.go:11-58` skip node parameter checks (`BuilderView.tsx:137-161` only checks expression refs), failing later in `native/logic.go:72-76`. | [14-published-active.png](../images/m5/14-published-active.png) |
| QA-143 | Edge Case | **Low** | Deleted workflows briefly reappear on immediate hard reload due to `redux-persist` rehydrating stale `workflows` slice | Delete workflows via API, then immediately hard-reload `/workflow-builder`. | **Expected:** Never flash deleted workflows from stale cache.<br>**Actual:** Immediate hard reload briefly displayed deleted workflows as `Paused` / `Never run` until fetch settled. | `DELETE /workflows/:id -> 200`; rehydrated from `localStorage`. | `FlowgramIO-UI/src/store/store.ts:47-61` persists `workflows` slice and `WorkflowTable.tsx:27` renders cached rows until `fetchWorkflows()` replaces state (`workflowSlice.ts:168-171`). | [34-cleanup-workflows.png](../images/m5/34-cleanup-workflows.png) |
| QA-144 | Bug | **Medium** | `ExecutionsPage` requests `limit=500` and filters date client-side, but backend silently caps `ListExecutions` at 200 rows | Open `/workflow-builder/executions` or check Dashboard `Last run` when >200 runs exist. | **Expected:** Server-side date filters + pagination and accurate per-workflow `Last run`.<br>**Actual:** Backend clamps `limit > 200` with no pagination, dropping older runs and falsely showing `Never run` on Dashboard. | `GET /executions?limit=500` returns max `200`; `Dashboard.tsx:51` fetches `limit: 200`. | `ExecutionsPage.tsx:44,89-95` & `Dashboard.tsx:51` vs `services/execution/internal/repository/repository.go:625-627` (`if limit > 200 { limit = 200 }`). | [24-executions-1440.png](../images/m5/24-executions-1440.png), [01-workflows-1440.png](../images/m5/01-workflows-1440.png) |
| QA-145 | Edge Case | **Medium** | Unsaved-changes dirty guard only listens to `window.beforeunload` and does not block in-app React Router navigation | Edit a workflow (`• unsaved`) and click Back arrow (`<Link to="/workflow-builder">`). | **Expected:** Prompt before discarding unsaved edits on in-app navigation.<br>**Actual:** Reload prompts via `beforeunload`, but in-app `<Link>` clicks silently lose changes. | `window.beforeunload` only. | `FlowgramIO-UI/src/features/workflow-builder/pages/WorkflowPage.tsx:36-44,60` lacks `useBlocker` or `<Link>` dirty confirmation. | Verified in M5-16 & source audit |
| QA-146 | Edge Case | **Low** | Silent redirect to Workspace Home on missing/invalid workflow UUID without 404 feedback | Navigate directly to `/workflow-builder/00000000-0000-0000-0000-000000000000`. | **Expected:** Render recoverable `Workflow not found` state.<br>**Actual:** Silently redirects to `/` (`Workspace Home`) with no error message. | `GET /workflows/00000000-... -> 404`. | `FlowgramIO-UI/src/features/workflow-builder/pages/WorkflowPage.tsx:46-55` returns `<Navigate to="/" replace />` when lookup settles null. | [33-invalid-workflow-route.png](../images/m5/33-invalid-workflow-route.png) |
| QA-147 | Edge Case | **Low** | Expression live function preview is undiscoverable while focused; `FieldPicker` inserts empty call and keeps input focused | Insert `{{ round() }}` via `{ }` `FieldPicker` and keep typing/focus in field. | **Expected:** Show inline live preview while editing or clear preview trigger.<br>**Actual:** Preview popover is hidden whenever input is focused; user must blur and click the chip. | None until chip click. | `fields.tsx:89` (`!focused`) hides `ReferenceChips`/`ExpressionPreview`; `FieldPicker.tsx:120` & `fields.tsx:97-100` keep focus inside input. | [08-expression-picker-function-preview.png](../images/m5/08-expression-picker-function-preview.png), [08-expression-picker.png](../images/m5/08-expression-picker.png) |
| QA-148 | Bug | **Medium** | Backend `UpdateWorkflow` wipes `description` when omitted, and `CreateWorkflow` accepts blank names | Call `CreateWorkflow` with blank/whitespace name or `UpdateWorkflow` omitting `description`. | **Expected:** Reject blank names; preserve omitted `description`.<br>**Actual:** Blank names accepted on backend; partial `UpdateWorkflow` overwrites `description` with `""`. | gRPC service audit (`service.go`). | `services/workflow/internal/service/service.go:44-62,169-176` lacks `strings.TrimSpace(req.Name)` validation and passes `req.Description` without `keep(...)`. | Code audit verified |
| QA-149 | Edge Case | **Medium** | Latent security & reliability gaps in Go handlers: unbounded JSON decode, debug `Println` + `localhost:8080`, and SSRF dialer missing CGNAT `100.64.0.0/10` | Audit `webhook.go`, `trigger.go`, `native/http.go`, and `credentials.go`. | **Expected:** Enforce `io.LimitReader`, remove debug/localhost code, block CGNAT/special-use CIDRs, reject blank credential rename.<br>**Actual:** Unbounded `Decode` in legacy test-webhook/trigger, `fmt.Println` + `localhost:8080`, CGNAT bypass in `guardedDialer`, silent blank cred name ignore. | Static Go handler/worker audit. | `webhook.go:175,181,190`; `trigger.go:82`; `native/http.go:55-59`; `credentials.go:243`. | Code audit verified |

---

## 4. Pixel-Level UI/UX Polish Audit (`QA-150`–`QA-160`)

### Visual Review Highlights Across All 41 Screenshots
- **Mobile (`390×844` — `01-workflows-390.png`, `02-create-modal-mobile.png`, `05-canvas-390.png`, `25-executions-390.png`, `28-credentials-390.png`, `32-node-catalogue-390.png`):** `ExecutionsPage` and `CredentialsPage` collapse the main content to ~170px while the left rail swells to ~210px, shoving `Refresh`, `+ New credential`, and most table columns off-screen (`QA-150`). `CreateWorkflowModal` shrinks to a ~234px left-aligned box (`max-w-[60vw]`, `QA-152`), stacked Dashboard KPIs render vertical `divide-x` borders without horizontal dividers (`QA-153`), and the Builder header hard-clips `[QA-M5-001]...` at `390px`.
- **Tablet (`768×1024` — `01-workflows-768.png`, `05-canvas-768.png`):** `md:grid-cols-5` triggers at `768px` beside the sidebar, truncating KPI labels (`Produc...`, `Failed r...`), wrapping `280 ms`, colliding delta badges (`-5%`, `-100%`, `-1.1PP`) across dividers, and clipping the `Active` pill in the table (`QA-151`).
- **Desktop (`1440×900` — 33 captures):** Generally clean and crisp except for `Test input` popover obscuring the invalid-JSON notice (`QA-156`), 1px Windows Chrome vertical scrollbar arrows on the `NodePanel` tab strip (`QA-159`), missing year in `SchedulePreview` (`QA-158`), inconsistent `Ai`/`Crm`/`engine`/`calendar` casing + exposed `POC HTTP Node` (`QA-157`), collapsed `Runs it started` in `RunDetail` (`QA-140`), and `0 -> 0` items on error-branch execution (`QA-139`).

| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-150 | **High** | Mobile `390px` sidebar expands to `>50%` viewport width on Executions and Credentials pages, pushing primary actions off-screen | `/workflow-builder/executions` & `/workflow-builder/credentials` at `390×844`. | `ExecutionsPage.tsx:147`, `CredentialsPage.tsx:90` wrap full-width tables in `overflow-hidden` without `overflow-x-auto`. | [25-executions-390.png](../images/m5/25-executions-390.png), [28-credentials-390.png](../images/m5/28-credentials-390.png) |
| QA-151 | **High** | Tablet `768px` KPI stat strip overflows/collides badges across vertical dividers and clips table Status badges | `/workflow-builder` at `768×1024`. | `Dashboard.tsx:92` (`md:grid-cols-5`), `StatCard.tsx:17-29`. | [01-workflows-768.png](../images/m5/01-workflows-768.png) |
| QA-152 | **High** | `CreateWorkflowModal` forced to narrow `60vw` on mobile and silently no-ops on whitespace-only name | `+ New workflow` at `390×844` & whitespace submit. | `CreateWorkflowModal.tsx:23,51` (`[&>div>div]:max-w-[60vw]`, `if (!name.trim()) return;`). | [02-create-modal-mobile.png](../images/m5/02-create-modal-mobile.png) |
| QA-153 | **Medium** | Dashboard KPI cards use `divide-x` on 1-column mobile stack instead of `divide-y md:divide-y-0 md:divide-x` | `/workflow-builder` at `390×844`. | `Dashboard.tsx:92`. | [01-workflows-390.png](../images/m5/01-workflows-390.png) |
| QA-154 | **Medium** | `RunDetail` drawer and `CredentialDialog` ignore `Escape` key to close | Press `Escape` while drawer/modal is open. | `RunDetail.tsx:85-102`, `CredentialDialog.tsx:72-89`. | [26-run-detail-drawer.png](../images/m5/26-run-detail-drawer.png), [29-credential-dialog.png](../images/m5/29-credential-dialog.png) |
| QA-155 | **Medium** | Credentials delete uses blocking native `window.confirm()` dialog | `/workflow-builder/credentials` -> Trash icon. | `CredentialsPage.tsx:44`. | [27-credentials-1440.png](../images/m5/27-credentials-1440.png) |
| QA-156 | **Medium** | `Test input` popover overlaps and obscures the invalid-JSON error banner | Submit `{bad` JSON inside `Test run` popover. | `BuilderView.tsx:291-333,424-438` (`z-30` popover over global notice). | [09-test-input-error.png](../images/m5/09-test-input-error.png) |
| QA-157 | **Low** | Category and runtime capitalization inconsistencies (`Ai`/`Crm`/`engine`/`calendar`) plus internal `POC HTTP Node` exposed in catalogue/picker | Open `NodePicker` & `/workflow-builder/nodes`. | `NodeCataloguePage.tsx:8-12,90,152-154`, `NodePicker.tsx:5-15,98`. | [04-node-picker.png](../images/m5/04-node-picker.png), [30-node-catalogue-1440.png](../images/m5/30-node-catalogue-1440.png), [31-node-catalogue-tech.png](../images/m5/31-node-catalogue-tech.png) |
| QA-158 | **Low** | `SchedulePreview` omits year from formatted next-run timestamps | Annual cron `0 9 15 1 *` preview in `Schedule` trigger. | `SchedulePreview.tsx:31-39` (`toLocaleString` omits `year`). | [21-schedule-preview-valid.png](../images/m5/21-schedule-preview-valid.png) |
| QA-159 | **Nit** | `NodePanel` tab bar shows tiny vertical scrollbar arrows on Windows Chrome due to `overflow-x-auto` + `-mb-px` | Open any node inspector tab bar on Windows Chrome. | `NodePanel.tsx:444-459`. | [06-node-panel-tabs.png](../images/m5/06-node-panel-tabs.png), [07-node-panel-sidebyside.png](../images/m5/07-node-panel-sidebyside.png) |
| QA-160 | **Low** | Hardcoded `FlowVerse` / `Flowgram` branding identifiers across storage keys, DnD MIME, legacy modal, worker User-Agent, env vars & Go module paths (`BR-26`–`BR-32`) | Inspect workflow-builder UI keys/MIME/modals and backend Go worker/credentials/gateway files. | `BuilderView.tsx:36`; `NodePanel.tsx:57`; `NodeCataloguePage.tsx:31,39`; `dataUi.ts:10`; `NodeConfigModal.tsx:325`; `native/http.go:199`; `credentials.go:34`; `config.go:32`. | [01-workflows-1440.png](../images/m5/01-workflows-1440.png) |

---

## 5. Missing Basic Features (World-Class SaaS Bar — `QA-161`–`QA-163`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location |
|---|---|---|---|---|
| QA-161 | **High** | No UI controls to rename, edit description, duplicate, archive, or delete workflows despite backend APIs and dead UI components existing | Row actions and/or Builder header menu allowing rename, description edit, duplicate, toggle Active/Paused, and delete with confirmation. | `handler/workflow.go:138-186`; dead `WorkflowListItem.tsx:64-85`, `RenameWorkflowModal.tsx:12-80`, `WorkflowExecutionsPanel.tsx`, `FlowEditor.tsx`, `CredentialActionModal.tsx` vs live `WorkflowTable.tsx:42-83` / `Dashboard.tsx` / `WorkflowPage.tsx` |
| QA-162 | **Medium** | No Workflow Version History / Rollback UI despite backend version endpoints | Published automation builders show version timestamps, notes, diffs, and one-click restore/rollback to previous published versions. | `handler/workflow_versions.go:90-145` vs `BuilderView.tsx:360-388` (Runs dropdown only) |
| QA-163 | **Medium** | No status filter or pagination on Workflows dashboard, and no pagination on Executions table | Workflows dashboard supports status filtering + pagination; Executions supports server-side date filters and cursor/page pagination beyond 200 rows. | `Dashboard.tsx:104-116`; `ExecutionsPage.tsx:44,157-196` vs `execution/internal/repository/repository.go:625-627` |

---

## 6. Hardcoded Branding Inventory (`BR-26`–`BR-32`)

*(Global topbar `FlowVerse` logo is already tracked under `BR-06`.)*

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-26 | Module 5 (`localStorage` keys) | `flowverse.testInput.${id}`, `flowverse.nodePanel.sideBySide`, `flowverse.nodes.technical` | `FlowgramIO-UI/src/features/workflow-builder/canvas/(BuilderView.tsx:36|NodePanel.tsx:57)` & `pages/NodeCataloguePage.tsx:31,39` | — |
| BR-27 | Module 5 (Custom DnD MIME Type) | `application/x-flowverse-path` | `FlowgramIO-UI/src/features/workflow-builder/canvas/dataUi.ts:10` | — |
| BR-28 | Module 5 (Legacy Unused Modal) | `https://api.flowgram.io` | `FlowgramIO-UI/src/features/workflow-builder/components/builder/NodeConfigModal.tsx:325` | — |
| BR-29 | Module 5 (Worker HTTP User-Agent) | `FlowVerse-Worker/1` | `Flowgram-Core-GO-Services-Based-Engine/services/worker/internal/native/http.go:199` | — |
| BR-30 | Module 5 (Credentials Master Key Errors) | `FLOWVERSE_MASTER_KEY` | `Flowgram-Core-GO-Services-Based-Engine/services/workflow/internal/credentials/credentials.go:34,67,70,258` | — |
| BR-31 | Module 5 (Gateway Env & Headers) | `FLOWVERSE_URL` / `FLOWVERSE_*` & `X-Flowverse-*` | `Flowgram-Core-GO-Services-Based-Engine/services/gateway/(config/config.go:32,54-59|internal/handler/sites.go:49,119-121)` | — |
| BR-32 | Module 5 (Go Module Path) | `github.com/RedFC/Flowgram-Core-GO-Services-Based-Engine` | Gateway/workflow/execution/worker/trigger/webhook/node-registry Go imports (e.g., `handler/workflow.go:11-12`, `webhook.go:16-18`, `schedule.go:9`) | — |

---

## 7. Cleanup & Hygiene Verification

- **Verified Clean (`cleanup.verifiedClean === true`):**
  - Paused active QA workflows and deleted `[QA-M5-CRED] Test API Key Renamed` through the real UI (`window.confirm()` on `/workflow-builder/credentials`).
  - Confirmed zero UI Delete workflow button exists (`QA-161`) and deleted the 5 created `[QA-M5-*]` workflows (`[QA-M5-001]`–`[QA-M5-004]`) via authorized session `DELETE /api/workflows/:id` (`X-Workspace-ID` header -> HTTP `200 {"success":true}`, `usedApiFallbackForWorkflowDelete: true`).
  - Post-cleanup hard reloads confirmed zero QA items remained and baselines matched (`workflowBaseline: 24`, `credentialBaseline: 10`; [34-cleanup-workflows.png](../images/m5/34-cleanup-workflows.png), [35-cleanup-credentials.png](../images/m5/35-cleanup-credentials.png)).
  - Dedicated CDP tab closed cleanly (`tabClosed: true`, `qaTabsRemaining: []`). Zero repository files modified.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **22 / 25** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-139 — onError: errorOutput routes to error branch with 0 items because resolveInput skips failed source steps and no error item is emitted
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Emit structured error item onto `error` port, forward to error-branch node, and highlight edge. Actual: Workflow succeeded, HTTP node showed `1 -> 0` outputs, and connected error-branch node ran with `0 -> 0` items.

![QA-139 — 16-error-routing-canvas.png](../images/m5/16-error-routing-canvas.png)

### QA-140 — Parent RunDetail omits 'Runs it started' when reopened via child backlink because called-runs is hidden inside a collapsed step accordion
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Surface 'Runs it started' prominently at drawer level with child workflow name + link. Actual: Opening parent drawer resets `open = null` and hides called-run links inside collapsed `run-workflow` step beneath Input/Output JSON.

![QA-140 — 23-subworkflow-called-runs.png](../images/m5/23-subworkflow-called-runs.png)

### QA-141 — Stale invalid-JSON error notice persists across subsequent successful test runs
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Starting a valid test run clears any prior error banner. Actual: Red invalid-JSON notice stayed pinned at top beside the green `Succeeded` badge.

![QA-141 — 09-test-input-error.png](../images/m5/09-test-input-error.png)

### QA-142 — Publish accepts invalid condition-less If node that fails at runtime with VALIDATION_ERROR
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Publish validates required node parameters and blocks condition-less If nodes. Actual: Publish succeeded (`200`) and activated broken version, failing at runtime with `VALIDATION_ERROR`.

![QA-142 — 14-published-active.png](../images/m5/14-published-active.png)

### QA-143 — Deleted workflows briefly reappear on immediate hard reload due to redux-persist rehydrating stale workflows slice
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Never flash deleted workflows from stale cache. Actual: Immediate hard reload briefly displayed deleted workflows as `Paused` / `Never run` until fetch settled.

![QA-143 — 34-cleanup-workflows.png](../images/m5/34-cleanup-workflows.png)

### QA-144 — ExecutionsPage requests limit=500 and filters date client-side, but backend silently caps ListExecutions at 200 rows
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Server-side date filters + pagination and accurate per-workflow `Last run`. Actual: Backend clamps `limit &gt; 200` with no pagination, dropping older runs and falsely showing `Never run` on Dashboard.

![QA-144 — 24-executions-1440.png](../images/m5/24-executions-1440.png)

### QA-146 — Silent redirect to Workspace Home on missing/invalid workflow UUID without 404 feedback
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Show a clear `Workflow not found` state with recovery link. Actual: Silently redirects to `/` (`Workspace Home`) with no 404 message or toast.

![QA-146 — 33-invalid-workflow-route.png](../images/m5/33-invalid-workflow-route.png)

### QA-147 — Expression live function preview is undiscoverable while focused; FieldPicker inserts empty function call and keeps input focused
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Inline live preview or clear trigger while editing. Actual: Preview popover stays hidden whenever input has focus; requires blurring and clicking the chip.

![QA-147 — 08-expression-picker-function-preview.png](../images/m5/08-expression-picker-function-preview.png)

### QA-150 — Mobile 390px sidebar expands to &gt;50% viewport width on Executions and Credentials pages, pushing primary actions off-screen
**Category:** UI/UX · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Wrap tables in `overflow-x-auto` and collapse mobile rail so buttons/content stay onscreen. Actual: Left rail expands to ~210px crushing main content to ~170px, shoving `Refresh` and `+ New credential` off-screen.

![QA-150 — 25-executions-390.png](../images/m5/25-executions-390.png)

### QA-151 — Tablet 768px KPI stat strip overflows/collides badges across vertical dividers and clips table Status badges
**Category:** UI/UX · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Use 2- or 3-col grid at `768px` (`sm:grid-cols-2 lg:grid-cols-5`). Actual: `md:grid-cols-5` triggers beside sidebar, truncating KPI labels (`Produc...`), colliding delta badges across dividers, and clipping `Active` pills.

![QA-151 — 01-workflows-768.png](../images/m5/01-workflows-768.png)

### QA-152 — CreateWorkflowModal forced to narrow 60vw on mobile and silently no-ops on whitespace-only name
**Category:** UI/UX · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Full responsive centered width (`sm:max-w-lg`) and visible validation error on blank submit. Actual: Squeezed to ~234px left-aligned at `390px`, and whitespace submit silently stays open with zero message.

![QA-152 — 02-create-modal-mobile.png](../images/m5/02-create-modal-mobile.png)

### QA-153 — Dashboard KPI cards use divide-x on 1-column mobile stack instead of divide-y md:divide-y-0 md:divide-x
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Horizontal dividers (`divide-y md:divide-x md:divide-y-0`) on stacked mobile cards. Actual: Stacked cards 2-5 show faint vertical left borders with no horizontal dividers.

![QA-153 — 01-workflows-390.png](../images/m5/01-workflows-390.png)

### QA-154 — RunDetail drawer and CredentialDialog ignore Escape key to close
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Pressing `Escape` closes drawers and dialogs cleanly. Actual: Both ignore `Escape` and remain open.

![QA-154 — 26-run-detail-drawer.png](../images/m5/26-run-detail-drawer.png)

### QA-155 — Credentials delete uses blocking native window.confirm() dialog
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Styled in-app Dialog component with keyboard support. Actual: Triggers browser-native `window.confirm(...)`.

![QA-155 — 27-credentials-1440.png](../images/m5/27-credentials-1440.png)

### QA-156 — Test input popover overlaps and obscures the invalid-JSON error banner
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Render validation error inline inside popover without occlusion. Actual: Global notice renders underneath the `z-30` popover, hiding the middle of the error text.

![QA-156 — 09-test-input-error.png](../images/m5/09-test-input-error.png)

### QA-157 — Category and runtime capitalization inconsistencies plus internal POC HTTP Node exposed in catalogue/picker
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Consistent casing (`AI`, `CRM`, `Engine`, `Calendar`, `Voice`) and no internal prototype nodes in prod UI. Actual: `Ai`/`Crm` in select vs `AI`/`CRM` badges, `engine` lowercase vs `Built in`/`Container`, lowercase `calendar`/`voice`, and `POC HTTP Node` listed first.

![QA-157 — 04-node-picker.png](../images/m5/04-node-picker.png)

### QA-158 — SchedulePreview omits year from formatted next-run timestamps
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Include year in formatted timestamps so multi-year runs are unambiguous. Actual: `toLocaleString` omits `year`, rendering five `Jan 15, 09:00 AM` rows with no year.

![QA-158 — 21-schedule-preview-valid.png](../images/m5/21-schedule-preview-valid.png)

### QA-159 — NodePanel tab bar shows tiny vertical scrollbar arrows on Windows Chrome due to overflow-x-auto + -mb-px
**Category:** UI/UX · **Severity:** Nit · **Status:** Open  
**Expected vs Actual:** Expected: Clean horizontal tab strip with zero vertical scrollbar arrows. Actual: `-mb-px` inside `overflow-x-auto` triggers 1px vertical overflow arrows on Windows.

![QA-159 — 06-node-panel-tabs.png](../images/m5/06-node-panel-tabs.png)

### QA-160 — Hardcoded FlowVerse / Flowgram branding identifiers in localStorage keys, DnD MIME, legacy modal, worker User-Agent, env vars, and Go module paths (BR-26 to BR-32)
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Storage keys, MIME types, HTTP User-Agent, env vars, and imports are white-labeled. Actual: Retains `flowverse.*` keys, `application/x-flowverse-path`, `api.flowgram.io`, `FlowVerse-Worker/1`, `FLOWVERSE_*`, and `Flowgram-Core-GO-Services-Based-Engine` (BR-26..BR-32).

![QA-160 — 01-workflows-1440.png](../images/m5/01-workflows-1440.png)

### QA-161 — No UI controls to rename, edit description, duplicate, archive, or delete workflows despite backend APIs and dead UI components existing
**Category:** Missing Feature · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Row/header actions to rename, edit description, duplicate, toggle active/pause, and delete workflows with confirmation. Actual: Zero rename/delete/duplicate/archive UI controls exist despite `UpdateWorkflow`/`DeleteWorkflow` APIs and dead components (`WorkflowListItem.tsx`, `RenameWorkflowModal.tsx`).

![QA-161 — 01-workflows-1440.png](../images/m5/01-workflows-1440.png)

### QA-162 — No Workflow Version History / Rollback UI despite backend version endpoints
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Inspect past published versions, notes/timestamps, diffs, and restore/rollback previous versions. Actual: Only an execution-history `Runs` dropdown exists; `GET /workflows/{id}/versions` endpoints have no UI.

![QA-162 — 15-runs-dropdown.png](../images/m5/15-runs-dropdown.png)

### QA-163 — No status filter or pagination on Workflows dashboard, and no pagination on Executions table
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Status filtering + pagination on Workflows; server-side date filters + cursor/page pagination beyond 200 runs on Executions. Actual: Workflows has only search &amp; sort; Executions loads hard-capped 200 runs with zero pagination controls.

![QA-163 — 01-workflows-1440.png](../images/m5/01-workflows-1440.png)

### Code / API Audit Findings (No UI Screenshot)

- **QA-145** (*Edge Case*, **Medium**): Unsaved-changes dirty guard only listens to window beforeunload and does not block in-app React Router navigation
- **QA-148** (*Bug*, **Medium**): Backend UpdateWorkflow wipes description when omitted, and CreateWorkflow accepts blank names
- **QA-149** (*Edge Case*, **Medium**): Latent security &amp; reliability gaps in Go handlers: unbounded JSON decode in RunWebhookTest/Trigger, debug Println + localhost:8080, and SSRF dialer missing CGNAT 100.64.0.0/10

<!-- VISUAL_GALLERY_END -->
