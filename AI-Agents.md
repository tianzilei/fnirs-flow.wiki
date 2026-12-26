Copy the prompt that matches your starting point. An external assistant such as Codex needs local command access and its own model connection. [[AI Settings|AI-Settings-and-Suggestions]] apply only to requests from the WebUI.

| Starting point | What to give the assistant | Where to stop |
| --- | --- | --- |
| No project yet | The first prompt, an authorized data folder and the name to record | Before export |
| Existing project | The project ID, service address and read-only prompt in step 2 | After the recording checks |
| Preflight complete | The run prompt in step 3 and the approved scope | Before export |
| Completed run | The review prompt in step 4 and the formal run ID | After showing evidence and proposed files |

Replace `REVIEWER_NAME`, `PROJECT_ID` and `RUN_ID` as needed. Keep credentials in the tool environment. This example asks for **left tapping minus control**. For two separate comparisons, use [[AI Assist in the WebUI|Using-AI]].

## Start without an existing project

Use this assignment with an assistant that can run commands locally. Set `DATA_ROOT` in its local environment to the extracted dataset folder. If a server is already running, check that it allows this directory. The linked chapters provide the commands for [[installation|Harness-Setup]], [[data setup|Harness-Data]], [[analysis|Harness-Analysis]] and [[export|Harness-Export]].

```prompt
Follow docs/specs/fnirs_flow_harness.md in fnirs-flow v1.3.4. Set up a
dedicated Python environment with the API and MNE packages. Verify the
reissued build and report the full Git commit or the SHA-256 of the wheel
used for installation. Report the interpreter. Connect to the local
service. Use the approved tapping dataset in DATA_ROOT.
If the host can create projects, create one example project. Otherwise
stop before creation and report what is needed to attach a project.

Bind its saved folder and preflight all recordings. Expect five.
Compare Tapping/Left minus Control, apply short-channel regression
and select sub-01_task-tapping for the preview. Read back the plan.
Stop if the scope or settings differ. Confirm the matching plan as
REVIEWER_NAME, then run the preview. Inspect QC and warnings.
Run the batch only after a successful preview for this confirmation.
Show me the run evidence and ZIP list. Wait for my personal review
and confirmation before export. Do not upload anything.
```

## 1. Attach to an existing project

If the first prompt already produced a formal run, go to step 4.

Start the local server and create a [[guided task project|Guided-Task-Analysis]]. Choose **Find recordings**. Copy the project ID from the browser path `/projects/PROJECT_ID/task`. The assistant needs access to the same local server, the source checkout and its Python environment.

Share the [[build verification steps|Upgrade]]. Point the assistant to [docs/specs/fnirs_flow_harness.md](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_harness.md) in the checkout. Supply the server address, project ID, intended comparison and any limits on what it may do. Keep credentials in the tool environment. If the server requires `FNIRS_API_KEY`, configure it there. Leave the value out of chat and project files.

## 2. Inspect the data first

Replace `PROJECT_ID` and use this prompt to start with a read-only check. For a server on another port, change the address.

```prompt
Use docs/specs/fnirs_flow_harness.md and the local fnirs-flow CLI.
The server is http://127.0.0.1:8000 and the project is PROJECT_ID.
Read the task action catalog and inspect the bound recordings.
Report effective event labels, missing labels, short-channel
availability and any diagnostics for each recording. Tell me
whether Tapping/Left minus Control is available across the batch.
Leave the project unchanged. Do not run or export anything.
```

To perform the same checks yourself, open a second terminal at the source root with the environment active. In Bash or Zsh, replace the project ID and use a fresh output filename.

```bash
export FNIRS_TASK_API_URL="http://127.0.0.1:8000"
export PROJECT_ID="REPLACE_WITH_PROJECT_ID"
export RECEIPTS="$(mktemp -d)"
echo "$RECEIPTS"
python cli.py task actions
python cli.py task read_task_state --project-id "$PROJECT_ID"
python cli.py task read_task_state --project-id "$PROJECT_ID" --preflight --output "$RECEIPTS/preflight.json"
```

For the complete example, expect `preflight_status` to be `completed` and five entries in `batch_preflight.inspections`. Check their effective event counts and short-channel information. Resolve diagnostics or a changed revision before preparing a plan. Treat the saved preflight file as project data. Keep the printed directory path. Use a new filename for a repeat inspection.

## 3. Delegate a guided run

After inspecting the example, use the prompt below if you want the assistant to carry out the analysis. Replace `REVIEWER_NAME` with the name to record. For your own study, specify the intended record, conditions, short-channel policy and authorized scope. If omitting short-channel regression, supply the reason.

```prompt
Use the same guided project and the five inspected recordings.
Prepare Tapping/Left minus Control with short-channel regression.
Use sub-01_task-tapping for the preview. Read back the plan and
check the labels, weights, recording IDs and settings. Stop if
the scope differs or a scientific choice is missing.

For the matching plan, record confirmation on my behalf as
REVIEWER_NAME. Run one preview, inspect QC and report warnings.
If it succeeds and the scope still matches, run the full batch.
Show me the formal run ID, results, failures, skipped recordings
and proposed ZIP contents. Stop before export for my review.
```

The assistant should follow the server's `next_request` and read the live schema for each action. A typed signature records the supplied name and time. It does not prove the signer's identity.

| Stage | What to check |
| --- | --- |
| `prepare_task` and `read_task_plan` | Match weights to the returned condition names. Left has weight +1, control −1 and all other terms zero. Check the preview and formal recording IDs. |
| `confirm_task` and `start_preview` | The confirmation covers the exact plan and scope. Review the completed preview, warnings and short-channel outcome. |
| `start_formal` and `read_formal` | The batch uses the successful preview ID and its confirmation. Check the successful, failed and skipped counts against the approved scope. |
| `preview_export` | Inspect the proposed files for the formal batch. Its `attempt_id` is the `run_id` used at export. |

If a response is lost, [[recover the original attempt|Harness-Export]] with `recover_submission` and its idempotency key. Keep distinct keys for preview and formal runs. For a lost export response, use `read_export` with the formal run ID before trying another export.

## 4. Review the evidence before export

You can ask for a second pass over the results. Give the assistant a specific run ID so it can distinguish earlier attempts from the current plan.

```prompt
For formal run RUN_ID, compare the approved contrast and recording
list with the execution summary, exclusions and saved methods.
Identify the files supporting each conclusion. Flag missing evidence
and any identifiers in the proposed package. Summarize the findings
without including participant-level values. Do not export or upload.
```

Personally check the selected run, settings, included and excluded recordings, results, warnings, filenames and sensitive content. **Only confirm export after this review.** If the selection changes, review it again. You can finish in **Export Package** or authorize the assistant to export that specific run. Verify the returned project, run and snapshot IDs and the package verification status. Use the [[post-review export prompt|Harness-Export]] and [[verify the package|Reviewing-a-Package]].

## Working from a Flow file

If your assistant only needs to write a candidate JSON file, give it the [Flow generation guide](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/ai_flow_generation_guide.md), the scenario, data format and planned comparisons. Ask it to use the running `GET /api/atom-templates` catalog and list unresolved decisions. Validate the candidate with `python cli.py validate candidate.json`. Review the settings before continuing with the [[command-line workflow|Command-Line-Workflow]].
