# Project Pulse Implementation Plan

## Summary

Implement a lightweight static Project Pulse dashboard for Mona's team. The dashboard will present project cards with names, owners, statuses, recent activity, and priority levels using `app/project-data.json` as the data source.

The implementation will produce:

- `app/index.html`: dashboard markup and JavaScript rendering
- `app/styles.css`: polished, responsive, accessible visual design
- `app/project-data.json`: structured project data
- `.vscode/launch.json`: local preview configuration named **Run Project Pulse Dashboard**

The Orchestrator will coordinate the Planner, Designer, and Coder. The Designer owns visual and accessibility decisions; the Coder implements the assigned application and launch files. Git operations remain with the learner.

## Implementation phases

### Phase 1: Confirm the implementation contract

**Owner:** Orchestrator and Planner

1. Confirm the dashboard requirements from `.github/project-pulse-brief.md` and the exercise steps.
2. Establish the shared HTML/CSS/data contract:
   - `app/index.html` must include the exact title "Project Pulse".
   - The dashboard container must use the `.dashboard` class.
   - Each rendered project card must use the `project-card` class.
   - Project data will use a top-level `projects` array.
   - Required project fields are `name`, `owner`, `status`, `recentActivity`, and `priority`.
3. Confirm that the app is a framework-free static dashboard with no external dependencies.

**Exit condition:** The team has a stable file boundary and one agreed set of CSS hooks and JSON field names.

### Phase 2: Create the design direction

**Owner:** Designer

**Primary file:** `app/styles.css`

**Responsibilities:**

- Define a clear dashboard information hierarchy and contributor-friendly layout.
- Create visible project cards using `.project-card`.
- Style the main `.dashboard` container and responsive project grid.
- Add status badges and visually distinct, readable priority treatments.
- Use rounded corners, shadows, readable typography, and consistent spacing.
- Add responsive layouts for narrow mobile screens and wider desktop screens.
- Preserve accessibility through sufficient contrast, semantic support, clear status labels, and no reliance on color alone.
- Include `border-radius`, `box-shadow`, and the exact `.dashboard` and `.project-card` selectors.
- Keep styling deterministic and avoid decorative effects that reduce readability.

**Required handoff:** Record the CSS class contract for the Coder, especially `.dashboard`, `.project-card`, status badge classes, and any priority-related hooks.

### Phase 3: Create the project data

**Owner:** Coder

**Primary file:** `app/project-data.json`

**Responsibilities:**

- Create valid strict JSON.
- Add a top-level `projects` array.
- Include several representative projects so the dashboard is visibly populated.
- Give every project these fields:
  - `name`
  - `owner`
  - `status`
  - `recentActivity`
  - `priority`
- Use deterministic text and recognizable values, such as Active, At Risk, or Planning for status and High, Medium, or Low for priority.
- Do not add a data dependency outside the required static JSON file.

**Exit condition:** `python3 -m json.tool app/project-data.json` succeeds and every entry contains all required fields.

### Phase 4: Implement the dashboard page

**Owner:** Coder, with Designer-provided styling contract

**Primary file:** `app/index.html`

**Responsibilities:**

- Include the exact text "Project Pulse" in a clear page heading.
- Reference `styles.css` with a stylesheet link.
- Reference `project-data.json` by loading it relative to `index.html`.
- Use semantic elements and a main `.dashboard` container.
- Fetch and render the `projects` array in JavaScript.
- Render a visible card for every project using the `project-card` class.
- Display project name, owner, status, `recentActivity`, and priority.
- Use text content rather than unsafe or unnecessary HTML construction.
- Provide a useful loading state and an explicit error state if the data cannot be loaded.
- Use the CSS hooks supplied by the Designer.
- Keep behavior usable when served locally through HTTP.

**Dependency:** The HTML implementation must be completed after the JSON field contract is confirmed and while following the Designer's CSS class contract.

### Phase 5: Create the VS Code launch configuration

**Owner:** Coder

**Primary file:** `.vscode/launch.json`

**Responsibilities:**

- Create strict JSON without comments.
- Add a configuration named exactly **Run Project Pulse Dashboard**.
- Set `cwd` to `${workspaceFolder}/app`.
- Run `python3 -m http.server 5500`.
- Add `serverReadyAction` so the configuration opens `http://localhost:%s/index.html`.
- Use an external browser action and a server-ready pattern that matches the Python HTTP server port output.
- Ensure the launch target is `index.html`, not the app directory or server root.

**Exit condition:** The launch file parses as JSON, names the exact launch configuration, uses port 5500, and opens the dashboard frontend.

### Phase 6: Integrate and validate

**Owner:** Orchestrator

**Responsibilities:**

1. Review `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` together.
2. Resolve mismatches between CSS hooks, HTML markup, JSON fields, and launch behavior.
3. Confirm no unrelated repository files were modified.
4. Record validation results and any unresolved limitation.
5. Leave Git staging and commits to the learner.

## File assignments

| File | Owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Dashboard structure, data loading, project-card rendering, required title and field output |
| `app/styles.css` | Designer | Information hierarchy, responsive layout, badges, `.dashboard`, `.project-card`, polished visual style |
| `app/project-data.json` | Coder | Valid JSON data under `projects`, with required project fields |
| `.vscode/launch.json` | Coder | Strict JSON launch configuration serving `app/` and opening `index.html` |

The Designer should provide design direction and CSS implementation without taking ownership of application data or launch configuration. The Coder should implement markup and behavior without changing the agreed visual contract outside `app/index.html`, except for explicitly assigned integration fixes.

## Designer responsibilities

- Design a polished dashboard rather than a bare page.
- Establish visual hierarchy for the title, project owner, status, recent activity, and priority.
- Use project cards and status/priority affordances.
- Ensure readable spacing and contrast.
- Produce a responsive layout.
- Use `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- Account for keyboard and screen-reader usability through semantic markup guidance.
- Report design decisions and validation recommendations.

## Coder responsibilities

- Implement the static dashboard files within the assigned scope.
- Keep JavaScript control flow simple and explicit.
- Render project cards from `app/project-data.json`.
- Create strict, valid JSON for project data and `.vscode/launch.json`.
- Configure the launch command as `python3 -m http.server 5500`.
- Set the launch working directory to `${workspaceFolder}/app`.
- Open `http://localhost:%s/index.html` instead of a directory listing.
- Validate JSON parsing and file integration.
- Report changes, validation results, and remaining risks.

## Dependencies

- `app/index.html` depends on the data field contract from `app/project-data.json`.
- `app/index.html` depends on CSS hooks and responsive behavior from `app/styles.css`.
- `.vscode/launch.json` depends on `app/index.html` existing and on the fixed `5500` preview port.
- Browser integration validation depends on all four implementation files.
- Final validation depends on successful JSON parsing and successful local launch.

No file requires a build system or package installation.

## Parallel work decisions

### Parallel work

- The Designer may work on `app/styles.css` while the Coder creates `app/project-data.json`.
- The Coder may prepare the `.vscode/launch.json` configuration while visual styling and data drafting proceed.
- A skeleton of `app/index.html` may begin once the required field names and CSS hook names are fixed.
- The Designer and Coder may prepare independent validation notes in parallel.

The work is parallel only where file scopes do not overlap.

### Sequential work

- Finish the shared HTML/CSS/JSON contract before final HTML integration.
- Complete `app/project-data.json` and `app/styles.css` before final card rendering and integration adjustments.
- Complete `app/index.html` before final launch and browser validation.
- Complete all four files before running the integrated dashboard.
- Run launch validation only after `.vscode/launch.json` and `app/index.html` are both complete.

## Edge cases to handle

- Prevent duplicate or missing project fields.
- Avoid a server directory listing: the launch URL must end in `/index.html`.
- Avoid local-file restrictions: load the dashboard through the HTTP server, not `file://`.
- Show an explicit fetch or rendering error instead of silently leaving a blank dashboard.
- Preserve card readability on 375px, tablet, and desktop widths.
- Do not rely only on color to communicate status or priority.
- Use empty or fallback text where sample data is incomplete.
- Keep JSON free of comments and trailing commas.
- Confirm the launch server pattern reliably matches port `5500`.
- Preserve strict JSON in `.vscode/launch.json`; comments are not permitted.
- Do not introduce frameworks or external assets unless an existing repository requirement later overrides this plan.

## Validation expectations

### Static file validation

- `docs/project-pulse-plan.md` exists and contains Project Pulse, Designer, Coder, dependencies, parallel work, and validation.
- `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist.
- `app/index.html` contains "Project Pulse".
- `app/index.html` links to `styles.css`.
- `app/index.html` loads or references `project-data.json`.
- `app/index.html` renders cards with the `project-card` class.
- Rendered markup includes name, owner, status, `recentActivity`, and priority.
- `app/styles.css` contains `.dashboard` and `.project-card`.
- `app/styles.css` contains `border-radius` and `box-shadow`.
- `app/styles.css` provides a responsive layout.

### JSON validation

- `python3 -m json.tool app/project-data.json >/dev/null` succeeds.
- `python3 -m json.tool .vscode/launch.json >/dev/null` succeeds.
- `app/project-data.json` has a top-level `projects` key.
- Every project includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` contains **Run Project Pulse Dashboard**, `index.html`, `${workspaceFolder}/app`, port `5500`, `serverReadyAction`, and `http://localhost:%s/index.html`.

### Browser validation

1. Open **Run and Debug** in VS Code.
2. Select **Run Project Pulse Dashboard**.
3. Start the configuration and confirm that the browser opens the dashboard.
4. Confirm the URL ends in `/index.html`, not `/`.
5. Confirm project cards are visible and contain status, activity, priority, and owner information.
6. Inspect desktop and narrow-screen layouts.
7. Confirm the browser console has no uncaught fetch or rendering errors.
8. Stop the preview server after testing.

## Open questions

- The repository does not prescribe exact status or priority vocabulary, so use a small, clear, deterministic sample set.
- The repository does not prescribe the number of projects. Use several projects so the grid and card styling are meaningfully tested.
- A separate contributor summary field is not required. Present useful summaries through name, owner, status, recent activity, and priority without inventing another required JSON field.
- No framework or build step is prescribed. A framework-free static implementation is the correct default.
