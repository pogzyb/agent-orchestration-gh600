# Mona's Project Pulse agent team

This team uses GitHub Copilot CLI in a Codespace to coordinate four custom agents from `.github/agents/` and build Mona's Project Pulse dashboard.

| Agent | Model | Definition | Responsibility |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) | Coordinates the work, turns the plan into phases, assigns non-overlapping file scopes, runs independent work in parallel where appropriate, integrates the result, and verifies the final dashboard. |
| **Planner** | Claude Opus 5.5 (copilot) | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) | Researches the repository, documentation, dependencies, edge cases, and risks, then creates the implementation plan with file assignments, dependencies, parallel work, and validation expectations. |
| **Designer** | Gemini 3.7 Flash (copilot) | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) | Defines and implements the Project Pulse user experience, including information hierarchy, accessibility, responsive layout, project cards, status badges, priority treatment, spacing, contrast, and polished dashboard styling. |
| **Coder** | GPT-5.5 (copilot) | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) | Implements the assigned dashboard files with clear, testable behavior, explicit errors, and repository-consistent structure. For Project Pulse, the Coder also creates the deterministic `.vscode/launch.json` configuration that serves `app/` and opens `index.html`. |

## How the team works together

1. The **Orchestrator** asks the **Planner** to research the Project Pulse brief and produce an implementation plan.
2. The Orchestrator uses that plan to assign scoped work to the **Designer** and **Coder**, running their work in parallel only when their file scopes and dependencies allow it.
3. The **Designer** establishes the polished, accessible dashboard experience while the **Coder** builds the static application, project data, and runnable launch configuration.
4. The **Orchestrator** integrates and validates the result, confirms that the launch configuration opens `app/index.html`, and reports the final Project Pulse handoff.
