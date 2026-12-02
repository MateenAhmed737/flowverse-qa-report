# Module 10 — Dashboard, Global Shell, Auth, Profile, Organization, IAM & Docs

**Target:** `https://flowverse.itssaad.dev/` (Workspace: `Main`, Community Edition)  
**Real-UI Execution (Public Auth & Docs Half):** Module 10 Step A — Real-UI E2E QA (Dashboard, Shell, Auth, Profile, O... (`codex/gpt-6.2-sol`, `medium`)  
**Real-UI Execution (Authenticated Chrome CDP Half):** Module 10 Step A-2 — Authenticated Chrome CDP E2E QA (M10-01..M10-16)... (`codex/gpt-6.2-sol`, `medium`)  
**Single Visual Pixel & Code Audit (Step B):** Module 10 + M9B2-04B/C Step B (gemini-4-neon Medium) — Single Visual ... (`antigravity/gemini-4-neon`, `medium`)  
**Summary Counts:** **16 Scenarios** (`5 PASS`, `11 FAIL`, `0 BLOCKED`) · **49 Screenshots Audited** · **22 New Deduplicated Findings** (`11 Bug`, `1 Edge Case`, `6 UI/UX`, `4 Missing Feature` — `5 High`, `7 Med`, `10 Low`, `0 Nit`) · **5 New Branding Entries (`BR-55`–`BR-59`)** · **5 Cross-Referenced Existing Findings**

---

## 1. Header & Single-Model Visual/Code Audit Synthesis

- **Coverage & Safe Split Execution (`16` Scenarios `M10-01`–`M10-16`):**
  - **Public Auth & Docs (`M10-13`, `M10-14` unauthenticated half):** Verified `/login`, `/signup`, `/forgot-password`, `/otp-verify`, and `/reset-password` validation, cross-links, and guards plus `/docs/` and `/docs/editions/` in light/dark palettes across desktop (`1440×900`), tablet (`768×1024`), and mobile (`390×844`) without disturbing the live authenticated Chrome session.
  - **Authenticated Console (`M10-01`–`M10-16` via Chrome CDP `DevToolsActivePort`):** Tested Dashboard (`/`), Global Topbar (`FlowVerse`, `WorkspaceSwitcher`, `ServiceSwitcher`, `TopbarSearch`, `ModuleNav`, `Breadcrumbs`), `ProfileDropdown` & Dark Mode toggle/persistence, `/profile` edit/save validation + Change Password / Delete Account modals (strictly non-destructive), `/organization` (`workspaces`, `members`, `license` + safe `viewer` invite + hard-reload + cancellation), `/admin/*` & `/iam/*` route guards, planned/catch-all routes, and full `768×1024` / `390×844` responsive layout telemetry.
- **Single-Reviewer Pixel & Source Audit (Low-Usage Mode):** Per user directive (`"only use one subagent for review"`), `antigravity/gemini-4-neon` (`medium`) inspected all **49** Module 10 PNGs pixel-by-pixel and traced root causes across `FlowgramIO-UI`, `Flowgram-Core-GO-Services-Based-Engine` (including `docs-site/`), and `PGNEXT-BFF-LAYER`. Key catches from visual inspection included the blank `Email address *` on `/profile` (`QA-319`), the `119px` mobile `Services` popover overflow (`QA-320`), unscrollable table clipping in `WorkspacesPage`/`MembersPage` (`QA-321`), dark-mode contrast failures and mobile `<pre>` overflow on `LicensePage` (`QA-330`), and autofill dot / eye-icon collisions on Auth inputs (`QA-333`), alongside identifying two mid-load captures (`10-dashboard-range-14d.png`, `25-organization-license.png`).

---

## 2. Complete 16-Scenario Real-UI Execution Log (`M10-01`–`M10-16`)

| # | Area | Scenario | Verdict | Observed Outcome & Notes | Proof (`m10/shots/`) |
|---|---|---|---|---|---|
| M10-01 | Dashboard | Dashboard home (`/`), KPIs, `Runs per day` `7d/14d/30d` persistence, `Jump back in` & `Latest runs` (`1440×900`) | **PASS** | Greeting, Attention strip (`25 runs failed`), KPIs (`Workflows: 25`, `Agents: 10`, `CRM records: 23`), `Runs per day` (`7d/14d/30d`) persisted in `flowverse.home.days`, and click-through links all worked cleanly; `10-dashboard-range-14d.png` captured mid-reload before React hydrated (`14d` verified in DOM) and `Jump back in` later logged duplicate `'Organization / Organization'` (`QA-327`). | [09-dashboard-desktop.png](../images/m10/09-dashboard-desktop.png), [10-dashboard-range-14d.png](../images/m10/10-dashboard-range-14d.png) |
| M10-02 | Global Shell | Logo, hidden `OrgSwitcher`, `WorkspaceSwitcher`, `ServiceSwitcher`, `ModuleNav` & `Breadcrumbs` | **FAIL** | Logo (`/`), hidden single-org `OrgSwitcher`, `WorkspaceSwitcher` (`Main` + checkmark), `Breadcrumbs`, and `Escape` dismissal worked on desktop, **but** `ServiceSwitcher` renders planned `Audit log` as permission-locked with duplicate tooltip `organization:ReadAudit (organization:ReadAudit)` (`QA-331`) and overflows mobile/tablet viewports (`QA-320`). | [11-workspace-switcher.png](../images/m10/11-workspace-switcher.png), [12-services-switcher.png](../images/m10/12-services-switcher.png) |
| M10-03 | Global Search | `TopbarSearch` quick list, keyboard nav (`ArrowDown`/`ArrowUp`/`ArrowRight`/`Enter`/`Esc`), queries & empty state | **FAIL** | Desktop filtering (`"calendar"`, `"license"`, `"zzz-no-match-m10"` empty state), `ArrowRight` submodule popover, and `Enter`/click navigation to `/organization/license` succeeded, **but** `TopbarSearch` & `Ctrl+K` are completely hidden/unreachable below `1024px` (`QA-323`). Note `13-global-search-initial.png` missed the open popover (DOM verified keyboard popover). | [13-global-search-initial.png](../images/m10/13-global-search-initial.png), [14-global-search-empty.png](../images/m10/14-global-search-empty.png) |
| M10-04 | Dark Mode | `ProfileDropdown`, Dark Mode toggle, reload persistence, contrast audit & Light Mode restore | **FAIL** | Dark mode toggled, persisted across reload, and restored cleanly to Light Mode, with readable Dashboard/IAM views, **but** `LicensePage` has low-contrast dark-mode text & amber warning (`QA-330`) and `ProfileDropdown` omits user email (`QA-319`). | [15-dashboard-dark.png](../images/m10/15-dashboard-dark.png), [16-license-dark.png](../images/m10/16-license-dark.png), [17-iam-dark.png](../images/m10/17-iam-dark.png) |
| M10-05 | Profile Edit | `/profile` view, Bio edit save persistence attempt & original field integrity | **FAIL** | Saving Bio (`[QA]` test) was blocked client-side with `Invalid phone number format` (`0` mutation requests fired) against the user's pre-existing phone number, `gatewayAuth.ts` omits `PUT users/profile`, `Email address *` rendered blank (`QA-318`, `QA-319`), `ProfilePage` clears Redux banners immediately (`QA-324`), and secondary `'gray'` buttons render dark charcoal (`QA-334`). Original fields verified unchanged after reload. | [18-profile-desktop.png](../images/m10/18-profile-desktop.png), [49-profile-save-validation.png](../images/m10/49-profile-save-validation.png) |
| M10-06 | Profile Modals | Change Password & Delete Account non-destructive validation, strength meter, eye toggles & dismissal | **FAIL** | Empty validation, mismatch errors, eye toggles, Delete Account confirmation guard (`Password *` + `"Type 'DELETE MY ACCOUNT'"`), and `Escape`/Cancel worked (`0` live mutations), **but** Change Password strength bar & validator show `"One letter"` instead of `"One uppercase letter"` (`QA-328`) and `gatewayAuth.ts` omits password/delete write routes (`QA-318`). | [20-profile-password-validation.png](../images/m10/20-profile-password-validation.png), [21-profile-delete-account-guard.png](../images/m10/21-profile-delete-account-guard.png), [50-profile-password-mismatch.png](../images/m10/50-profile-password-mismatch.png) |
| M10-07 | Org Workspaces | `/organization` → `/organization/members`, `/organization/workspaces`, `CreateWorkspaceDialog` & Community 1-workspace limit | **FAIL** | Redirect and server-side limit enforcement (`HTTP 400 FailedPrecondition`: `"workspace limit reached..."`) worked, **but** `CreateWorkspaceDialog` ignores `Escape`, lacks ARIA dialog attributes, and `+ New workspace` stays enabled past the `up to 1 workspace` limit (`QA-325`). | [22-organization-workspaces.png](../images/m10/22-organization-workspaces.png), [23-organization-workspace-limit.png](../images/m10/23-organization-workspace-limit.png) |
| M10-08 | Org Members | `/organization/members` list, invalid email, `viewer` invite (`201`), reload persistence & cancellation cleanup | **FAIL** | Inviting `qa-m10-invite@example.invalid` as `viewer` (`HTTP 201`), hard-reload persistence, and invitation cancellation succeeded, **but** the owner `(you)` row leaves both `Role` dropdown and `Remove` trash button enabled (allowing self-lockout in multi-owner workspaces) and deletion uses native `window.confirm()` (`QA-326`, `QA-337`). | [24-organization-viewer-invite.png](../images/m10/24-organization-viewer-invite.png) |
| M10-09 | Org License | `/organization/license` edition card, AGPL-3.0 copy, Enterprise bullets, CLI snippet & `license-no-issuer` notice | **FAIL** | Desktop `25-organization-license.png` captured mid-load (`Loading…`), while rendered captures (`16-license-dark.png`, `40-tablet-license.png`, `46-mobile-license.png`) exposed low dark-mode contrast + mobile CLI `<pre>` overflow (`QA-330`), same-tab docs link + missing Copy button (`QA-338`), and inaccurate `'Curated template library'` Enterprise-only claim (`QA-329`). | [16-license-dark.png](../images/m10/16-license-dark.png), [25-organization-license.png](../images/m10/25-organization-license.png), [40-tablet-license.png](../images/m10/40-tablet-license.png), [46-mobile-license.png](../images/m10/46-mobile-license.png) |
| M10-10 | IAM & Legacy Routes | `/admin/users` → `/iam/users`, `/iam` → `/iam/users`, planned routes & `/nonexistent-qa-m10` catch-all | **FAIL** | `/admin/users` and `/iam` redirected cleanly to `/iam/users` Enterprise gate, **but** `/nonexistent-qa-m10` and planned routes (`/iam/groups`, `/iam/simulator`, `/organization/audit`) silently bounced to `/` with zero 404/Coming-soon UI (`QA-336`) and polluted `Jump back in` (`QA-327`). | [26-iam-users-desktop.png](../images/m10/26-iam-users-desktop.png), [36-tablet-dashboard.png](../images/m10/36-tablet-dashboard.png) |
| M10-11 | IAM Users & Roles | `/iam/users`, `/iam/users/create`, `/iam/system-roles`, `/iam/system-roles/create` Community gates | **PASS** | Community Edition `RequirePermission` consistently blocked list and create routes with clear Enterprise messaging (`0` crashes/errors); minor UI polish logged in `QA-332` for exposing raw monospace action IDs (`iam:ListUsers`, `iam:CreateRole`). | [26-iam-users-desktop.png](../images/m10/26-iam-users-desktop.png), [27-iam-system-role-create.png](../images/m10/27-iam-system-role-create.png) |
| M10-12 | IAM Policies & Attrs | `/iam/policies`, `/iam/policies/create`, `/iam/permission-attributes`, `/iam/permission-attributes/create` | **PASS** | Community Edition `RequirePermission` consistently blocked policies & attributes routes cleanly without errors; raw monospace action ID (`iam:CreateAttribute`) logged in `QA-332`. | [28-iam-permission-attribute-create.png](../images/m10/28-iam-permission-attribute-create.png) |
| M10-13 | Public & Auth Routes | `/login`, `/signup`, `/forgot-password`, `/otp-verify`, `/reset-password` (both signed-out & signed-in) | **FAIL** | Signed-out client validation and `/otp-verify` + `/reset-password` → `/forgot-password` guards passed, **but** signed-in visits to `/login`, `/signup`, `/forgot-password` still render public auth forms instead of redirecting to `/` (`QA-322`), inputs omit `autocomplete` & autofill dots overlap the eye icon (`QA-333`). | [01-login.png](../images/m10/01-login.png), [02-signup.png](../images/m10/02-signup.png), [03-forgot-password.png](../images/m10/03-forgot-password.png), [29-authenticated-login.png](../images/m10/29-authenticated-login.png), [30-authenticated-signup.png](../images/m10/30-authenticated-signup.png), [31-authenticated-forgot-password.png](../images/m10/31-authenticated-forgot-password.png), [32-authenticated-otp-verify.png](../images/m10/32-authenticated-otp-verify.png), [33-authenticated-reset-password.png](../images/m10/33-authenticated-reset-password.png) |
| M10-14 | Built-in Docs | Topbar `[?]` new-tab `/docs/`, `/docs/editions/`, search (`credentials`), dark mode & responsive drawer | **PASS** | `/docs/` opened cleanly (`200`), search returned `12` matches for `credentials`, dark/light palette toggle & restore worked, and tablet/mobile drawer had `0` overflow; outdated Editions table claim tracked separately (`QA-329`). | [04-docs.png](../images/m10/04-docs.png), [05-docs-editions.png](../images/m10/05-docs-editions.png), [06-docs-dark.png](../images/m10/06-docs-dark.png), [07-docs-tablet.png](../images/m10/07-docs-tablet.png), [08-docs-mobile.png](../images/m10/08-docs-mobile.png), [34-authenticated-docs.png](../images/m10/34-authenticated-docs.png), [35-authenticated-docs-editions.png](../images/m10/35-authenticated-docs-editions.png) |
| M10-15 | Responsive Matrix | Tablet (`768×1024`) & Mobile (`390×844`) across `/`, `/profile`, `/organization/*`, `/iam/users` | **FAIL** | Multiple confirmed layout failures: `ServiceSwitcher` overflows `119px` on mobile & `32px` on tablet (`QA-320`), `WorkspacesPage` & `MembersPage` clip tables inside `overflow-hidden` and clip `+ New workspace` off-screen on `390px` mobile (`QA-321`), `TopbarSearch` is unreachable below `1024px` (`QA-323`), `LicensePage` `<pre>` overflows (`QA-330`), and Dashboard header wraps awkwardly (`QA-335`). | [36-tablet-dashboard.png](../images/m10/36-tablet-dashboard.png), [37-tablet-profile.png](../images/m10/37-tablet-profile.png), [38-tablet-workspaces.png](../images/m10/38-tablet-workspaces.png), [39-tablet-members.png](../images/m10/39-tablet-members.png), [40-tablet-license.png](../images/m10/40-tablet-license.png), [41-tablet-iam-users.png](../images/m10/41-tablet-iam-users.png), [42-mobile-dashboard.png](../images/m10/42-mobile-dashboard.png), [43-mobile-profile.png](../images/m10/43-mobile-profile.png), [44-mobile-workspaces.png](../images/m10/44-mobile-workspaces.png), [45-mobile-members.png](../images/m10/45-mobile-members.png), [46-mobile-license.png](../images/m10/46-mobile-license.png), [47-mobile-iam-users.png](../images/m10/47-mobile-iam-users.png), [51-mobile-services-panel.png](../images/m10/51-mobile-services-panel.png) |
| M10-16 | Hygiene & Security | Telemetry, `0` console/page errors, `0` external sends, state restore & clean Git repos | **PASS** | `0` console errors, `0` uncaught exceptions, `0` real sends, `qa-m10-invite@example.invalid` cleaned up, Light Mode & Docs palette restored, QA tabs closed, and `git status --short` clean across all `3` repos. | Verified in `ui_findings_auth.json` & repo checks |

---

## 3. New Functional Bugs & Edge Cases (`QA-318`–`QA-329`)

| ID | Category | Severity | Title | Repro Steps | Expected vs Actual | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|---|---|
| QA-318 | Bug | **High** | Profile save is blocked by overly strict phone regex (rejecting optional/0-prefixed/dashed phones) and `gatewayAuth.ts` omits profile/password/delete/reset write routes | `M10-05`,`06`: Edit Bio on `/profile` for an account with a local phone and click `Save changes`. Inspect `gatewayAuth.ts` routes. | **Expected:** Optional phone matches signup rules and saves Bio/Name/Avatar via gateway.<br>**Actual:** Client regex blocks all profile writes (`Invalid phone number format`); `gatewayAuth.ts` also omits `PUT users/profile`, change-password, delete-account & reset routes. | `ProfilePage.tsx:833-835,892-894`; `signup-form.tsx:92-95`; `gatewayAuth.ts:40-88,121-126`; `authnauthz.go:330-373` | [18-profile-desktop.png](../images/m10/18-profile-desktop.png), [49-profile-save-validation.png](../images/m10/49-profile-save-validation.png) |
| QA-319 | Bug | **High** | `gatewayAuth.ts` wipes `user.email` to empty string on `getProfile()`, leaving `Email address *` blank on `/profile` and missing in `ProfileDropdown` | `M10-04`,`05`: Sign in and open `/profile` or `ProfileDropdown`. | **Expected:** Signed-in email shows in disabled `Email address *` field, `/profile` header, and `ProfileDropdown`.<br>**Actual:** `getProfile()` overwrites `user.email` with `""` (`user_profile` lacks `email`). | `FlowgramIO-UI/src/shared/services/http/gatewayAuth.ts:72-87`; `ProfilePage.tsx:775-790`; `ProfileDropdown.tsx:41-45` | [18-profile-desktop.png](../images/m10/18-profile-desktop.png), [37-tablet-profile.png](../images/m10/37-tablet-profile.png), [43-mobile-profile.png](../images/m10/43-mobile-profile.png) |
| QA-320 | Bug | **High** | `ServiceSwitcher` popover overflows viewport horizontally by `119px` on mobile (`390px`) and `32px` on tablet (`768px`) | `M10-15`: Open `Services` menu at `390×844` or `768×1024`. | **Expected:** Viewport-clamped popover fits inside bounds.<br>**Actual:** Anchors `left-0` on button (`x=151` mobile, `x=256` tablet), extending to `right=509` (`+119px`) and `right=800` (`+32px`). | `FlowgramIO-UI/src/shared/components/shell/ServiceSwitcher.tsx:62` | [51-mobile-services-panel.png](../images/m10/51-mobile-services-panel.png) |
| QA-321 | Bug | **High** | `WorkspacesPage` and `MembersPage` clip tables inside `overflow-hidden` (unscrollable) and clip `+ New workspace` off-screen on `390px` mobile | `M10-15`: Open `/organization/workspaces` & `/organization/members` at `390×844`. | **Expected:** Wrapping CTAs & `overflow-x-auto` tables.<br>**Actual:** `+ New workspace` clips right edge; `357px` Workspaces & `518px` Members tables clip mid-column inside `281px overflow-hidden`. | `WorkspacesPage.tsx:22,43`; `MembersPage.tsx:141` | [44-mobile-workspaces.png](../images/m10/44-mobile-workspaces.png), [45-mobile-members.png](../images/m10/45-mobile-members.png) |
| QA-322 | Bug | **Medium** | Public auth routes (`/login`, `/signup`, `/forgot-password`) lack authenticated redirect guards, and `ResetPasswordPage.tsx` has dead error-handling code after `.unwrap()` | `M10-13`: Visit `/login`, `/signup`, `/forgot-password` while signed in. | **Expected:** Redirect signed-in users to `/`; handle rejected thunks in `ResetPasswordPage`.<br>**Actual:** Public auth forms render to signed-in users; `ResetPasswordPage.tsx:68-109` `.unwrap()` leaves `rejected.match` dead code. | `App.tsx:94-100`; `ResetPasswordPage.tsx:68-109` | [29-authenticated-login.png](../images/m10/29-authenticated-login.png), [30-authenticated-signup.png](../images/m10/30-authenticated-signup.png), [31-authenticated-forgot-password.png](../images/m10/31-authenticated-forgot-password.png) |
| QA-323 | Bug | **Medium** | Global search (`TopbarSearch`) and `Ctrl+K` are completely unreachable below `1024px` (tablet `768px` & mobile `390px`) despite existing `isMobile` modal | `M10-03`,`15`: Open topbar & press `Ctrl+K` at `768px` or `390px`. | **Expected:** Compact search trigger opens `<TopbarSearch isMobile />`.<br>**Actual:** Wrapped in `hidden lg:flex` (`search=null, searchTriggers=0`); `Ctrl+K` focuses nothing. | `ConsoleTopbar.tsx:31-35` vs `TopbarSearch.tsx:333-397` | [36-tablet-dashboard.png](../images/m10/36-tablet-dashboard.png), [42-mobile-dashboard.png](../images/m10/42-mobile-dashboard.png) |
| QA-324 | Bug | **Medium** | `ProfilePage` immediately clears Redux success and error banners on the same render cycle | `M10-05`: Audit `ProfilePage.tsx` lines `937-944` & `962-974`. | **Expected:** Banners persist until dismissed/timeout.<br>**Actual:** `useEffect([success, error, dispatch])` dispatches `clearSuccess()`/`clearError()` immediately on the same render cycle. | `FlowgramIO-UI/src/features/auth/pages/ProfilePage.tsx:937-944` | [18-profile-desktop.png](../images/m10/18-profile-desktop.png) |
| QA-325 | Bug | **Medium** | `CreateWorkspaceDialog` ignores `Escape` key, lacks ARIA dialog semantics, and allows submitting past Community 1-workspace limit only to fail with HTTP `400` | `M10-02`,`07`: Open `+ New workspace`, press `Escape`, submit on Community Edition. | **Expected:** `Escape` closes modal (`role="dialog"`); upfront limit guard or `403/402`.<br>**Actual:** `Escape` ignored; submit fires `POST /api/workspaces -> HTTP 400 FailedPrecondition`. | `CreateWorkspaceDialog.tsx:13-89`; `WorkspacesPage.tsx:31-40`; `WorkspaceSwitcher.tsx:78-86`; `tenancy.service.go:34-35` | [22-organization-workspaces.png](../images/m10/22-organization-workspaces.png), [23-organization-workspace-limit.png](../images/m10/23-organization-workspace-limit.png) |
| QA-326 | Bug | **Medium** | `MembersPage` leaves Role dropdown and Remove button enabled on the current user's `(you)` owner row and uses native `window.confirm()` | `M10-08`,`16`: Inspect `(you)` row on `/organization/members` and cancel an invite. | **Expected:** Self-row guard against self-demotion/self-removal; in-app confirmation modal.<br>**Actual:** Both controls stay enabled on `(you)` (allowing self-lockout in multi-owner workspaces) & triggers native `window.confirm()`. | `MembersPage.tsx:162,170-216`; `tenancy.go:420-475` | [24-organization-viewer-invite.png](../images/m10/24-organization-viewer-invite.png), [39-tablet-members.png](../images/m10/39-tablet-members.png) |
| QA-327 | Bug | **Low** | Dashboard `'Jump back in'` logs duplicate `'Organization / Organization'` entry after visiting planned/unrouted module paths | `M10-01`,`10`: Visit `/organization/audit` -> return to `/`. | **Expected:** Do not record redirected/planned paths or repeat module name.<br>**Actual:** Logs `'Organization'` over subtitle `'Organization'`. | `shared/modules/recent.ts:21-32,44-50`; `Dashboard.tsx:368-369` | [36-tablet-dashboard.png](../images/m10/36-tablet-dashboard.png) |
| QA-328 | Bug | **Low** | Profile Change Password strength meter and validator display `'One letter'` instead of `'One uppercase letter'` | `M10-06`: Type `'a'` in Change Password `New password *`. | **Expected:** `'One uppercase letter'`.<br>**Actual:** Displays `'Missing: ..., One letter, ...'` and `'Password must contain at least one letter'`. | `FlowgramIO-UI/src/features/auth/pages/ProfilePage.tsx:53-57,98-100` | [20-profile-password-validation.png](../images/m10/20-profile-password-validation.png), [50-profile-password-mismatch.png](../images/m10/50-profile-password-mismatch.png) |
| QA-329 | Edge Case | **Low** | Docs (`/docs/editions/`) and `LicensePage` claim `'Curated template library'` is Enterprise-only, contradicting Community Edition runtime where all 4 built-in templates are installable | `M10-09`,`14`: Compare `/docs/editions/` & `/organization/license` vs `/templates`. | **Expected:** Documentation and License copy match edition behavior.<br>**Actual:** Both claim curated templates require Enterprise, while `templates.go:90-95` installs all 4 built-in templates on Community. | `docs-site/docs/(editions.md:10\|index.md:24)`; `LicensePage.tsx:85`; `handler/templates.go:90-95,241` | [05-docs-editions.png](../images/m10/05-docs-editions.png), [16-license-dark.png](../images/m10/16-license-dark.png), [35-authenticated-docs-editions.png](../images/m10/35-authenticated-docs-editions.png), [40-tablet-license.png](../images/m10/40-tablet-license.png) |

---

## 4. Pixel-Level UI/UX Polish (`QA-330`–`QA-335`) & Cross-Referenced Existing Findings

### New UI/UX Polish Findings (`QA-330`–`QA-335`)
| ID | Severity | Title | Location / Repro | Root Cause (`file:line`) | Proof |
|---|---|---|---|---|---|
| QA-330 | **Medium** | `LicensePage` has low-contrast dark-mode text (missing `dark:` classes) and CLI `<pre>` block overflows its dark box on `390px` mobile | `M10-04`,`09`,`15`: `/organization/license` in Dark Mode & `390×844` mobile. | `LicensePage.tsx:33,50,90,91,93,96,108` (`text-gray-500`/`text-blue-600`/`text-amber-700` without `dark:` classes; `<pre>` missing `overflow-x-auto`) | [16-license-dark.png](../images/m10/16-license-dark.png), [46-mobile-license.png](../images/m10/46-mobile-license.png) |
| QA-331 | **Low** | `ServiceSwitcher` renders planned `'Audit log'` as a permission-locked item with duplicated raw action ID tooltip | `M10-02`: Services → Organization → hover `'Audit log'`. | `ServiceSwitcher.tsx:138-149`; `shared/session/hooks.ts:141`; `shared/iam/actions.ts:88-134` | [12-services-switcher.png](../images/m10/12-services-switcher.png) |
| QA-332 | **Low** | `RequirePermission` Enterprise gate exposes raw internal action codes (`iam:ListUsers`, `iam:CreateRole`, etc.) on access-denied cards | `M10-10`–`12`: Visit `/iam/*` on Community Edition. | `RequirePermission.tsx:41-42` vs `shared/session/hooks.ts:89-90` | [17-iam-dark.png](../images/m10/17-iam-dark.png), [26-iam-users-desktop.png](../images/m10/26-iam-users-desktop.png), [27-iam-system-role-create.png](../images/m10/27-iam-system-role-create.png), [28-iam-permission-attribute-create.png](../images/m10/28-iam-permission-attribute-create.png) |
| QA-333 | **Low** | Auth forms omit HTML `autocomplete` attributes and autofilled password dots overlap the visibility eye icon | `M10-13`: `/login`, `/signup`, `/forgot-password` with browser autofill. | `signin-form.tsx:97-146`; `signup-form.tsx:166-293`; `forgot-password-form.tsx:169-178` | [01-login.png](../images/m10/01-login.png), [02-signup.png](../images/m10/02-signup.png), [29-authenticated-login.png](../images/m10/29-authenticated-login.png), [30-authenticated-signup.png](../images/m10/30-authenticated-signup.png) |
| QA-334 | **Low** | `ProfilePage` secondary `'gray'` buttons render as heavy dark charcoal in light mode, and avatar camera button lacks `aria-label` | `M10-05`,`06`: `/profile` (`Discard changes`), modal `Cancel` buttons & camera upload button. | `ProfilePage.tsx:479-486,715-722,1016-1025,1159-1161` | [18-profile-desktop.png](../images/m10/18-profile-desktop.png), [20-profile-password-validation.png](../images/m10/20-profile-password-validation.png), [21-profile-delete-account-guard.png](../images/m10/21-profile-delete-account-guard.png) |
| QA-335 | **Low** | Mobile Dashboard header wraps `'+ New workflow'` CTA and `'Updated just now'` status onto two lines at `390px` | `M10-15`: Open `/` at `390×844` mobile. | `FlowgramIO-UI/src/features/dashboard/pages/Dashboard.tsx:163-182` (missing `flex-wrap` / `whitespace-nowrap`) | [42-mobile-dashboard.png](../images/m10/42-mobile-dashboard.png) |

### Cross-Referenced Existing Findings (`5` IDs)
| Existing ID | Re-Confirmed Scenarios | Live / Code Confirmation Note |
|---|---|---|
| `QA-001` | `M10-15` | `ModuleNav` collapses to `60px` icon rail at `768px` & `390px` (no mobile drawer), leaving `330px` main width where `WorkspacesPage`/`MembersPage` clip. |
| `QA-002` | `M10-07` | Missing `Escape` dismissal pattern recurs in `CreateWorkspaceDialog.tsx` (`QA-325` tracks this standalone modal). |
| `QA-021` | `M10-02`, `M10-15` | `Breadcrumbs.tsx` monitored; short Organization/IAM/Profile breadcrumbs fit cleanly at `390px`. |
| `BR-06` | `M10-01`, `02`, `04`, `15` | Console top-left `FlowVerse` navbar logo (`ConsoleTopbar.tsx:24`) present across all authenticated views. |
| `BR-34` | `M10-01`, `16` | `flowverse.*` `localStorage` keys (`currentOrganizationId`, `currentWorkspaceId`, `home.days`, `recentPages`, `testInput.*`) confirmed live. |

---

## 5. Missing Basic Features (`QA-336`–`QA-338`, `QA-355`)

| ID | Severity | Missing Feature | Expected World-Class Capability | Code / Gap Location | Proof |
|---|---|---|---|---|---|
| QA-336 | **Medium** | No 404 Not Found page or `'Coming soon'` placeholder for unknown URLs and planned routes (`/iam/groups`, `/iam/simulator`, `/organization/audit`) | Dedicated 404 screen for unmatched URLs and explicit `'Coming soon / Enterprise'` screen for planned routes rather than silently bouncing to `'/'`. | `App.tsx:230`; `registry.ts:222,226,242` | [36-tablet-dashboard.png](../images/m10/36-tablet-dashboard.png) |
| QA-337 | **Low** | No in-app confirmation modal on `MembersPage`, no member search/filter, and no workspace rename/description edit on `WorkspacesPage` | Accessible in-app confirmation modal (`Escape` support), member search/role filter, and owner edit modal on `WorkspacesPage`. | `MembersPage.tsx:205`; `WorkspacesPage.tsx:54-78` | [22-organization-workspaces.png](../images/m10/22-organization-workspaces.png), [24-organization-viewer-invite.png](../images/m10/24-organization-viewer-invite.png) |
| QA-338 | **Low** | `LicensePage` docs link navigates away in same tab and CLI snippet lacks copy-to-clipboard button | Open `/docs/editions/` in a new tab (`target="_blank" rel="noreferrer"`) and add a Copy button on the `./flowverse license` command. | `LicensePage.tsx:90-94` | [40-tablet-license.png](../images/m10/40-tablet-license.png), [46-mobile-license.png](../images/m10/46-mobile-license.png) |
| QA-355 | **High** | No frontend server-state caching layer (`@tanstack/react-query`): `232` `useEffect` fetches, `17` raw `setInterval` polls, and stale `redux-persist` slices *(ClickUp `z8vk7pcd7z`, Status: `Scoping`)* | Adopt `@tanstack/react-query` with `workspaceId`-prefixed keys, `queryClient.clear()` on workspace switch/logout, `30s` `staleTime`, visibility-aware polling (`refetchIntervalInBackground: false`), `AbortSignal` cleanup, and client-only `redux-persist` (addresses `QA-016`, `QA-048`, `QA-117`, `QA-119`, `QA-143`, `QA-174`, `QA-194`, `QA-195`, `QA-268`). | `package.json`; `src/store/store.ts`; `232` `useEffect` / `17` `setInterval` loops across `src/features/*` | — |

---

## 6. Hardcoded Branding Inventory (`BR-55`–`BR-59`)

| ID | Location Scope | Hardcoded Text | Source / Route (`file:line`) | Proof |
|---|---|---|---|---|
| BR-55 | Module 10 (Auth Login Page) | `"Sign in to FlowVerse"` & `"New to FlowVerse?"` | `FlowgramIO-UI/src/features/auth/pages/LoginPage.tsx:109,132` (`/login`) | [01-login.png](../images/m10/01-login.png), [29-authenticated-login.png](../images/m10/29-authenticated-login.png) |
| BR-56 | Module 10 (Organization License Page) | `"FlowVerse Community"` / `"FlowVerse Enterprise"` & `"./flowverse license path/to/flowverse.lic"` | `FlowgramIO-UI/src/features/organization/pages/LicensePage.tsx:48,90` (`/organization/license`) | [16-license-dark.png](../images/m10/16-license-dark.png), [40-tablet-license.png](../images/m10/40-tablet-license.png), [46-mobile-license.png](../images/m10/46-mobile-license.png) |
| BR-57 | Module 10 (IAM Enterprise Gate & Client ARN/Condition Keys) | `"Custom roles and policies are a FlowVerse Enterprise feature..."`, `"flowverse:Environment"`, `"arn:flowverse:..."` | `FlowgramIO-UI/src/shared/session/hooks.ts:81,90,124` & `shared/iam/actions.ts:166` (`/iam/*`) | [17-iam-dark.png](../images/m10/17-iam-dark.png), [26-iam-users-desktop.png](../images/m10/26-iam-users-desktop.png) |
| BR-58 | Module 10 (Built-in Docs Site) | `site_name: FlowVerse`, `"FlowVerse Community"`, `"./flowverse license acme.lic"`, `"deploy/flowverse/secrets/flowverse.lic"` | `docs-site/mkdocs.yml:1` & `docs-site/docs/(index.md:1,3,16\|editions.md:15,19,22,25)` (`/docs/`, `/docs/editions/`) | [04-docs.png](../images/m10/04-docs.png), [05-docs-editions.png](../images/m10/05-docs-editions.png), [34-authenticated-docs.png](../images/m10/34-authenticated-docs.png) |
| BR-59 | Module 10 (Backend Tenancy ARN Namespace) | `"arn:flowverse:tenancy::..."` | `services/AuthnAuthz/internal/tenancy/tenancy.go:170` & `services/gateway/internal/handler/tenancy.go:53,60` | [22-organization-workspaces.png](../images/m10/22-organization-workspaces.png) |

---

## 7. Hygiene, Restoration & Session Safety Confirmation

- **Account & Session Preservation:** Live owner session remained signed in throughout; `0` password changes and `0` account deletions executed; temporary `qa-m10-invite@example.invalid` viewer invitation created (`201`) and cancelled cleanly after reload persistence check; `/profile` original fields verified intact; Light Mode, `14d` Dashboard range, and Docs light palette restored.
- **Telemetry & Repository State:** `0` console errors, `0` uncaught page exceptions, `0` leaked credentials/private emails across artifacts, all temporary QA browser tabs closed, and `git status --short` empty (`""`) across `FlowgramIO-UI`, `Flowgram-Core-GO-Services-Based-Engine`, and `PGNEXT-BFF-LAYER`.

---

<!-- VISUAL_GALLERY_START -->
## Visual Reference Gallery (Item-by-Item Screenshots)

Showing inline screenshots for **21 / 22** findings in this module (code/API-only findings with no UI capture are listed at the bottom).

### QA-318 — Profile save is blocked by overly strict phone regex (rejecting optional/0-prefixed/dashed phones) and gatewayAuth.ts omits profile/password/delete/reset write routes
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Optional Phone number accepts empty or signup-compatible phone formats and saves Bio/Name/Avatar cleanly through the Go gateway. Actual: ProfilePage rejects the user's stored phone with 'Invalid phone number format' (0 network requests); gatewayAuth.ts omits PUT users/profile, change-password, delete-account, and forgot/reset password routes (falling through to retired BFF URL).

![QA-318 — 18-profile-desktop.png](../images/m10/18-profile-desktop.png)
![QA-318 — 49-profile-save-validation.png](../images/m10/49-profile-save-validation.png)

### QA-319 — gatewayAuth.ts wipes user.email to empty string on getProfile(), leaving Email address * blank on /profile and missing in ProfileDropdown
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Profile displays signed-in email in disabled Email address * input, header subtitle, and ProfileDropdown. Actual: Email address * renders empty ('Enter your email' placeholder) and no email appears under the user's name on /profile or in ProfileDropdown.

![QA-319 — 18-profile-desktop.png](../images/m10/18-profile-desktop.png)
![QA-319 — 37-tablet-profile.png](../images/m10/37-tablet-profile.png)
![QA-319 — 43-mobile-profile.png](../images/m10/43-mobile-profile.png)
![QA-319 — 49-profile-save-validation.png](../images/m10/49-profile-save-validation.png)

### QA-320 — ServiceSwitcher popover overflows viewport horizontally by 119px on mobile (390px) and 32px on tablet (768px)
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Popover stays fully inside viewport bounds with readable descriptions and reachable scrollbar. Actual: Anchors left-0 on Services button (x=151 mobile, x=256 tablet), extending to right=509px (+119px overflow) on 390px mobile and right=800px (+32px overflow) on 768px tablet.

![QA-320 — 51-mobile-services-panel.png](../images/m10/51-mobile-services-panel.png)

### QA-321 — WorkspacesPage and MembersPage clip tables inside overflow-hidden (unscrollable) and clip '+ New workspace' off-screen on 390px mobile
**Category:** Bug · **Severity:** High · **Status:** Open  
**Expected vs Actual:** Expected: Header CTAs wrap cleanly and tables scroll horizontally (overflow-x-auto) or stack into mobile cards. Actual: '+ New workspace' clips right edge; Workspaces table (357px) & Members table (518px) clip inside 281px overflow-hidden wrappers with zero horizontal scroll.

![QA-321 — 44-mobile-workspaces.png](../images/m10/44-mobile-workspaces.png)
![QA-321 — 45-mobile-members.png](../images/m10/45-mobile-members.png)

### QA-322 — Public auth routes (/login, /signup, /forgot-password) lack authenticated redirect guards, and ResetPasswordPage.tsx has dead error-handling code after .unwrap()
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Redirect signed-in users to /; catch rejected reset thunks cleanly. Actual: Full public auth forms render to signed-in users; ResetPasswordPage.tsx:68-109 calls .unwrap() without try/catch, making lines 76-109 unreachable dead code.

![QA-322 — 29-authenticated-login.png](../images/m10/29-authenticated-login.png)
![QA-322 — 30-authenticated-signup.png](../images/m10/30-authenticated-signup.png)
![QA-322 — 31-authenticated-forgot-password.png](../images/m10/31-authenticated-forgot-password.png)

### QA-323 — Global search (TopbarSearch) and Ctrl+K are completely unreachable below 1024px (tablet 768px & mobile 390px) despite existing isMobile modal
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Compact search button opens TopbarSearch isMobile modal below 1024px. Actual: TopbarSearch is wrapped in hidden lg:flex with zero tablet/mobile trigger button; Ctrl+K focuses nothing.

![QA-323 — 36-tablet-dashboard.png](../images/m10/36-tablet-dashboard.png)
![QA-323 — 42-mobile-dashboard.png](../images/m10/42-mobile-dashboard.png)

### QA-324 — ProfilePage immediately clears Redux success and error banners on the same render cycle
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Success/error banners remain visible until dismissed or timed out. Actual: useEffect([success, error, dispatch]) immediately dispatches clearSuccess()/clearError() on the same render cycle, flashing banners away in 0ms.

![QA-324 — 18-profile-desktop.png](../images/m10/18-profile-desktop.png)

### QA-325 — CreateWorkspaceDialog ignores Escape key, lacks ARIA dialog semantics, and allows submitting past Community 1-workspace limit only to fail with HTTP 400
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Escape closes modal (with role="dialog"); button indicates limit upfront (or backend returns 403/402). Actual: Escape ignored; button stays enabled until POST /api/workspaces fails with HTTP 400 FailedPrecondition.

![QA-325 — 22-organization-workspaces.png](../images/m10/22-organization-workspaces.png)
![QA-325 — 23-organization-workspace-limit.png](../images/m10/23-organization-workspace-limit.png)

### QA-326 — MembersPage leaves Role dropdown and Remove button enabled on the current user's '(you)' owner row and uses native window.confirm()
**Category:** Bug · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Self-row '(you)' disables or warns before self-demotion/self-removal; destructive confirmation uses an in-app modal. Actual: Role & Remove remain enabled on '(you)' (allowing self-lockout in multi-owner workspaces) and cancellation uses native window.confirm().

![QA-326 — 24-organization-viewer-invite.png](../images/m10/24-organization-viewer-invite.png)
![QA-326 — 39-tablet-members.png](../images/m10/39-tablet-members.png)

### QA-327 — Dashboard 'Jump back in' logs duplicate 'Organization / Organization' entry after visiting planned/unrouted module paths
**Category:** Bug · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Do not record planned/redirected paths or repeat module name twice. Actual: 'Jump back in' logs 'Organization' directly above subtitle 'Organization'.

![QA-327 — 36-tablet-dashboard.png](../images/m10/36-tablet-dashboard.png)

### QA-328 — Profile Change Password strength meter and validator display 'One letter' instead of 'One uppercase letter'
**Category:** Bug · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Feedback states 'One uppercase letter' and validator states 'Password must contain at least one uppercase letter'. Actual: Shows 'Missing: At least 8 characters, One letter, One number, One special character' and 'Password must contain at least one letter'.

![QA-328 — 20-profile-password-validation.png](../images/m10/20-profile-password-validation.png)
![QA-328 — 50-profile-password-mismatch.png](../images/m10/50-profile-password-mismatch.png)

### QA-329 — Docs (/docs/editions/) and LicensePage claim 'Curated template library' is Enterprise-only, contradicting Community Edition runtime where all 4 built-in templates are installable
**Category:** Edge Case · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Licensing docs and LicensePage match actual edition entitlements. Actual: Both state curated templates require Enterprise, whereas gateway/templates.go:90-95 defaults all 4 built-in templates to Community Edition.

![QA-329 — 05-docs-editions.png](../images/m10/05-docs-editions.png)
![QA-329 — 16-license-dark.png](../images/m10/16-license-dark.png)
![QA-329 — 35-authenticated-docs-editions.png](../images/m10/35-authenticated-docs-editions.png)
![QA-329 — 40-tablet-license.png](../images/m10/40-tablet-license.png)

### QA-330 — LicensePage has low-contrast dark-mode text (missing dark: classes) and CLI <pre> block overflows its dark box on 390px mobile
**Category:** UI/UX · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Accessible dark-mode contrast classes and horizontally scrollable CLI <pre> container. Actual: Subtitle, AGPL-3.0 caption, link, and amber notice are dim in Dark Mode; './flowverse license path/to/flowverse.lic' overflows past its black box on 390px mobile.

![QA-330 — 16-license-dark.png](../images/m10/16-license-dark.png)
![QA-330 — 46-mobile-license.png](../images/m10/46-mobile-license.png)

### QA-331 — ServiceSwitcher renders planned 'Audit log' as a permission-locked item with duplicated raw action ID tooltip
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Show 'Audit log is specified but not built yet.' (or non-duplicated label). Actual: Hits !can(item.requires) branch and renders title='You need permission to organization:ReadAudit (organization:ReadAudit).'.

![QA-331 — 12-services-switcher.png](../images/m10/12-services-switcher.png)

### QA-332 — RequirePermission Enterprise gate exposes raw internal action codes (iam:ListUsers, iam:CreateRole, etc.) on access-denied cards
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Clean Enterprise upgrade explanation with License link rather than internal policy action codes. Actual: Displays monospace internal IDs ('iam:ListUsers', 'iam:CreateRole', 'iam:CreateAttribute') below Enterprise copy.

![QA-332 — 17-iam-dark.png](../images/m10/17-iam-dark.png)
![QA-332 — 26-iam-users-desktop.png](../images/m10/26-iam-users-desktop.png)
![QA-332 — 27-iam-system-role-create.png](../images/m10/27-iam-system-role-create.png)
![QA-332 — 28-iam-permission-attribute-create.png](../images/m10/28-iam-permission-attribute-create.png)

### QA-333 — Auth forms omit HTML autocomplete attributes and autofilled password dots overlap the visibility eye icon
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Standard autocomplete tokens (email, current-password, new-password, etc.) and sufficient right padding past the eye button. Actual: All inputs have autocomplete=''; autofilled password dots collide with the eye icon.

![QA-333 — 01-login.png](../images/m10/01-login.png)
![QA-333 — 02-signup.png](../images/m10/02-signup.png)
![QA-333 — 29-authenticated-login.png](../images/m10/29-authenticated-login.png)
![QA-333 — 30-authenticated-signup.png](../images/m10/30-authenticated-signup.png)

### QA-334 — ProfilePage secondary 'gray' buttons render as heavy dark charcoal in light mode, and avatar camera button lacks aria-label
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Subtle light neutral secondary buttons ('Discard changes', 'Cancel') and accessible camera button label. Actual: Flowbite Button color='gray' renders near-black charcoal; camera icon button lacks aria-label.

![QA-334 — 18-profile-desktop.png](../images/m10/18-profile-desktop.png)
![QA-334 — 20-profile-password-validation.png](../images/m10/20-profile-password-validation.png)
![QA-334 — 21-profile-delete-account-guard.png](../images/m10/21-profile-delete-account-guard.png)

### QA-335 — Mobile Dashboard header wraps '+ New workflow' CTA and 'Updated just now' status onto two lines at 390px
**Category:** UI/UX · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Single-line nowrap action controls with clean flex-wrap. Actual: '+ New workflow' wraps to 'New / workflow' and 'Updated just now' wraps onto two lines.

![QA-335 — 42-mobile-dashboard.png](../images/m10/42-mobile-dashboard.png)

### QA-336 — No 404 Not Found page or 'Coming soon' placeholder for unknown URLs and planned routes (/iam/groups, /iam/simulator, /organization/audit)
**Category:** Missing Feature · **Severity:** Medium · **Status:** Open  
**Expected vs Actual:** Expected: Dedicated 404 screen for unknown URLs and explicit 'Coming soon / Enterprise' screen for planned routes. Actual: Catch-all silently bounces all four to '/' with zero explanation.

![QA-336 — 36-tablet-dashboard.png](../images/m10/36-tablet-dashboard.png)

### QA-337 — No in-app confirmation modal on MembersPage, no member search/filter, and no workspace rename/description edit on WorkspacesPage
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Accessible in-app confirmation modal, member search/role filter, and owner workspace rename/description editor. Actual: Workspaces rows support Switch only; Members uses window.confirm() and lacks search/filter.

![QA-337 — 22-organization-workspaces.png](../images/m10/22-organization-workspaces.png)
![QA-337 — 24-organization-viewer-invite.png](../images/m10/24-organization-viewer-invite.png)

### QA-338 — LicensePage docs link navigates away in same tab and CLI snippet lacks copy-to-clipboard button
**Category:** Missing Feature · **Severity:** Low · **Status:** Open  
**Expected vs Actual:** Expected: Open /docs/editions/ in a new tab (target='_blank' rel='noreferrer') and offer one-click Copy on CLI command. Actual: Link opens in same tab leaving the console; CLI snippet has no copy button.

![QA-338 — 40-tablet-license.png](../images/m10/40-tablet-license.png)
![QA-338 — 46-mobile-license.png](../images/m10/46-mobile-license.png)

### Code / API Audit Findings (No UI Screenshot)

- **QA-355** (*Missing Feature*, **High**): No frontend server-state caching layer (`@tanstack/react-query`): 232 `useEffect` fetches, 17 raw `setInterval` polls, and stale `redux-persist` slices

<!-- VISUAL_GALLERY_END -->
