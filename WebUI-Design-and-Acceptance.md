Use this guide to review a WebUI change or record evidence for a release. For the user walkthrough see [[Guided task analysis|Guided-Task-Analysis]]. For a test checkout see [[Project development guidelines|Project-Development-Guidelines]].

## Choose the scope of the review

| Review | What to test | What to record |
| --- | --- | --- |
| One control or component | Find every use on the affected pages. Check the visual baseline and **SP-01 to SP-06**. | Size, spacing on all four sides, focus, hit area and overlays |
| A label, action or state change | Follow **REL-01 to REL-08** from the visible label to the saved result. | The intended target, actual target, accessible name and response |
| A complete workflow | Follow the user tasks **UX-01 to UX-11**. | The project, plan and run behind each result, plus observed user sessions |
| A release | Reconcile all pages, states and environments in the coverage matrix. | A result for every applicable check and evidence for all retests |

**Example** · Two rows both have a **Copy** button. Predict which path each button will copy, tab to it, check the entire focus ring and compare the clipboard with that row's full path. Repeat on the second row with a different value.

**Stop acceptance immediately** for a wrong-project write, bypassed approval, mismatched result or incorrectly verified export. Use the templates under **Record evidence and decide the outcome**. Keep UX-11 pending until the observed sessions are complete.

## Map the pages and actions

Begin with the [routes](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/src/App.tsx) and [application shell](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/src/components/AppShell.tsx). The root `/` opens `/projects`. A project URL of the form `/projects/:id` opens its Flow. In the table, append each short route to `/projects/:id/`. Use two projects with clearly different names, recordings and results.

| Page and route | What to open and check |
| --- | --- |
| [Projects](https://github.com/tianzilei/fnirs-flow/wiki/Projects-and-Data) · `/projects` | Try all three creation paths. Enter a name, description and folder. Browse, switch rows, open details and restore a design from history. The previous project's details and actions should disappear together. |
| [Guide](https://github.com/tianzilei/fnirs-flow/wiki/Guided-Task-Analysis) · `task` | Find recordings, prepare and confirm a plan, preview one recording and analyze the batch. Expand QC, the timeline and previous attempts. Exercise retry and download. Keep expert execution shortcuts out of Guide. |
| [Flow](https://github.com/tianzilei/fnirs-flow/wiki/Flow-Editor) · `flow` | Open the template list, add and connect nodes, zoom, edit parameters and inspect the checklist, recommendations and risks. Distinguish save, validation and compile feedback. Preserve the draft on conflict. |
| [Atom Library](https://github.com/tianzilei/fnirs-flow/wiki/Atom-Library) · `atoms` | Search by name and category. Compare variants, ports, references and definitions. Try the available create, import, edit and delete dialogs. Check JSON or Python errors and focus after cancellation. |
| [Data](https://github.com/tianzilei/fnirs-flow/wiki/Projects-and-Data) · `data` | Change the root, discover recordings and map metadata columns. Compare file and recording counts. Check empty and relink guidance. Match the selected recording to its [raw channels](https://github.com/tianzilei/fnirs-flow/wiki/Raw-Channels) and annotations. |
| [Checks](https://github.com/tianzilei/fnirs-flow/wiki/Checks-and-Runs) · `checks` | Filter by severity. Follow each suggested repair to the correct node or edge. A fatal issue must block execution. |
| Compile · `compile` | Match the Flow revision to the plan, dependency layers, snapshot and files. Identify earlier outputs by revision. They cannot enable execution of a changed draft. |
| Runs · `runs` | Check data discovery and compilation prerequisites. Inspect the plan, start, cancel, track attempts and reach the last output. After a progress disconnect, compare with the backend run record. |
| [Results](https://github.com/tianzilei/fnirs-flow/wiki/Results-and-Export) · `results` | Switch batches and categories. Check QC, channel, ROI and group results, reports and files. Sort, filter and scroll both axes. Verify units, headers and copied paths against the selected run. |
| [Export](https://github.com/tianzilei/fnirs-flow/wiki/Results-and-Export) · `package` | Choose a project plan or a completed run. Match the scope, snapshot, file selection, raw-data exclusion, verification, output path and downloaded ZIP. Change the selection and repeat the review. |
| [Import](https://github.com/tianzilei/fnirs-flow/wiki/Import-and-History) · `import` | Check the path, import status, read-only state, data relink and editable copy. Review each trust decision against the named project, MethodAtom and risk. |
| System · `/system` | Inspect service, version and dependency information. Take the test service offline and check which failure and recovery action the page presents. |

Expand and collapse navigation, open the drawer and try the toolbar, step indicators, notices, file pickers, tips and close buttons. After every project switch, compare the title, selected item, action target, request receipt and displayed data. Derive available actions from the backend state.

Open [[AI Settings|AI-Settings-and-Suggestions]], [[AI Assist and AI Draft Review|Using-AI]], parameter suggestions and metadata mapping from their own entry points. Before a request, identify the provider and data to be sent. Preview, reject and confirm separate suggestions. Check the selected object and the untouched neighboring object after each action. On cancellation, check that no change was submitted and focus returns to the opener.

## Design against the visual baseline

For each component, show its container, alignment, four margins, label, action target, states and reflow with long content. Identify the variant before measuring. The following values come from the [global styles](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/src/styles/global.css), [package styles](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/src/styles/packages.css) and [SelectMenu](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/src/components/SelectMenu.tsx). Lengths are CSS pixels unless a relative unit is shown. Padding pairs give vertical then horizontal values.

| Element | Baseline |
| --- | --- |
| Actions and states | Primary `#2563eb`, accent `#0f766e`, success `#15803d`, warning `#b45309`, error `#b91c1c`. Explain the status and consequence in words. |
| Surfaces and text | Page `#eef2f7`, panel `#ffffff`, body `#17243a`, secondary `#43546b`, muted `#586981`. |
| Type | `--font-ui` for the interface and `--font-mono` for code. Notes, small text, controls, body and section headings use 0.75, 0.8125, 0.875, 0.9375 and 1.0625 rem respectively. Heading line height 1.25, body 1.55. |
| Layout | Page gutter `clamp(1rem, 3vw, 2.5rem)`, panel padding `clamp(1rem, 1.6vw, 1.375rem)`, `.work-page` gap 20. Compare shared starting edges. |
| Buttons | Standard minimum height 36, padding 6 / 12, icon gap 7, radius 6. Compact text button minimum height 32, padding 4 / 9. Icon widths 36 or 32. Center the icon. |
| Inputs | Text, number, search and multiline minimum height 36, padding 6 / 9, border 1. Project creation inputs use height 38 and horizontal padding 12. Inspect local overrides. |
| Custom select | Trigger minimum height 38, padding 7 / 11, border 1. Arrow size 16, right clearance 12, column gap 12. Align the menu's left edge and width with the trigger. Gap 6, maximum height 272, option minimum height 34. |
| Focus | Standard outline 3 and offset 2. Allow 5 around the control. Inspect navigation and other local offsets separately. |

## SP-01 to SP-06 · Measure every side

Wait for the fonts, data and layout to settle. Record the zoom and actual CSS viewport. Take measurements in **top / right / bottom / left** order. Keep computed padding, visible content, neighboring objects and panel distances in separate fields.

| Check | How to decide |
| --- | --- |
| SP-01 · Interior | Measure from the outer box to the line boxes, icons, arrow, units and clear button. Check first and last characters, caret, number steppers and final wrapped line. Confirm centering and stable icon spacing. |
| SP-02 · Neighbors | Above and below, find the nearest object whose horizontal span intersects the control. Use vertical spans for left and right. Include text and dividers. Use the panel's inner edge where no neighbor exists. Check corners and wrapped rows for accidental hits. |
| SP-03 · Container | Measure all four distances to the panel. Check clipping ancestors, scrollbars, sticky bars and viewport at the start, middle and end of each scroll region. Keep horizontal scrolling local to wide tables, code or canvases. |
| SP-04 · Alignment | Compare text baselines, control and icon centers across a row. Compare label edges, input starts, values, units and actions down each column. Repeat after wrapping. |
| SP-05 · Hit area and focus | Click the center, just inside each edge, the label and the spaces between controls. Only the intended target should respond. Test disabled states. Tab both ways and inspect the entire outline, including corners. |
| SP-06 · Overlays | Open near each viewport edge. Inspect the trigger, overlay and first and last options. Scroll the parent and resize. Check that the overlay follows its anchor or closes when the anchor disappears. Verify value and focus after closing. |

### Measure the gap

Use `getBoundingClientRect()` in one coordinate frame. For control C and neighbors T, R, B and L, compute the gaps below.

```text
Top      C.top    - T.bottom
Right    R.left   - C.right
Bottom   B.top    - C.bottom
Left     C.left   - L.right
```

At a panel edge, exclude borders and space occupied by scrollbars. Measure the actual label line, especially when the label wraps an input. Use `Range.getClientRects()` to locate text fragments. Record line boxes separately and inspect glyphs in a screenshot. For a negative gap, inspect the stacking order. Document intentional overlaps such as sticky headers, edges on the canvas or a modal backdrop. Test reading, targeting and dismissal.

### Apply the project tolerances

Use a documented component specification first. For an exception, record the affected variant, rationale and alternative check. The defaults below apply elsewhere.

- Leave **4–8 px** between a field and its own label, help or error. Keep them closer together than the next field. Measure from the last line of a wrapped hint.
- Leave **8 px** between independent actions in a group, **6 px** in compact path rows and **4 px** between navigation buttons. Segments may share a border when their boundaries and selection remain clear.
- Separate field groups by **12–16 px** and sections by **16–24 px**. Guide's two-column form uses **14 px** in both directions.
- Allow **±1 px** for fixed gaps, at most **2 px** spread among repeated gaps without a fixed target and **1 px** difference for aligned edges or centers. Recalculate fluid dimensions for the current container.
- Use an independent hit area of at least **24 × 24 px** by default. Verify the clickable label around a small checkbox. Document and test special targets such as inline links and canvas ports individually.

Clipped text, accidental overlaps, ambiguous ownership and wrong actions fail regardless of rounding.

### Worked measurement in Guide

Use a sample with **Task** and **Control** conditions. In **Prepare plan**, select them in that order, choose **Omit short-channel regression** and enter a reason appropriate to the test fixture. Close the menu. Measure **Condition of interest**, open it and press Escape.

| Measurement | Illustrative reading at 900 × 680 |
| --- | --- |
| Trigger | Height 38. Padding 7 / 11 / 7 / 11. Content clearance about 8.2 / 12 / 8.2 / 12 including the arrow. |
| Neighbors | Label 5 / comparison field 14 / short-channel label 14 / panel edge 16. |
| Panel | About 140 / 405 / 226 / 16. The right distance of 405 includes the entire comparison column. The field gap is 14. |
| Menu | Left-edge and width differences 0, vertical gap 6. Escape returns focus to the trigger. |

These readings illustrate one field in a sample layout. Measure each build and viewport under review.

### Repeat on the Flow canvas

Load an older graph with overlapping coordinates. Click each node center and compare its selection with the inspector's node ID. Repeat with the AI and parameter panels open and closed. Verify wrapped port names, types and unobstructed zoom and risk actions. Pan and zoom manually, resize a panel and check that the view persists. Then use the fit action.

On narrow layouts the minimap may disappear and the inspector may move below the canvas. Close the inspector and regain access to templates. Search, select and clear in both template lists with the keyboard. Match the library definition to the added node and test read-only restrictions.

## REL-01 to REL-08 · Check labels and actions

First predict the target from the layout alone. Then verify it through keyboard order, accessible name and actual effect. Trace each label to its control and back. Inspect wrapping labels, `for` and `id`, `aria-labelledby`, `aria-describedby` and `aria-controls`. Look for duplicate IDs, broken references and references to another row.

| Check | Exercise and expected result |
| --- | --- |
| REL-01 · Text | Read headings, paragraphs, lists, legends and notes. After wrapping, units stay with values, symbols with explanations and headings with their content. |
| REL-02 · Label and input | Click each native label. Inspect custom names. Fill text, password, path, numeric, search and multiline fields. Keep the name, required state, units, range and format identifiable. |
| REL-03 · Help and errors | Make two adjacent fields invalid and fix just one. Verify that the correct description clears and the other value and error remain. A shared error names both fields and the correction. |
| REL-04 · Action and target | Match text, icon, shortcut, disabled reason and row. Distinguish primary, secondary and destructive actions. Check icon names, decorative icon silence, the actual request and its receipt. |
| REL-05 · Dependencies | Test browse, clear, checkboxes, radio groups, switches and conditional fields. Only dependent values change. Hidden fields leave the tab order. Disabled actions explain their prerequisites. |
| REL-06 · Trigger and overlay | Move the highlight without committing. Verify the selected marker, group labels and disabled options. Try arrows, Home, End, Enter, Escape and Tab. Check native menus on the target system. Close only the top dialog and restore focus. |
| REL-07 · Data | Match headers, tabs, legends, curves, axes, units, nodes and ports to their data. After scrolling, sorting, filtering or zooming, check first and last rows, actions and complete paths. |
| REL-08 · Feedback | Match loading, success, partial success, failure, progress, cancel and retry to the correct project, recording or run. Delay a response, switch projects or batches and verify that the late response leaves current data and focus intact. |

Use **Flow** and **Atom Library** for navigation. Call a reusable definition a **template** and a canvas instance a **node**. Disambiguate repeated names with source and template ID. Use **reference** or **references** for counts. Follow the [parameter UI contract](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/method_atom_parameter_ui_contract.md) for labels, origins, options and saved types. Preserve numeric values when the menu displays words.

**Preview run plan** displays a plan. **Run recording preview** analyzes one recording. **Run full analysis** processes the confirmed set. Replacement, deletion and trust dialogs must name the project and target. Cancel or press Escape and inspect the request log.

**Example of a failed relationship** · A left-column error placed under **Comparison condition** in the right column fails REL-03 even with perfect alignment. Select **Task** in both fields. The message should explain why the conditions must differ. Change the comparison to **Control**. Check that the error clears, the contrast points in the intended direction and the old confirmation cannot authorize the changed plan.

## Build the coverage matrix

Use the same packaged build and an isolated project store. Record the environment before starting. Pick distinct names and values so a wrong row or stale result is easy to spot.

1. Open every entry point, page of results, scroll region, collapsed section, drawer and dialog. Compare the visible interface, DOM, accessibility tree and keyboard traversal.
2. Assign a stable locator to every control, text block, header and cell. Include icons, pseudo-elements, canvas labels, native pickers, overlays attached to the document root and screen-reader-only names and statuses.
3. Apply the relevant SP and REL checks to each instance. Add objects that appear after a state change and remeasure displaced rows and columns. Batch measurements are useful when each instance and exception remains identifiable.
4. Reconcile the inventory with the checked items for each page. Keep unopened paths, missed objects and relationships without evidence **Pending**.

| Dimension | Coverage for a full review |
| --- | --- |
| Base viewports | Exercise Chromium, Firefox and WebKit at 900 × 680, 1280 × 800 and 1440 × 960 CSS pixels each. |
| Width changes | Cross 899 → 900 → 899 → 900. Check the width notice, hidden overlays, restored route and draft. Test Flow and Runs at 980/981, packages at 1049/1050, navigation at 1199/1200 and data cards at 1349/1350. |
| Short windows and containers | At 1024 × 440 reach the last item in each drawer and dialog. Resize the AI steps **container** to both sides of 24 rem. |
| Zoom and content | At 100%, 125% and 200%, record the actual CSS viewport. If the width notice appears, also enlarge the window to examine the zoomed UI. Try empty, short, maximum valid, mixed-language and wrapped strings, unbroken paths, long options, multiple errors and zero, one or many rows. |
| States | Default, hover, focus, pressed, editing, selected, expanded, collapsed, read-only, disabled, loading, success, error, retry, cancellation and recovery. Open menus upward and downward with empty lists, long lists and disabled options. |
| Transitions | Add and remove a row, change conditions, show help or errors, wrap a toolbar, toggle sidebars, reach scroll boundaries, switch projects, refresh and retry a delayed or failed request. Check focus and occlusion before, during and after the transition. |

## UX-01 to UX-11 · From creation to export

Use the IDs from the [Task GLM acceptance checklist](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/mvp_task_glm_acceptance_checklist.md). Start with an empty project store and [[public BIDS-NIRS data|Guided-Task-Analysis]] containing SNIRF recordings and matching `events.tsv` files. Keep the project, plan revision, confirmation, preview recording, formal batch and export snapshot together in the record.

| Check | Action and pass condition |
| --- | --- |
| UX-01 | Start from **Analyze my data** and **Set up the example**. Both explain the data choice and enter Guide. **New project** opens expert Flow. |
| UX-02 | Continue a guided project, switch to expert Flow, refresh and switch projects. Match the route, name and saved plan. Delay the status response. Expert entry stays usable and focus remains stable. |
| UX-03 | Jump to each of the four stages. Identify the current heading and missing prerequisites. Review contrast direction and weights, recording scope and short-channel policy or omission reason. Save, confirm separately and preview one recording. Check each action's eligibility. |
| UX-04 | Change the comparison or load a new confirmation. Previous evidence remains identifiable and can be opened on demand. Only a successful preview for the active confirmation enables a formal run. |
| UX-05 | Reload during execution and locate the same attempt and cancel action. Cancel or fail a preview and check the formal gate. On a successful path inspect [timeline and QC](https://github.com/tianzilei/fnirs-flow/wiki/Recording-Timeline), batch ID, completed, failed and skipped counts, failure details and the verified ZIP's snapshot. |
| UX-06 | Enter an invalid folder. In an isolated test, return HTTP 503 once for project status and separately for task loading. The UI identifies the next action, retains choices on retry and leaves expert Flow reachable. |
| UX-07 | Use Tab, Shift+Tab and the supported activation keys. Stage jumps focus the new heading. Escape closes the drawer and restores the opener. Polling and completion preserve the user's place. |
| UX-08 | While editing, shrink to 899 CSS pixels. Only recovery instructions should remain visible. Return to 900 and recover the route and unsaved draft. |
| UX-09 | Force a stale save and recover the draft. Scroll to the last Run Monitor output. In Results, headers stay immediately under the category bar and align during horizontal scrolling. Download the selected batch. |
| UX-10 | Inspect names, labels, current stage and announcements for progress, errors and completion. Run axe on Projects, creation, details, Guide, drawer, error and AI panels. Review unresolved findings manually. Pass only when the sampled states have no confirmed violations. |
| UX-11 | Observe first use, resuming work and screen-reader use as described below. Keep this check Pending until the observed tasks and recovery attempts have been documented. |

### Example change review for UX-04

Suppose a change is intended to prevent earlier results from briefly enabling **Run full analysis**. This example describes a proposed regression test.

- **Start** with confirmation A and its successful preview. Prepare confirmation B without a successful preview.
- **Act** by switching to B while delaying the response for A. Open the previous results, then return to the current plan.
- **Expect** the formal action to stay disabled throughout. Inspect the requests for an unintended submission. Complete B's preview and verify that a later submission uses B.
- **Save** the state transitions and request log with anonymized IDs. Keep the separate UX-11 observations pending until participants have performed the tasks.

### Focus and progress in Guide

After changing **Recording to inspect**, keep the user's place while preflight runs and prevent duplicate selection. Continue from that control when it finishes. Activate **Retry loading task**. If focus is still there on success, move it to the guided heading. If the user has moved, keep the new position.

Compare the waiting state and progress announcement for **Run recording preview** with those for **Run full analysis**. Verify the final completion count. Activate **Export full analysis package** and reach the verified ZIP download by keyboard.

### Verify the analysis behind the display

For expert runs compare default OLS with explicitly selected MNE AR(1). Trace the channel diagnostics, estimate, standard error, t statistic, p value and residual degrees of freedom. With an exact fit, preserve the estimate and show undefined inference as missing. See [[Reading results|Reading-Results]].

Run `python cli.py verify-package "$PACKAGE"` with `PACKAGE` set to the downloaded ZIP. Inspect the original compile inputs, result tables, available artifacts and failure lists. Import read-only, relink data, create an editable copy and rerun in a compatible environment. Compare scope and provenance following [[Reviewing a package|Reviewing-a-Package]], the [public API](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_public_api.md) and the [package specification](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/package_profile_spec.md).

## UX-11 · Observe people using the interface

Give participants the data location and goal. Let them choose the route. Record the actual prompt, pauses, wrong turns, recovery, assistance and explanation in their own words or a faithful paraphrase.

| Session | Task and evidence |
| --- | --- |
| First-time researcher | Ask them to compare two conditions, inspect one recording and keep a verified batch package. Observe the first choice. Ask what approval covers, which run the ZIP contains and how they would recover. |
| Returning researcher | Ask them to continue a saved project, change the comparison and find the previous evidence. Record how they identify old and new results and explain the need for confirmation and preview. |
| Experienced screen-reader user | Ask them to confirm, preview, run and download using their usual setup. After saving the plan, have the test service fail one task read with HTTP 503 and recover. Record spoken output, keyboard focus and reading cursor separately. Check retry, completion count and download link. |

One participant may cover first use and screen-reader use if both apply. Record any help, including an operator entering temporary credentials. Obtain consent before recording. Remove credentials, identifiers and sensitive data from every shared note, log, image and recording. Automated traces support this review. UX-11 requires observed sessions.

## Record evidence and decide the outcome

### Copy the review templates

Copy one header per environment and state. Use **top / right / bottom / left** for each set of distances. For screen-reader-only content, capture name, description, reading order and announcement.

```markdown
- Date, reviewer, build and fixture
- OS, browser version, language, fonts and input method
- Assistive technology and version
- CSS viewport, zoom, route, entry steps and scroll position
- State, project alias, revision and attempt
- Evidence IDs and any assistance provided
```

Append one row per object and applicable spatial check. Keep the row number or other instance identifier in the locator.

```csv
object_id,locator,variant,width,height,padding,content_clearance,neighbors_and_gaps,panel_and_gaps,alignment,hit_area,focus,sp_id,status,evidence
```

Log relationships and tasks separately. For a failure include the shortest reproduction, affected task, expected behavior, observed behavior, frequency, annotated evidence and fix version.

```csv
check_id,source_id,target_id,steps,expected,observed,announcement,assistance,status,evidence,fix_build,retest
```

### Assign a result

| Result | When to use it |
| --- | --- |
| **Fail** | Any observed violation, including an intermittent one. Record how often it happened. |
| **Pending** | An untested state, blocked environment, missing evidence or a fix awaiting retest. |
| **Pass** | All applicable conditions have evidence from this review. |
| **N/A** | The condition does not apply. Record why and exclude it from the count. |

- Summarize objects and relationships separately by page. Count each instance once per location, environment and state. Reconcile `applicable = Pass + Fail + Pending`. A failure takes precedence, followed by any pending check. Full acceptance requires all applicable checks and observations to pass.
- Block acceptance immediately for wrong-project writes, bypassed approval, mismatched results or an incorrectly verified export. Prioritize accidental actions, hidden critical text, lost focus, inaccessible tasks and ambiguous ownership. Log spacing and alignment defects too.
- Repeat the same conditions after a fix, then check neighboring objects and other pages using the component. Keep the evidence from both builds.

## Check values through save and export

- **Bulk parameters** · Try a valid text ID `0007` and a literal `false` in a text field. Reject repeated headers, parameters or decoded JSON keys, an invalid list element, blank numeric fields, unsafe integers and out-of-range numbers. A bad final row must leave all previous values intact. See [batch tests](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/tests/parameterBulkIO.test.ts).
- **Condition edits** · Insert a distractor, reorder conditions and remove the target of a legacy single-condition contrast. Compare the effective weights by name after saving, reopening and compiling. Use the [[worked example|Flow-Editor]] and [condition tests](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/tests/flowFeatureModels.test.ts).
- **Results** · Match the selected run, source and feature before comparing the displayed value, saved artifact and export. Preserve missing values, p-value text, identifiers and text such as `1e-999` and `9007199254740993`. Display rounding must leave stored values intact. See [format tests](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/tests/resultFormat.test.ts).

Exercise [Flow validation](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/flow-validation-real.spec.ts), [Atom import](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/atom-import-real.spec.ts) and [result display](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/workflows.spec.ts) in Chromium, Firefox and WebKit with an isolated API. Compare rebuilt and packaged assets. Record each browser separately from the [[Python coverage review|Numerical-Reproducibility]].

## Run the regression suites

Follow [[development setup|Project-Development-Guidelines]], activate the [[backend environment|Developer-Guide]] and run the commands from an isolated checkout with API, MNE and browser dependencies installed. Building replaces the packaged assets. Keep reports from each run separately. Replace the dataset path before the full suite. A missing fixture or skipped scenario leaves acceptance pending. Leave `4173` free for Vite. Set `FNIRS_PLAYWRIGHT_BACKEND_PORT` to an unused local port if `8000` is already in use. The runner uses the checkout’s `.venv` by default when present. To select another Python environment, set `PLAYWRIGHT_PYTHON` to its interpreter path.

```bash
npm --prefix webui run test:unit
npm --prefix webui run build
npm --prefix webui run test:e2e -- control-acceptance.spec.ts
FNIRS_AI_PROVIDER_E2E=1 FNIRS_GUIDED_TEST_DATA=/absolute/path/to/extracted/dataset \
  npm --prefix webui run test:e2e -- --project=chromium --project=firefox --project=webkit --workers=2
```

The [control suite](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/control-acceptance.spec.ts) covers node targeting, labels, bounds, spacing, keyboard use and error contrast. The [responsive tests](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/responsive.spec.ts) cover drawers, long paths and menus. Inspect [workflow tests](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/workflows.spec.ts) for headers, scrolling and export, and [timeline tests](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/guided-timeline.spec.ts) for recording inspection.

The [AI scenario](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/ai-assistance-real.spec.ts) uses a local provider fixture. For the [guided analysis](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/guided-task-real.spec.ts) and [keyboard and recovery](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/e2e/guided-ux11-real.spec.ts) suites, replace the example path with the extracted public dataset directory.

```bash
FNIRS_AI_PROVIDER_E2E=1 npm --prefix webui run test:e2e -- ai-assistance-real.spec.ts
FNIRS_GUIDED_TEST_DATA=/path/to/public/bids-nirs npm --prefix webui run test:e2e -- --project=chromium guided-task-real.spec.ts
FNIRS_GUIDED_TEST_DATA=/path/to/public/bids-nirs npm --prefix webui run test:e2e -- guided-ux11-real.spec.ts
```

A passing `guided-ux11-real.spec.ts` run documents automated keyboard and recovery checks. The three observed UX-11 tasks still require notes from participants.

Map the results to the inventory. Manually exercise uncovered controls, text, states and transitions. When changing shared styles, routes or steps, update the baseline, affected checks and regression tests together.
