# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate four custom agents that build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks requests into phases, delegates to Planner, Coder, and Designer with explicit file scopes, runs work in parallel only when scopes don't overlap, and verifies the integrated result. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repo and docs, then returns steps, file assignments, dependencies, parallel/sequential work, edge cases, and validation expectations. Writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements code and logic in its assigned files, plus support files such as `.vscode/launch.json` (cwd `${workspaceFolder}/app`, opens `index.html`). Validates before reporting. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, and visual design: polished dashboard, project cards, status badges, priority treatment, responsive layout, and CSS hooks like `.dashboard` and `.project-card`. | `.github/agents/designer.agent.md` |

All agents are forbidden from staging, committing, or pushing; I control git through Copilot CLI prompts.
