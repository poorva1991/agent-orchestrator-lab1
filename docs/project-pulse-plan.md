# Project Pulse implementation plan

## Goal

Build a polished, accessible static dashboard that lets Mona's contributors scan active projects, owners, status, recent activity, and priority/risk at a glance. Opening the dashboard should show the Project Pulse page and project cards, not a server directory listing.

## File assignments

| Owner | File | Scope |
| --- | --- | --- |
| Coder | `app/index.html` | Create the semantic page with the exact title `Project Pulse`, a `.dashboard` container, and a visible `.project-card` for each entry in the JSON `projects` array. Link `styles.css`; load `project-data.json` and render each project's `name`, `owner`, `status`, `recentActivity`, and `priority` using browser-native JavaScript. Include readable loading, empty, and fetch-error states. Use accessible headings, meaningful labels, and status text that does not rely on color alone. |
| Designer | `app/styles.css` | Define the visual hierarchy, typography, color and status/priority treatments, spacing, responsive layout, and keyboard-visible focus states. Style `.dashboard` and `.project-card`; use clear badge treatments, rounded corners (`border-radius`), and restrained depth (`box-shadow`). Keep contrast and readability accessible at narrow and wide viewport sizes. |
| Coder | `app/project-data.json` | Supply representative, contributor-friendly project data under a top-level `projects` array. Every project object must include `name`, `owner`, `status`, `recentActivity`, and `priority`; use consistent, human-readable status and priority values that the UI can display directly. |
| Coder | `.vscode/launch.json` | Add strict JSON configuration named `Run Project Pulse Dashboard`. Serve from `${workspaceFolder}/app` using `python3 -m http.server 5500`, and configure `serverReadyAction` to open `http://localhost:%s/index.html`. This ensures the browser opens the dashboard itself. |

Designer owns the stylesheet and design decisions; Coder owns the page, data, and runnable configuration. The Orchestrator coordinates the shared interface and integration and does not take over either implementation scope.

## Dependencies and work order

1. **Agree on the contract first (Orchestrator, then both specialists).** Confirm the required JSON fields, displayable status/priority values, HTML semantics, and shared CSS hooks (at minimum `.dashboard` and `.project-card`, plus any badge/state hooks). This avoids mismatches while keeping file ownership separate.
2. **Work in parallel after the contract is agreed.** Designer can implement `app/styles.css` while Coder prepares `app/project-data.json` and `.vscode/launch.json`. These files have no implementation dependency on one another once their contracts are fixed. Coder can also draft the page structure against the agreed hooks and schema in this phase; final integration must use the delivered stylesheet and JSON.
3. **Integrate and verify sequentially.** Coder completes or adjusts `app/index.html` to consume the JSON and match the stylesheet hooks. Then Coder and Orchestrator check the complete page and launch flow together. Resolve any markup/style or data/rendering mismatch before handoff.

The only application dependency is a modern browser with native HTML, CSS, JavaScript, and `fetch`; no package manager or third-party library is needed. Previewing requires Python 3's standard-library HTTP server, invoked by the VS Code launch configuration.

## Implementation phases

1. **Phase 1 — Agree the shared contract (Orchestrator, then Designer and Coder).** Confirm the five required project-data fields, consistent display values for status and priority, semantic HTML structure, accessible labels, loading/empty/error behavior, and shared CSS hooks including `.dashboard`, `.project-card`, and badge/state classes. Record this contract before implementation so responsibilities remain unchanged.
2. **Phase 2 — Build independent assets in parallel (Designer and Coder).** The Designer creates `app/styles.css` with the dashboard and card hierarchy, responsive layout, badge and status/priority treatments, `border-radius`, restrained `box-shadow`, readable contrast, and keyboard-visible focus states. In parallel, the Coder prepares `app/project-data.json` with representative projects that contain every required field and creates strict `.vscode/launch.json` configured to serve `app` on port 5500 and open `http://localhost:%s/index.html`. No implementation block waits on the stylesheet or JSON once the contract is fixed.
3. **Phase 3 — Draft and integrate the page sequentially (Coder).** Draft `app/index.html` with the exact `Project Pulse` title, semantic heading, linked `styles.css`, `.dashboard` container, native-JavaScript `fetch` loading, and rendering hooks for each project's name, owner, status, recent activity, and priority. After the Designer and Coder data/style work is complete, finish the page integration against the delivered JSON schema and stylesheet rather than leaving placeholder or mismatched hooks.
4. **Phase 4 — Integrate and review together (Coder and Orchestrator).** Check the markup, stylesheet, JSON, and launch configuration end to end. Resolve any contract mismatch, missing state, accessibility issue, or rendering problem before validation; the Orchestrator may coordinate fixes but does not take ownership of Designer or Coder files.
5. **Phase 5 — Validate data and markup (Coder).** Confirm all four assigned files exist and validate both JSON files with the strict JSON tooling. Check that `projects` is the top-level array and every project has five non-empty fields, then inspect the page for all required rendering and state behavior.
6. **Phase 6 — Run the browser smoke test (Coder and Orchestrator).** Launch **Run Project Pulse Dashboard** in VS Code, verify that it opens `/index.html` rather than a directory listing, confirm cards and every required field appear, and exercise narrow and wide layouts for usability and keyboard focus. Stop the HTTP preview server after the smoke test and keep the implementation scope limited to the four assigned application files.

## Validation expectations

- Confirm all four assigned files exist and that `app/project-data.json` parses as JSON (for example, `python3 -m json.tool app/project-data.json`).
- Check that the JSON root contains `projects`, and each project has all five required fields with non-empty, readable values.
- Inspect `app/index.html` for the exact `Project Pulse` title, stylesheet link, JSON loading logic, semantic page heading, `.dashboard`, and `.project-card` rendering. Confirm status, recent activity, and priority are visibly rendered for every project, with loading, empty, and error behavior.
- Inspect `app/styles.css` for `.dashboard` and `.project-card`, polished card/badge styling including `border-radius` and `box-shadow`, responsive behavior, readable contrast, and visible keyboard focus.
- Validate `.vscode/launch.json` with `python3 -m json.tool .vscode/launch.json`; confirm it is comment-free strict JSON, has the exact launch name, serves from the `app` working directory on port 5500, and opens `http://localhost:%s/index.html`.
- Run **Run Project Pulse Dashboard** in VS Code. Verify the browser opens the Project Pulse page (not a directory listing), cards and all required fields appear, the JSON request succeeds, and the layout remains usable at narrow and wide widths. Stop the preview server after the smoke test.
