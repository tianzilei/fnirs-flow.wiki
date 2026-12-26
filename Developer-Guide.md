Use this page when writing code or scripts against fnirs-flow. For changes to the application itself, start with [[Project development guidelines|Project-Development-Guidelines]]. To test browser behavior, follow [[WebUI design and acceptance|WebUI-Design-and-Acceptance]].

| Starting point | Interface | What to preserve |
| --- | --- | --- |
| A Flow JSON file | File CLI | The input file and a separate output directory |
| A running guided project | `python cli.py task` | Project ID, current revision and attempt receipts |
| Concurrent edits to a saved Flow | HTTP API | Quoted `ETag`, local draft and latest saved graph |
| Mixed scientific backends | Separate Python environments | Interpreter paths and backend versions |

## Generate a draft for review

For a browser walkthrough with two task contrasts, see [[Using AI in fnirs-flow|Using-AI]]. The [[model setup guide|AI-Settings-and-Suggestions]] covers provider JSON, table mapping and parameter suggestions.

From the source root, with the [[environment active|Installation]], run the local template generator.

```bash
python cli.py generate-flow-draft task --format snirf --conditions condition_a,condition_b --output draft-flow.json
python cli.py validate draft-flow.json
```

**Expected outcome** · The draft file exists, but validation blocks execution until high-impact parameters have been reviewed and confirmed. Open `metadata.ai_generation` and inspect the entries under `requires_user_confirmation`. Review the condition mapping, contrast weights, QC thresholds, partial pathlength factor and short-channel policy. Keep the review record with the exact settings it covers.

Use **AI Assist** in a project's Flow editor to review a project draft. After editing an approved Flow, use **Review saved parameters** to review its current settings again. The [Flow generation guide](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/ai_flow_generation_guide.md) covers the project-scoped API and the [complete demo](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/configs/demo_task_glm_real.json) provides a passing validation example.

## Read the guided action catalog

The [[external agent walkthrough|AI-Agents]] includes prompts for inspection, execution and final review. These actions use the running project's state.

Start the server as in [[Installation]]. Open a second terminal in the same checkout and activate the environment. If the server uses a different address, set `FNIRS_TASK_API_URL` in the second terminal. These commands only read the action catalog.

```bash
python cli.py task actions --only read_task_plan
python cli.py task actions --only recover_submission
```

Look for the argument schema and HTTP binding. Once you have a project, read its state using `python cli.py task read_task_state --project-id PROJECT_ID`, substituting its ID. Follow `next_request` and keep the returned project, revision and attempt IDs together.

Use separate idempotency keys for preview and formal submissions. If a response disappears, look up the original key with `recover_submission` before submitting new work. A formal export uses the formal batch ID. Show the user the selected run and exact contents for final confirmation. See the [external harness guide](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_harness.md).

## Save edits without losing another change

1. Read `GET /api/projects/{project_id}/flow`. Preserve the exact quoted `ETag` alongside the returned Flow.
2. Edit a local copy. Send `PUT` to the same URL with the edited graph under the JSON key `flow` and the original `ETag` in `If-Match`.
3. On success, retain the new `ETag` for the next edit.

| HTTP response | What to do |
| --- | --- |
| 428 | The precondition was missing or malformed. Check that `If-Match` includes the quoted value from the latest read. |
| 409 | Keep your local draft. Read the current Flow, compare the changes and merge before retrying with the current tag. |

The [HTTP save example](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_public_api.md#11-http-flow-saves) shows the request body and headers. Use the [versioned OpenAPI file](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/generated/openapi.json) for route and response schemas.

## Choose a backend environment

The MNE-NIRS profile uses MNE `>=1.12.1,<1.13`. Cedalion 26.5.1 requires MNE 1.9.x. For a mixed Flow, create a separate Python 3.11 or 3.12 environment with Git available. This example keeps the MNE environment active in Bash or Zsh.

```bash
python3.12 -m venv .venv-cedalion
.venv-cedalion/bin/python -m pip install -e ".[api,cedalion]"
export FNIRS_BACKEND_PYTHON_CEDALION="$PWD/.venv-cedalion/bin/python"
```

Start the host process from that shell. Use `FNIRS_BACKEND_PYTHON_MNE_NIRS` to select a separate MNE interpreter if needed. Pass files or numeric arrays across backend boundaries. Review the limits of experimental operations in the [research guide](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/research_atoms.md).

## Run focused tests

For backend changes, select tests that exercise the relevant inputs and contracts. For these focused commands, install `.[dev]` and set `FNIRS_RESEARCH_TAPPING_DIR` in the shell to the extracted tapping folder. Ordinary pytest selection needs this path directly when the sample is outside the checkout. Replace the path below. The second export makes a missing recording fixture fail the check. Run these examples in a dedicated shell.

```bash
export FNIRS_RESEARCH_TAPPING_DIR="/absolute/path/to/extracted/dataset"
export FNIRS_REQUIRE_REAL_DATA=1
python -m pytest -q tests/test_demo_task_glm_real_config.py tests/test_dataset_discovery.py tests/test_package_verifier.py
python -m pytest -q tests/test_processed_hb_flow_gate.py tests/test_processed_hb_design_contract.py tests/integration/test_processed_hb_golden_path.py
```

## Run the full Python checks

Complete the [one-time setup](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/README.md#one-time-local-setup) for the scientific environments and real references. At the repository root run only

```bash
python -m pytest
```

Explicit arguments bypass this entry point. Review the main, Cedalion and SPM results and recompute coverage from the three raw databases for this checkout. See [[Numerical reproducibility|Numerical-Reproducibility]] for the acceptance criteria and evidence to keep.

## Check the frontend

For frontend development, use Node.js 22.12 or later, run `npm --prefix webui ci` and start `python cli.py webui --dev`. The [validation baseline](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/README.md#validation-baseline) lists the full test and build commands. The [public sync specification](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/PUBLIC_SYNC_SPEC.md) explains how maintainers prepare the release tree.
