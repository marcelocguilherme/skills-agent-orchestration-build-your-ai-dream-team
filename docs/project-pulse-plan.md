# Project Pulse implementation plan

## Summary

Project Pulse is a static, single-page dashboard for Mona's team. It shows one card per project with the name, owner, status, priority, recent activity, a short summary and progress. The data comes from `app/project-data.json` and is rendered by a small inline script in `app/index.html`. `app/styles.css` gives it a polished, responsive, accessible look. `.vscode/launch.json` adds a **Run Project Pulse Dashboard** configuration that serves `app/` with `python3 -m http.server 5500` and opens `http://localhost:<port>/index.html`, so you see the dashboard and not a directory listing.

The Step 3 checks in `.github/workflows/3-step.yml` look for these keyphrases:

- **`app/index.html`:** `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`
- **`app/styles.css`:** `.dashboard`, `.project-card`, `border-radius`, `box-shadow`
- **`app/project-data.json`:** `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`, and the file must pass `python3 -m json.tool`
- **`.vscode/launch.json`:** `Run Project Pulse Dashboard`, `index.html`, and the file must pass `python3 -m json.tool`

Because the checks read `app/index.html` directly, the rendering JavaScript must be **inline in `app/index.html`**. Do not create a separate `app.js`.

Each file has exactly one owner. The Orchestrator coordinates and does not implement. Nobody stages, commits, or pushes; the learner handles git.

## File assignments

| File | Owner agent | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Page structure, the "Project Pulse" title, the `styles.css` link, an inline script that fetches `project-data.json` and renders `.project-card` elements, and loading/error/empty states |
| `app/styles.css` | Designer | All visual design: the `.dashboard` layout, `.project-card` styling (with `border-radius` and `box-shadow`), status and priority badges, progress bar, responsive grid, focus styles, reduced-motion support |
| `app/project-data.json` | Coder | Strict JSON with a top-level `projects` array of 5–6 sample projects that cover every status and priority value |
| `.vscode/launch.json` | Coder | Strict JSON with no comments, a **Run Project Pulse Dashboard** configuration, cwd `${workspaceFolder}/app`, and `serverReadyAction` opening `http://localhost:%s/index.html` |

Out of scope for this phase: `docs/final-handoff.md` (Step 4), `README.md`, `.github/**`, `scripts/**`, `.vscode/tasks.json`.

## Designer responsibilities

- Own `app/styles.css` and edit no other file.
- Style **only** the classes and `data-*` hooks in the shared contract below. If a new hook is needed, ask the Orchestrator so the Coder can add it.
- Required selectors and properties:
  - `.dashboard`
  - `.project-card`
  - `border-radius` and `box-shadow` on cards
- Visual work:
  - Header with a clear title and subtitle.
  - Status summary strip.
  - Card grid with readable spacing and a system font stack (no external fonts or CDNs).
- Status badges: one distinct colour per `data-status` value, plus a neutral style for `unknown`. The badge text is the label, so the meaning never relies on colour alone.
- Priority: a clear visual difference between `high`, `medium` and `low`, for example a coloured left border or accent on `.project-card[data-priority="high"]` plus a priority badge.
- Responsive layout: a CSS grid such as `repeat(auto-fill, minmax(280px, 1fr))`. Use a single column at ≤ 480px with no horizontal scrolling at 360px wide.
- Accessibility:
  - Text and badge contrast of at least 4.5:1.
  - A visible `:focus-visible` style.
  - `@media (prefers-reduced-motion: reduce)` turns off hover and transition motion.
  - Readable base font size (at least 16px).
- Style the state message (`.dashboard__message[data-state="loading|error|empty"]`) and missing values (`[data-missing="true"]`).
- In Phase 2, review the Coder's markup against the CSS and report any mismatches. Fix problems in `app/styles.css` only.

## Coder responsibilities

- Own `app/index.html`, `app/project-data.json` and `.vscode/launch.json`. Do not edit `app/styles.css`.
- `app/index.html`:
  - `<!doctype html>`, `<html lang="en">`, `<meta charset>`, `<meta name="viewport">`.
  - `<title>Project Pulse</title>` and an `<h1>` that says exactly "Project Pulse".
  - `<link rel="stylesheet" href="styles.css">`.
  - An inline `<script>` that calls `fetch("project-data.json", { cache: "no-store" })`, validates the response, and renders the cards using the exact contract markup.
  - Read fields by their literal names (`project.status`, `project.priority`, `project.recentActivity`, …) so the keyphrases appear in the source.
  - Build the DOM with `textContent` or `createElement` and never put data into `innerHTML`.
  - Map status and priority values to display labels. Normalise unknown or missing values as described under Edge cases.
  - Update the summary counts per status.
  - Show loading, error and empty states in `.dashboard__message`.
- `app/project-data.json`: follow the schema below exactly, with 5–6 projects, every status and every priority used at least once, and one project that tests long text.
- `.vscode/launch.json`: create it to match the Launch configuration section below.
- Run the validation commands (see Validation expectations) and report the results, because the Designer and Orchestrator have no execute tool.

## Shared contract

### JSON schema (`app/project-data.json`)

```json
{
  "lastUpdated": "2026-12-04",
  "projects": [
    {
      "id": "pulse-api",
      "name": "Pulse API",
      "owner": "Mona",
      "status": "on-track",
      "priority": "high",
      "recentActivity": "Merged pagination PR and closed 3 issues",
      "summary": "Contributor-friendly one or two sentence description.",
      "progress": 72,
      "lastUpdated": "2026-12-02"
    }
  ]
}
```

| Field | Type | Required | Allowed values / notes |
| --- | --- | --- | --- |
| `projects` | array | yes (top level) | May be empty |
| `id` | string | yes | Unique and kebab-case. Used for `aria-labelledby` ids |
| `name` | string | yes | Card heading |
| `owner` | string | yes | Person or team |
| `status` | string | yes | `on-track` \| `at-risk` \| `blocked` \| `completed` |
| `priority` | string | yes | `high` \| `medium` \| `low` |
| `recentActivity` | string | yes | One short sentence |
| `summary` | string | optional | Short and contributor-friendly |
| `progress` | integer | optional | 0–100. Clamp to this range when rendering |
| `lastUpdated` | string | optional | ISO date `YYYY-MM-DD` |

Display labels:

| Field | Value | Label |
| --- | --- | --- |
| Status | `on-track` | On track |
| Status | `at-risk` | At risk |
| Status | `blocked` | Blocked |
| Status | `completed` | Completed |
| Status | anything else | Unknown (stored as `unknown`) |
| Priority | `high` | High |
| Priority | `medium` | Medium |
| Priority | `low` | Low |
| Priority | anything else | Unspecified (stored as `unknown`) |

### HTML structure and CSS hooks (`app/index.html` → `app/styles.css`)

```html
<body>
  <main class="dashboard" aria-labelledby="dashboard-title">
    <header class="dashboard__header">
      <h1 id="dashboard-title" class="dashboard__title">Project Pulse</h1>
      <p class="dashboard__subtitle">…</p>
      <p class="dashboard__updated">Last updated <time datetime="…">…</time></p>
    </header>

    <section class="dashboard__summary" aria-label="Status summary">
      <ul class="summary-list">
        <li class="summary-stat" data-status="on-track">
          <span class="summary-stat__count">3</span>
          <span class="summary-stat__label">On track</span>
        </li>
        <!-- one per status -->
      </ul>
    </section>

    <p class="dashboard__message" role="status" aria-live="polite" data-state="loading">Loading projects…</p>

    <ul class="project-grid" aria-label="Projects">
      <li class="project-grid__item">
        <article class="project-card" data-status="on-track" data-priority="high" aria-labelledby="project-pulse-api">
          <header class="project-card__header">
            <h2 id="project-pulse-api" class="project-card__name">Pulse API</h2>
            <span class="status-badge" data-status="on-track">On track</span>
          </header>
          <p class="project-card__summary">…</p>
          <dl class="project-card__meta">
            <div class="project-card__row"><dt>Owner</dt><dd class="project-card__owner">Mona</dd></div>
            <div class="project-card__row"><dt>Priority</dt><dd><span class="priority-badge" data-priority="high">High</span></dd></div>
            <div class="project-card__row"><dt>Recent activity</dt><dd class="project-card__activity">…</dd></div>
            <div class="project-card__row"><dt>Last updated</dt><dd><time datetime="2026-12-02">Dec 2, 2026</time></dd></div>
          </dl>
          <div class="project-card__progress">
            <span class="project-card__progress-label" id="progress-pulse-api">Progress 72%</span>
            <progress class="progress-bar" max="100" value="72" aria-labelledby="progress-pulse-api"></progress>
          </div>
        </article>
      </li>
    </ul>
  </main>
</body>
```

Hook rules:

- **`data-status`** on `.project-card`, `.status-badge` and `.summary-stat` takes one of the four status values or `unknown`.
- **`data-priority`** on `.project-card` and `.priority-badge` takes `high`, `medium`, `low` or `unknown`.
- **`.dashboard__message`** has `data-state` set to `loading`, `error`, `empty` or `ready`. With `ready` the element is hidden using the `hidden` attribute.
- **`data-missing="true"`** goes on any `<dd>` or `<span>` that shows a fallback value.
- **Optional fields:** leave out `.project-card__summary`, the progress block or the Last updated row when that field is absent.

### Launch configuration (`.vscode/launch.json`)

Strict JSON with no comments and no trailing commas:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Project Pulse Dashboard",
      "type": "node-terminal",
      "request": "launch",
      "command": "python3 -m http.server 5500",
      "cwd": "${workspaceFolder}/app",
      "env": { "PYTHONUNBUFFERED": "1" },
      "serverReadyAction": {
        "pattern": "Serving HTTP on .* port ([0-9]+)",
        "uriFormat": "http://localhost:%s/index.html",
        "action": "openExternally"
      }
    }
  ]
}
```

## Ordered implementation steps / phases

1. **Phase 0 – Plan (Planner, done):** this document and its contract.
2. **Phase 1 – Build (parallel):**
   - **Coder, part A:** `app/project-data.json`, written first because the script depends on its field names.
   - **Coder, part B:** `app/index.html`, with the markup and rendering script following the contract exactly.
   - **Coder, part C:** `.vscode/launch.json`.
   - **Designer:** `app/styles.css`, styled against the contract markup, not against the Coder's output.
3. **Phase 2 – Integration review (sequential):**
   - **Designer:** reads the finished `app/index.html` and fixes any selector mismatches in `app/styles.css` only.
   - **Coder:** fixes any markup or hook problems the Designer reports, in `app/index.html` only.
4. **Phase 3 – Validation (Coder runs the commands; the Orchestrator verifies):** run every check in Validation expectations and report pass/fail. Then the learner runs **Run Project Pulse Dashboard** by hand.
5. **Phase 4 – Report:** the Orchestrator summarises the files changed, the validation results and any remaining risks to the learner. The learner does the git work.

## Dependencies between steps

- Phase 1 depends on Phase 0. The contract is what makes parallel work safe.
- Within the Coder's work, the rendering script in `app/index.html` depends on the schema of `app/project-data.json`. Both are set by the contract, and one agent owns both, so the order is A, then B.
- `.vscode/launch.json` depends only on `app/index.html` being at `app/index.html` (cwd and URL). It can be written at any point in Phase 1.
- `app/styles.css` depends on the contract's class and `data-*` names, not on the finished HTML.
- Phase 2 depends on both halves of Phase 1 being finished.
- Phase 3 depends on Phase 2. The manual launch check depends on all four files.

## Parallel work decisions

- **Parallel:** Designer (`app/styles.css`) and Coder (`app/index.html`, `app/project-data.json`, `.vscode/launch.json`) in Phase 1.
  - **Why it's safe:** no two agents touch the same file, and the only link between them (class names and `data-*` values) is fixed in this plan.
- **Sequential within the Coder's work:** data first, then HTML, then launch.json, so the script matches the real data. Launch.json is independent and can come at any point.
- **Sequential:** Phase 2 integration review, because it needs the finished outputs from both agents. If both agents need fixes, run them in turn (Designer, then Coder, then Designer again if needed) so the review never happens on half-changed files.
- **Sequential:** Phase 3 validation, because it needs the integrated files.
- **Not delegated in parallel:** any change to the contract. If either agent needs a new hook or field, the Orchestrator updates the contract first and then hands it to both agents.

## Edge cases

- **Opened via `file://`:** `fetch` is blocked by most browsers. The script catches the failure and sets `.dashboard__message[data-state="error"]` with "Could not load project-data.json. Open the dashboard with the **Run Project Pulse Dashboard** launch configuration." Do not add hidden fallback data.
- **Network or HTTP error:** treat a response with `!response.ok` as an error and include the status code in the message.
- **Bad JSON:** catch the parse error and show the error state. Log the details with `console.error`.
- **No `projects` array, or it isn't an array:** show the error state ("Project data is missing a projects list.").
- **Empty `projects`:** `data-state="empty"` with "No projects to show yet." The summary counts show 0.
- **Unknown `status` or `priority`:** normalise to `unknown` with the labels "Unknown" or "Unspecified". Never put the raw value into a class name.
- **Missing or blank required fields:**
  - `name` → "Untitled project"
  - `owner` → "Unassigned"
  - `recentActivity` → "No recent activity"
  - Each fallback gets `data-missing="true"`.
- **Missing `id`:** generate a stable id from the array index (`project-0`) so `aria-labelledby` stays unique.
- **`progress` out of range or not a number:** clamp to 0–100, or leave out the progress block when it isn't a number.
- **Invalid `lastUpdated`:** leave out the row instead of showing "Invalid Date".
- **Long names or activity text:** the CSS uses `overflow-wrap: anywhere` and nothing overflows the card.
- **Untrusted text:** render with `textContent` only, which protects against XSS from the data.
- **Port 5500 in use:** the server fails to start. Note this in the handoff (stop the earlier server or change the port in the command).
- **Python buffers output:** `PYTHONUNBUFFERED=1` makes the "Serving HTTP" line appear so `serverReadyAction` fires.
- **Codespaces:** `localhost:5500` is opened through VS Code port forwarding.

## Validation expectations

Run these from the repo root (the Coder runs them and reports the output):

1. `python3 -m json.tool app/project-data.json >/dev/null` exits with 0.
2. `python3 -m json.tool .vscode/launch.json >/dev/null` exits with 0, which proves strict JSON with no comments or trailing commas.
3. `grep -i` finds each of these in the named file:
   - **`app/index.html`:** `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`
   - **`app/styles.css`:** `.dashboard`, `.project-card`, `border-radius`, `box-shadow`
   - **`app/project-data.json`:** `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`
   - **`.vscode/launch.json`:** `Run Project Pulse Dashboard`, `index.html`, `${workspaceFolder}/app`, `http://localhost:%s/index.html`
4. Schema check with Python: every project has all five required fields, `status` and `priority` use allowed values, and `id` values are unique.
5. Serve check: `cd app && python3 -m http.server 5500` in the background. Then `curl -sf http://localhost:5500/index.html | grep -i "Project Pulse"` and `curl -sf http://localhost:5500/project-data.json` both succeed. Stop the server afterwards.
6. Manual run (learner): **Run and Debug → Run Project Pulse Dashboard**. The browser opens `/index.html` and shows the title, summary and one `.project-card` per project, not a directory listing.
7. Responsive check: in DevTools at 360px, 768px and 1280px wide, the grid has one, two and three or more columns. There is no horizontal scroll and badges don't overlap.
8. Accessibility check:
   - One `<h1>`, then a `<h2>` per card.
   - `lang="en"` is set.
   - Badges carry text labels.
   - Contrast is at least 4.5:1 (DevTools or Lighthouse).
   - The state message uses `role="status"`.
   - Focus is visible.
   - With reduced motion turned on, there are no transitions.
   - Lighthouse Accessibility score of 90 or more is a recommended target.
9. Error-state check: opening `app/index.html` via `file://` shows the friendly error message, not a blank page.
10. Do **not** use `scripts/validate-exercise.sh` as a pass/fail gate. It checks the template and fails on purpose once learner files are committed.

## Open questions

1. Should the `file://` case also show fallback data embedded in `index.html`? The recommendation is **no**: it duplicates the data and hides launch problems.
2. Should "active" be its own status? The plan treats every status except `completed` as active and uses `on-track`, `at-risk`, `blocked` and `completed`.
3. Is `node-terminal` acceptable as the launch `type`? It is built into VS Code through js-debug and needs no extension. If js-debug is turned off, a fallback is the `debugpy` launch type with `"module": "http.server"`, `"args": ["5500"]` and the same `serverReadyAction`, but that needs the Python extension.
4. Should `recentActivity` stay a single string, or become an array of dated entries later? The plan keeps it a string for simplicity.
5. Should the light theme also get a `prefers-color-scheme: dark` variant? This is optional and up to the Designer if time allows.
