# Project Pulse dashboard implementation plan

## Summary

Build Mona's Project Pulse dashboard as a runnable static web application. The implementation should present project status and priority information in a polished, accessible, responsive dashboard, with project records loaded from a local JSON data file.

## Ordered implementation steps

1. **Define the dashboard information model**
   - Coder creates `app/project-data.json` with deterministic project records and fields sufficient for status, priority, and project-card presentation.
   - Designer reviews the proposed fields and can request presentation-oriented fields needed for the dashboard.
   - Dependency: none.

2. **Create the dashboard structure**
   - Coder creates `app/index.html` with semantic dashboard structure, project-card mount points, and references to `styles.css` and the dashboard script/data-loading logic.
   - Designer can contribute the expected HTML structure and accessibility affordances.
   - Dependency: complete step 1 so the markup can match the data shape.

3. **Implement the dashboard visual design**
   - Designer creates or updates `app/styles.css` for a polished dashboard with visible project cards, status badges, priority treatment, readable spacing, responsive behavior, clear typography, and deterministic hooks such as `.dashboard` and `.project-card`.
   - Coder must not change design-only files unless explicitly assigned by the Orchestrator.
   - Dependency: step 2 provides the structure and hooks to style.

4. **Implement dashboard behavior**
   - Coder updates `app/index.html` with deterministic JavaScript to load `app/project-data.json`, render project cards, and handle any assigned filtering or interaction behavior.
   - Coder keeps code explicit and testable and follows existing repository patterns.
   - Dependency: steps 1 and 2; step 3 should provide stable CSS hooks and layout.

5. **Configure runnable preview**
   - Coder creates or updates `.vscode/launch.json` for Project Pulse with strict JSON, `cwd` set to `${workspaceFolder}/app`, and `index.html` opened for the learner instead of a directory listing.
   - Dependency: `app/index.html` exists.

6. **Integrate and validate**
   - Orchestrator verifies that the HTML, CSS, JSON, and launch configuration work together.
   - Coder and Designer address assigned integration issues without overlapping file scopes.
   - Dependency: steps 1-5.

## File assignments

| File | Primary owner | Responsibilities |
| --- | --- | --- |
| `app/project-data.json` | Coder | Define deterministic local project records and a stable JSON shape for rendering. |
| `app/index.html` | Coder | Create semantic dashboard structure and implement assigned data loading/rendering behavior. |
| `app/styles.css` | Designer | Create the polished, responsive dashboard styling and required deterministic CSS hooks. |
| `.vscode/launch.json` | Coder | Create strict launch configuration with `cwd` set to `${workspaceFolder}/app` and open `index.html`. |

## Agent responsibilities

### Designer

- Create a polished dashboard rather than a bare HTML page.
- Establish information hierarchy, visual clarity, responsive behavior, spacing, typography, status/priority treatments, and accessible interaction affordances.
- Use visible project cards and clear status badges.
- Provide stable CSS hooks such as `.dashboard` and `.project-card`.
- Review markup for usability and accessibility and report design decisions and validation recommendations.

### Coder

- Create and maintain the assigned application data and code files.
- Keep data and rendering logic deterministic and explicit.
- Implement local JSON loading and project-card rendering in the assigned scope.
- Create `.vscode/launch.json` when assigned and follow strict-JSON and Project Pulse launch requirements.
- Validate behavior and report changes, validation performed, and remaining risk.
- Do not change design-only files unless explicitly assigned.

### Orchestrator

- Parse this plan into phased assignments with explicit file ownership.
- Keep overlapping file scopes in separate phases.
- Verify the integrated result and surface blockers.

## Dependencies

- `app/index.html` depends on the data shape in `app/project-data.json`.
- `app/styles.css` depends on the dashboard structure and CSS hooks established in `app/index.html`, but the Designer and Coder should coordinate the intended structure before implementation.
- Dashboard behavior in `app/index.html` depends on the final project-data shape.
- `.vscode/launch.json` depends on `app/index.html` existing and must use `${workspaceFolder}/app` as `cwd`.
- Integration validation depends on all four assigned files being complete.

## Parallel work decisions

### Can run in parallel

- After the project-data fields and intended dashboard structure are agreed, Designer can create `app/styles.css` while Coder creates `app/project-data.json`.
- Coder and Designer can review the plan and prepare independent recommendations or files only when their assigned scopes do not overlap.
- Launch-configuration work can proceed once `app/index.html` exists; it can run in parallel with final visual polish only if Coder is not modifying Designer-owned CSS.

### Must run sequentially

- The project-data shape should be settled before Coder finalizes rendering against it.
- `app/index.html` structure should exist before Designer finalizes CSS selectors and layout.
- Designer styling and Coder HTML behavior should not be concurrently edited in the same file; once ownership and structure are agreed, phases should keep those scopes separate.
- `.vscode/launch.json` should be created or finalized after `app/index.html` is present.
- Integrated validation must follow completion of the assigned files.

## Validation expectations

- Confirm `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist.
- Validate that `app/project-data.json` is valid JSON and that `app/index.html` can load and render its project records deterministically.
- Verify there are no broken local references or console errors in the dashboard.
- Verify visible project cards, status badges, priority treatment, readable spacing, and dashboard CSS hooks such as `.dashboard` and `.project-card`.
- Check responsive layout at narrow and wide viewport widths.
- Check keyboard navigation and semantic structure, visible focus where interactive controls are present, sufficient contrast, readable text, and accessible labels/status information.
- Verify `.vscode/launch.json` is strict JSON, uses `${workspaceFolder}/app` as `cwd`, and opens `index.html` rather than presenting a directory listing.
- Validate the integrated app through the configured launch method and by opening/directly serving `app/index.html` if the launch method is unavailable.

## Open questions

- Confirm whether the exercise requires additional interactions such as filtering or sorting, or only project-card rendering.
- Confirm the preferred project fields and sample record count if they are not specified by the exercise.
