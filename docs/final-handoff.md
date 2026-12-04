# Project Pulse final handoff

## Team and roles

- **Orchestrator**: coordinated the phases, assigned the files and checked the results. It did not write any code.
- **Planner**: wrote `docs/project-pulse-plan.md`.
- **Designer**: owns `app/styles.css`.
- **Coder**: owns `app/index.html`, `app/project-data.json` and `.vscode/launch.json`, and ran the validation commands.

## Files delivered

- `app/index.html`: the dashboard markup. An inline script fetches `project-data.json` and builds the project cards. It has loading, error and empty states. It uses only `textContent` to render data, so project text is never parsed as HTML.
- `app/styles.css`: the `.dashboard` layout, `.project-card` styling, status and priority badges, a responsive grid, `:focus-visible` outlines and `prefers-reduced-motion` handling.
- `app/project-data.json`: 6 projects that cover all 4 statuses (on-track, at-risk, blocked, completed) and all 3 priorities (high, medium, low). It also has a project with long text and one project (`community-contributor-guide`) with no `lastUpdated`.
- `.vscode/launch.json`: the "Run Project Pulse Dashboard" launch configuration.

## Dashboard validation results

All checks were run from the repository root on 2026-12-04.

| # | Check | Result |
|---|-------|--------|
| 1 | `python3 -m json.tool app/project-data.json` | PASS (exit 0) |
| 2 | `python3 -m json.tool .vscode/launch.json` | PASS (exit 0) |
| 3 | `grep -iF` keyphrases: 7 in `app/index.html`, 4 in `app/styles.css`, 6 in `app/project-data.json`, 4 in `.vscode/launch.json` | PASS (21/21 found) |
| 4 | Python schema check of `app/project-data.json`: required strings, allowed status and priority values, unique ids, all statuses and priorities used, `progress` 0–100, `lastUpdated` in YYYY-MM-DD format | PASS (6 projects, no errors) |
| 5 | `python3 -m http.server 5500` in `app/`, then `curl -sf` for `index.html` (contains "Project Pulse"), `styles.css` and `project-data.json` | PASS (port 5500 was free; server stopped by PID afterwards) |
| 6 | Browser or JS runtime checks | Skipped (not required) |

No failures.

## How to run

1. Open the **Run and Debug** panel and choose **"Run Project Pulse Dashboard"** (defined in `.vscode/launch.json`).
2. This serves `app/` on port 5500 and opens `http://localhost:5500/index.html`.
3. If you open `index.html` directly with `file://`, the browser blocks the data fetch, and the dashboard shows a friendly error message instead of the projects.
4. If port 5500 is already in use, stop the other server or change the port in `.vscode/launch.json`.
5. In Codespaces, port 5500 is forwarded automatically. Open the forwarded URL if the browser does not open by itself.

## Manual checks still to do by the learner

- Check the layout in a browser at 360px, 768px and 1280px widths.
- Run Lighthouse and confirm an accessibility score of 90 or higher.
- Confirm the text and badges have enough color contrast.
- Turn on reduced motion in your OS or browser and confirm animations are turned off.
- Open the page with `file://` and confirm the error state appears.

## Learner handoff

- You control git. Review the diff (`git diff`), then stage, commit and push using Copilot CLI prompts. No agent has staged, committed or pushed anything.
- `scripts/validate-exercise.sh` is a helper only. It does not decide whether the exercise passes or fails.
