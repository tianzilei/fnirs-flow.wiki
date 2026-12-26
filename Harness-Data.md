**AI assistant and CLI · 2 of 4** · [[Install and connect|Harness-Setup]] → Set up data → [[Analyze|Harness-Analysis]]

Use terminal B with `RECEIPTS` and `FNIRS_TASK_API_URL` set. **Choose A or B once.** Binding tells the service to discover recordings in the project's saved folder. Preflight checks whether those recordings can support the requested comparison.

## A. Attach to an existing project

Copy the full project ID from `/projects/PROJECT_ID/task` or `/projects/PROJECT_ID/flow`. Replace the placeholder.

```bash
export PROJECT_ID="REPLACE_WITH_PROJECT_ID"
python cli.py task read_task_state --project-id "$PROJECT_ID"
```

Read `active`, `mode`, `records`, `revision` and `next_request`. If there are already bound records for the intended data, go straight to **Preflight the recordings**. Preserve an existing reviewed plan or active job. For an empty project follow the requested setup step below.

```prompt
Inspect PROJECT_ID on the local service. Report the current revision,
mode, bound IDs and next action. If already bound, preflight those
records without changing the plan. Stop if the folder, task or scope
differs from my request. Do not create a second project.
```

## B. Create a project from the host

Skip this section if you already have a project ID. Use it when the trusted host has the [[creation credential|Harness-Setup]]. Set the same absolute directory used by the server in terminal A. Save the creation key before submitting. A fresh key identifies a new creation request.

```bash
export DATA_ROOT="/absolute/path/to/extracted/dataset"
python cli.py task actions --audience host --only create_project
python -c 'import uuid, sys; open(sys.argv[1], "x").write(uuid.uuid4().hex)' \
  "$RECEIPTS/creation-key.txt" &&
python cli.py task create_project --name "Tapping tutorial" --data-root "$DATA_ROOT" \
  --creation-key "$(cat "$RECEIPTS/creation-key.txt")" > "$RECEIPTS/project.json" &&
export PROJECT_ID="$(python -c 'import json,sys; print(json.load(open(sys.argv[1]))["id"])' "$RECEIPTS/project.json")"
python -m json.tool "$RECEIPTS/project.json"
```

Check `id`, `data_root`, `integrity_status` and the proposed next action. If creation loses its response, use `python cli.py task recover_project_creation --creation-key "$(cat "$RECEIPTS/creation-key.txt")"`. Use the returned `id` in branch A. Do not generate another key for the same request. If `creation-key.txt` already exists, look up that request first.

## Start and bind an empty project

Read the current state first. Compare the ID and saved folder with your assignment. A revision identifies the saved version you are about to change. Use a fresh receipt name for each new read.

```bash
python cli.py task read_task_state --project-id "$PROJECT_ID" \
  --output "$RECEIPTS/state.json"
python -m json.tool "$RECEIPTS/state.json"
```

- **`start_guided_task`** · For a new project, start below. Use `example` for the public tapping data or `own` for your standard BIDS-NIRS data.
- **`bind_task_data`** · If Guide is already active and waiting for binding, skip the start command. In the binding block, use `state.json` in place of `started.json`.
- **Records already bound** · Skip both writes. Go to **Preflight the recordings**. If an attempt is active, [[resume that attempt|Harness-Export]].

Each block reads the revision from the saved `next_request.body`. The checks stop a mismatched action before sending it. Run these Bash or Zsh blocks one at a time.

### Start Guide

```bash
MODE="example"
python - "$RECEIPTS/state.json" "$MODE" <<'PY' | \
  python cli.py task start_guided_task --project-id "$PROJECT_ID" --input - > "$RECEIPTS/started.json"
import json, sys
request = json.load(open(sys.argv[1]))["next_request"]
if request["action"] != "start_guided_task":
    raise SystemExit("Check the current action.")
print(json.dumps({"mode": sys.argv[2], "revision": request["body"]["revision"]}))
PY
python -m json.tool "$RECEIPTS/started.json"
```

### Bind the saved folder

Continue only when the latest reply requests `bind_task_data`. The request takes a revision. The service already has the folder path.

```bash
python - "$RECEIPTS/started.json" <<'PY' | \
  python cli.py task bind_task_data --project-id "$PROJECT_ID" --input - \
  --preflight --output "$RECEIPTS/binding.json"
import json, sys
request = json.load(open(sys.argv[1]))["next_request"]
if request["action"] != "bind_task_data":
    raise SystemExit("Check the current action.")
print(json.dumps({"revision": request["body"]["revision"]}))
PY
```

Check the records and any diagnostics. If the folder is wrong, stop and select or create a project with the correct data root. On a revision conflict, read the latest state and inspect the change before making a new request.

Before preflight, keep the selected recording IDs and the matching events files together. For [[native recordings|Native-Recordings]], check whether the task uses a separate events table or embedded markers.

## Preflight the recordings

This read works for both branches. The saved report supplies the revision used on the next page. Use a fresh output filename for a repeat check.

```bash
python cli.py task read_task_state --project-id "$PROJECT_ID" \
  --preflight --output "$RECEIPTS/preflight.json"
python -m json.tool "$RECEIPTS/preflight.json"
```

Look for `preflight_status` equal to `completed` and five entries in `batch_preflight.inspections` for the full example. Check each ID, `diagnostics`, `short_channels`, `short_distance_mm` and effective `event_counts`. Compare `raw_event_counts` with `excluded_conditions` when a label is missing.

For `sub-01_task-tapping` in example mode the report shows 30 events each for `Tapping/Left`, `Tapping/Right` and `Control`. Two raw `15.0` entries are excluded by the example policy. The recording has 16 short channels at the reported 10 mm threshold. Your own data can differ.

**Optional** · To investigate two recordings without changing the binding, use a separate read.

```bash
python cli.py task read_task_state --project-id "$PROJECT_ID" \
  --input '{"record_ids":["sub-01_task-tapping","sub-02_task-tapping"]}'
```

This limits inspection. The formal scope still comes from the prepared plan. When every intended recording supports the comparison, continue to [[Harness analysis|Harness-Analysis]].
