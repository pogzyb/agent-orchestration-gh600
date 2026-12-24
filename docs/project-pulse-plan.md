# Project Pulse implementation plan

## Summary

Build Mona's Project Pulse as a small, static dashboard for contributors. The
dashboard will load project records from `app/project-data.json`, render them
from `app/index.html`, and use `app/styles.css` for a polished, accessible
layout. It should make active projects, owners, current status, recent
activity, priority or risk, and a short contributor-friendly summary easy to
scan. There is no backend, build step, or persistence requirement.

The implementation must use a top-level `projects` array. Every project object
must contain `name`, `owner`, `status`, `recentActivity`, and `priority`.
`index.html` must have the title `Project Pulse` and reference both
`styles.css` and `project-data.json`. The visual structure must include
`.dashboard` and `.project-card` hooks, and the styling must include both
`border-radius` and `box-shadow`.

## Ordered implementation steps

1. **Orchestrator confirms scope and ownership.** Use this plan and the brief
   as the contract. Confirm that the only implementation outputs are
   `app/index.html`, `app/styles.css`, `app/project-data.json`, and
   `.vscode/launch.json`; do not alter unrelated repository files.
2. **Planner establishes the content and integration contract.** Confirm the
   JSON shape, the fields that must be visible in each card, the expected
   static loading approach, and the launch behavior. Identify the validation
   checklist below before implementation begins.
3. **Designer defines the UI direction.** Specify the page hierarchy, card
   anatomy, status and priority treatment, responsive behavior, spacing,
   typography, color contrast, focus states, and empty/error states. The
   Designer records decisions in the handoff to the Coder rather than editing
   another agent's files without agreement.
4. **Coder creates representative data.** Add valid JSON with a top-level
   `projects` array and enough varied records to demonstrate active projects,
   different statuses, owners, recent activity, and priority/risk levels.
   Keep values contributor-friendly and avoid credentials or real sensitive
   information.
5. **Coder implements the document.** Create semantic `app/index.html` with
   the exact `Project Pulse` title, a clear heading and intro, a dashboard
   container using the `.dashboard` hook, and project-card markup using the
   `.project-card` hook. Reference `styles.css` and `project-data.json` using
   relative paths. If data is rendered with JavaScript, keep the rendering
   logic small, deterministic, and resilient to malformed or empty data.
6. **Designer and Coder integrate the styling.** Implement `app/styles.css`
   according to the approved direction. Include readable spacing, responsive
   cards, status/priority affordances, visible keyboard focus, sufficient
   contrast, `border-radius`, and `box-shadow`. Ensure the declared hooks are
   used consistently in the HTML and CSS.
7. **Coder adds the launch configuration.** Create `.vscode/launch.json` as
   strict JSON with no comments. Include a configuration named exactly
   `Run Project Pulse Dashboard`, set its working directory to
   `${workspaceFolder}/app`, serve that directory, and open `index.html` so a
   learner sees the dashboard rather than a directory listing.
8. **Coder performs local integration checks.** Validate JSON and HTML/CSS
   references, then run the configured static server or VS Code launch flow
   from the repository. Check the rendered page at the launch URL. Resolve
   integration issues while preserving the file ownership boundaries.
9. **Designer reviews the integrated result.** Review desktop and narrow
   layouts, hierarchy, contrast, focus behavior, card consistency, and
   readable data presentation. Report only concrete fixes to the Coder.
10. **Orchestrator completes the handoff.** Re-run the validation checklist,
    verify that all four assigned files are present and scoped correctly, and
    document any unresolved issue or assumption for the final handoff.

## File assignments and ownership

| File | Primary owner | Assignment and integration contract |
| --- | --- | --- |
| `app/index.html` | Coder, guided by Designer | Provide the semantic shell, exact `Project Pulse` title, references to `styles.css` and `project-data.json`, `.dashboard`, `.project-card`, accessible labels, and the rendering/error states. Designer supplies the structure and visual requirements; Coder owns the implementation. |
| `app/styles.css` | Designer defines; Coder implements | Define the visual system, responsive layout, readable spacing, status/priority presentation, focus states, `border-radius`, and `box-shadow`. Coder is responsible for the working CSS and for keeping selectors aligned with the HTML. |
| `app/project-data.json` | Coder, with Planner content contract | Contain valid JSON with a top-level `projects` array. Each object must include `name`, `owner`, `status`, `recentActivity`, and `priority`; values should exercise the UI without exposing sensitive data. |
| `.vscode/launch.json` | Coder | Contain strict, comment-free JSON with the exact launch name `Run Project Pulse Dashboard`, working directory `${workspaceFolder}/app`, a server for the app directory, and an `index.html` launch target rather than a directory listing. |

The Planner owns the plan and dependency decisions, the Designer owns the
experience specification and visual review, and the Coder owns the source-file
implementation and technical validation. The Orchestrator owns sequencing,
conflict resolution, integration, and final acceptance. No agent should
silently overwrite another agent's work; changes to a shared file require an
explicit handoff or Orchestrator decision.

## Designer responsibilities

- Define information hierarchy so project name, owner, status, recent
  activity, and priority can be scanned quickly.
- Specify card anatomy, status badges, priority/risk semantics, spacing,
  typography, color usage, responsive breakpoints, and interaction states.
- Ensure semantic structure, readable contrast, keyboard focus visibility, and
  sensible behavior on narrow screens.
- Review the integrated page in the browser and give the Coder actionable,
  bounded corrections.
- Confirm that polish supports the contributor task instead of adding
  unnecessary controls or dependencies.

## Coder responsibilities

- Implement only the four assigned outputs and keep them static and
  deterministic.
- Produce valid project data and render all required fields without assuming
  a backend or framework.
- Keep relative asset/data references correct when the working directory is
  `app/`.
- Implement the `.dashboard` and `.project-card` hooks, including the
  required rounded corners and shadows, while preserving accessibility.
- Create and validate strict `.vscode/launch.json`, including its exact name,
  app working directory, server behavior, and `index.html` target.
- Test the integrated result, report validation evidence, and surface
  browser or local-server limitations instead of masking them.

## Dependencies

- The project brief and this plan precede implementation.
- The Designer's layout and accessibility decisions are an input to the
  Coder's HTML and CSS work.
- `app/project-data.json` must be available before or alongside any client
  rendering that loads it; the document must still show a useful empty/error
  state if loading fails.
- `app/index.html` and `app/styles.css` must agree on class names and relative
  paths.
- `.vscode/launch.json` depends on the final `app/` paths and must be checked
  after the static files exist.
- Browser validation depends on a local static server or the configured VS
  Code launch support; it does not require network services or a package
  install.

## Parallel versus sequential work

The Planner's schema, ownership, and acceptance criteria are sequentially
first: they establish the contract for everyone else. After that contract is
approved, the Designer can work in parallel with the Coder's initial data
draft, because visual decisions and representative content are independent.
The Designer's final HTML/card anatomy must be handed off before the Coder
finalizes the shared `index.html` and `styles.css` integration.

The Coder may implement `project-data.json` and the initial document shell in
parallel only if the agreed field names remain unchanged. Styling can proceed
in parallel with data authoring once the class and semantic contract is
stable. Launch configuration creation is sequential after the app paths and
server approach are known. Browser integration, Designer review, and final
validation are sequential after all four files exist. The Orchestrator
resolves any conflict before validation rather than merging competing
assumptions late.

## Edge cases

- An empty `projects` array should produce a clear, friendly empty state
  rather than a blank page.
- Missing, malformed, or unreachable JSON should produce a readable error
  state and should not leave an unhandled console error as the only feedback.
- Missing optional text should not collapse card layout; required fields
  should be validated or rendered with an explicit fallback.
- Long project names, owner names, activity text, and priority labels must
  wrap without overlapping controls or cards.
- Unknown future status or priority values should remain readable and should
  use a neutral presentation rather than breaking the layout.
- The page must remain usable at narrow viewport widths and at increased text
  sizes, with keyboard focus visible and no color-only dependence for meaning.
- Relative paths must work when served from `app/`; opening the HTML directly
  from a filesystem may block JSON fetches and is not the supported
  integration test.
- The launch flow must open `index.html`, not the app directory index. Avoid
  relying on an external CDN or build step that is unavailable offline.

## Concrete validation expectations

1. Confirm all assigned files exist and no unrelated file was changed.
2. Parse `app/project-data.json` with a JSON parser. Confirm it is an object
   with a top-level `projects` array and that every record has
   `name`, `owner`, `status`, `recentActivity`, and `priority`.
3. Inspect `app/index.html` and confirm the exact `<title>Project Pulse</title>`,
   references to `styles.css` and `project-data.json`, a `.dashboard` hook,
   and project-card markup or a deterministic template that produces
   `.project-card`.
4. Inspect `app/styles.css` and confirm `.dashboard`, `.project-card`,
   `border-radius`, and `box-shadow`, plus responsive and focus styling.
5. Parse `.vscode/launch.json` with a strict JSON parser. Confirm the
   configuration name is exactly `Run Project Pulse Dashboard`, its working
   directory is `${workspaceFolder}/app`, and its server/URL targets
   `index.html` rather than a directory listing.
6. Serve the `app/` directory with a local static server and open the
   configured `index.html` URL. Confirm the page title, project cards, all
   required fields, styles, and data loading appear without console errors.
7. Check an empty-data fixture or temporary test condition, a failed data
   load, long text, narrow viewport, keyboard navigation, and visible
   focus. Restore the assigned files after temporary checks.
8. Record the validation commands/results in the final handoff, including
   any VS Code-specific behavior that could not be exercised in the current
   environment.

## Open questions

- Which concrete project names, owners, and activity examples should appear
  in the initial sample data, and should they represent fictional projects or
  Mona's actual internal projects?
- Should status and priority use a fixed vocabulary (for example, Active,
  At Risk, Blocked, and Low/Medium/High), or should the data remain open to
  future labels?
- Is a client-side fetch/render approach preferred, or should the Coder use
  static card markup while retaining `project-data.json` as the source of
  truth?
- Which local server/debugger type is guaranteed in the target VS Code
  environment, so the launch configuration's server command and browser
  behavior can be tested consistently?
- Is a summary field or filtering/sorting interaction desired in a later
  iteration, or should the first version remain limited to the required
  project fields and static presentation?
