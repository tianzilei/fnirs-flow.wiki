**AI assistant and CLI · 3 of 4** · [[Check data|Harness-Data]] → run the analysis → [[review and export|Harness-Export]].

Use terminal B with `PROJECT_ID` and `RECEIPTS` set. These commands follow a newly bound tapping project. For a project with work in progress, read its state and resume from `next_request`. Each receipt describes the next valid action. Check that it still matches the request before submitting it.

These examples use **Bash or Zsh** and the active Python environment. If the host opens a new shell, restore `FNIRS_TASK_API_URL`, `PROJECT_ID` and `RECEIPTS`. Define the helper again before calling it.

| Stage | Check before continuing |
| --- | --- |
| Prepare | `preflight.json` covers the intended recordings and asks for `prepare_task`. |
| Confirm | `plan.json` has the correct labels, weights and recording IDs. |
| Preview | `confirmation.json` refers to the reviewed plan. |
| Batch | `preview.json` reports a completed preview for that same confirmation. |

**Resuming after an error?** The Python helpers use `open("x")` to preserve existing request files. If a file exists or a reply was lost, stop and [[recover the original submission|Harness-Export]]. A fresh key can start another attempt.

## Prepare one comparison

```prompt
Use the inspected example project. Compare Tapping/Left minus Control
with short-channel regression. Preview sub-01_task-tapping and include
the five inspected recordings in the formal analysis. Read back the
plan, report the ordered labels and weights, and stop if the data,
scope or effective settings conflict with these instructions.
```

Take `revision` from the completed preflight. This example checks the action and constructs the JSON using Python. For `short_channel` equal to `omit`, include an `omission_reason` that describes the actual reason for your study.

```bash
python - "$RECEIPTS" <<'PY' &&
import json, sys
from pathlib import Path
folder = Path(sys.argv[1])
state = json.loads((folder / "preflight.json").read_text())
if state["preflight_status"] != "completed" or state["next_request"]["action"] != "prepare_task":
    raise SystemExit("Read the current state before preparing a plan.")
body = dict(revision=state["revision"], record_id="sub-01_task-tapping",
            positive="Tapping/Left", negative="Control", short_channel="apply")
with (folder / "prepare.json").open("x") as out:
    json.dump(body, out)
PY
python cli.py task prepare_task --project-id "$PROJECT_ID" --input "$RECEIPTS/prepare.json" &&
python cli.py task read_task_plan --project-id "$PROJECT_ID" > "$RECEIPTS/plan.json"
python -m json.tool "$RECEIPTS/plan.json"
```

Read `conditions` and `contrasts` together. For the order `Control, Tapping/Right, Tapping/Left` the expected weights are `[-1, 0, 1]`. Check `records`, `short_channel`, `short_distance_mm`, `effective_parameters`, `preview_record_id` and the full `formal_record_ids` list. Compare the plan ID and digest with the prepared plan.

These weights apply to the guided example. The bundled [[file CLI Flow|Command-Line-Workflow]] averages both hands. See [[Reading results|Reading-Results]] to compare them by condition name.

## Confirm the matching plan

When `next_request.action` is `confirm_task`, copy its `body` and add only `approved_by`. A person or an authorized assistant can record this signature. It records a name and server time without authenticating the signer. The export decision comes later.

```bash
export SIGNER="REPLACE_WITH_SIGNER_NAME"
python - "$RECEIPTS" <<'PY' &&
import json, os, sys
from pathlib import Path
folder = Path(sys.argv[1])
request = json.loads((folder / "plan.json").read_text())["next_request"]
name = os.environ["SIGNER"].strip()
if request["action"] != "confirm_task" or not name or name == "REPLACE_WITH_SIGNER_NAME":
    raise SystemExit("Check the requested action and signature.")
with (folder / "confirm.json").open("x") as out:
    json.dump(dict(request["body"], approved_by=name), out)
PY
python cli.py task confirm_task --project-id "$PROJECT_ID" \
  --input "$RECEIPTS/confirm.json" > "$RECEIPTS/confirmation.json"
python -m json.tool "$RECEIPTS/confirmation.json"
```

If the plan is already confirmed, use `read_confirmation` and check that it is current. For a separate reviewed approval file use the [approval format](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_harness.md#bind-operator-approval) with `--approval`. Its fields differ from the direct request body.

## Preview one recording

Define this helper once. It saves each submission to its own new request file. It copies the server's IDs and generates a unique key before the call. Keep both request files so the assistant can recover a lost reply. Define the function in the same Bash or Zsh terminal.

```bash
prepare_tapping_request() {
  python - "$RECEIPTS" "$1" "$2" <<'PY'
import json, sys, uuid
from pathlib import Path
folder, source, action = Path(sys.argv[1]), sys.argv[2], sys.argv[3]
receipt = json.loads((folder / source).read_text())
request = receipt["next_request"]
if request["action"] != action or action not in ("start_preview", "start_formal"):
    raise SystemExit("Check next_request before proceeding.")
if action == "start_formal" and receipt.get("status") != "completed":
    raise SystemExit("Inspect the preview status first.")
body = dict(request["body"], idempotency_key=uuid.uuid4().hex)
with (folder / (action + ".json")).open("x") as out:
    json.dump(body, out)
PY
}
```

Use the helper to submit just the preview.

```bash
prepare_tapping_request confirmation.json start_preview &&
python cli.py task start_preview --project-id "$PROJECT_ID" \
  --input "$RECEIPTS/start_preview.json" --wait --timeout 180 \
  --output "$RECEIPTS/preview.json"
```

Check `status`, `record_id`, `confirmation_id`, `result.runs` and `artifact_urls` in `preview.json`. Review the QC files and short-channel outcome. In the WebUI you can revisit the same project in **Guide** and inspect the [[time-aligned events|Recording-Timeline]]. If the preview failed or was cancelled, inspect the diagnostics before retrying. If the plan changed, get its new confirmation and preview. Keep earlier receipts in their own directory.

## Run the confirmed batch

Continue when the preview completed successfully, the scope is unchanged and the next action is `start_formal`. Its body carries `preview_id` and `confirmation_id`. The new key belongs only to this batch.

```bash
prepare_tapping_request preview.json start_formal &&
python cli.py task start_formal --project-id "$PROJECT_ID" \
  --input "$RECEIPTS/start_formal.json" --wait --timeout 600 \
  --output "$RECEIPTS/formal.json"
```

Open `formal.json` in the receipts directory. Compare `confirmation_id` with the preview and keep `attempt_id` and `snapshot_id` together. For the complete example, `status` should be `completed` with `result.total_runs = 5` and `result.successful = 5`. Inspect the individual statuses in `result.runs`. Investigate failed or skipped records before interpreting the results.

The formal `attempt_id` becomes the export `run_id`. Even if `next_request` already proposes `export_formal`, first [[prepare the file list for personal review|Harness-Export]].
