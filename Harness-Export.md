**AI assistant and CLI · 4 of 4** · Continue from [[Harness analysis|Harness-Analysis]] with the completed formal receipt. Keep terminal B open.

You need `PROJECT_ID` and the path to `RECEIPTS/formal.json`. If the reply never arrived, use **Recover an interrupted submission** below first.

| Value to keep | Where to use it |
| --- | --- |
| Formal `attempt_id` | Becomes `RUN_ID` for review, export and recovery. The archive action calls this same value `attempt_id`. |
| `snapshot_id` | Check that review and export use the same saved execution. |
| `review_id` | Keep it with the proposed file list. |
| `package_path` | Locate the ZIP on the server after export. |

## Prepare the file list

Use the formal attempt ID, even when a recording has a similar name. The helper below checks the project and status, then `preview_export` lists the proposed files without creating a ZIP.

```bash
RUN_ID="$(python - "$RECEIPTS/formal.json" <<'PY'
import json, os, sys
run = json.load(open(sys.argv[1]))
if run["project_id"] != os.environ["PROJECT_ID"] or run["status"] != "completed":
    raise SystemExit("Check the formal project and status.")
print(run["attempt_id"])
PY
)" &&
python cli.py task preview_export --project-id "$PROJECT_ID" \
  --input "{\"run_id\":\"$RUN_ID\"}" > "$RECEIPTS/review.json"
python -m json.tool "$RECEIPTS/review.json"
```

Match `project_id` and `snapshot_id` across `review.json` and `formal.json`. Check that `review.json` has the same `run_id` as the `attempt_id` in `formal.json`. Keep the `review_id` and read the entire `contents` list. Check the actual settings, results and warnings using the run's saved evidence or [[Results and export|Results-and-Export]]. A file list alone cannot show which values or identifiers are in the tables.

```prompt
For this formal run, show the comparison and settings, included and
excluded recordings, counts, findings, warnings and proposed file list.
Point to the saved evidence. Flag identifiers or sensitive content.
Stop before export and leave all files local for my review.
```

**Review the contents yourself and confirm the exact run before export.** A plan signature, an archive signature or a successful job cannot stand in for this decision. If the choice changes, show the revised contents again. If you cancel, the run stays available.

## Export only after personal confirmation

After your review, you can delegate the selected export using this prompt. Substitute the full IDs.

```prompt
I have reviewed and approve export of PROJECT_ID, formal run RUN_ID,
snapshot SNAPSHOT_ID. Repeat preview_export and stop if the scope,
snapshot or files changed. Export only this run, verify it and return
the package location and receipt. Keep the run unarchived and do not upload.
```

If you are running the CLI yourself, repeat `preview_export` immediately before export with a fresh review filename. Check the scope, saved snapshot and file list against the review you approved. Stop and review again if anything changed. Then call `export_formal` with the same run ID. The command writes a JSON receipt to the client. The ZIP is at the server's `package_path`.

```bash
python cli.py task export_formal --project-id "$PROJECT_ID" \
  --run-id "$RUN_ID" --output "$RECEIPTS/export.json"
python -m json.tool "$RECEIPTS/export.json"
```

Check that `verified` is true. Compare `project_id`, `run_id`, `snapshot_id` and the full `contents` list against `review.json`. Use the identifiers from your own receipts, even when the file count matches a screenshot. The next command assumes this machine can read both the local receipt and the ZIP at the reported path. For a remote service, verify the ZIP on the server or set `PACKAGE` to the transferred local copy.

```bash
PACKAGE="$(python -c 'import json,sys; print(json.load(open(sys.argv[1]))["package_path"])' "$RECEIPTS/export.json")"
python cli.py verify-package "$PACKAGE"
```

Expect `Package Verification: PASS`. Keep the receipt with the file. Use [[Reviewing a package|Reviewing-a-Package]] to inspect or relink it in a separate workspace.

## Archive separately when requested

The direct export leaves archiving to a separate action. To archive the verified run, submit the same formal ID as `attempt_id` and the chosen signature as `archived_by`. Keep the returned local archive with the project. The WebUI combines the reviewed download and local archiving. Replace `Example Reviewer` below with the intended name.

```bash
python cli.py task archive_formal --project-id "$PROJECT_ID" \
  --input "{\"attempt_id\":\"$RUN_ID\",\"archived_by\":\"Example Reviewer\"}"
```

In **Runs → Execution History**, compare the plan and archive entries. Archiving locally does not publish the ZIP.

## Recover an interrupted submission

```prompt
Reattach to the existing project. Recover the submission using the saved
key for that stage. Report its ID, status and pending action. If the
formal run finished, show the proposed files. Stop before any duplicate
submission or export.
```

Keep `PROJECT_ID` and the original receipts directory. For a lost formal response, use the original formal key. For a preview, change the source filename to `start_preview.json`. Save the recovery output under a fresh name.

```bash
python - "$RECEIPTS/start_formal.json" <<'PY' | python cli.py task recover_submission --project-id "$PROJECT_ID" --input - --output "$RECEIPTS/recovery.json"
import json, sys
body = json.load(open(sys.argv[1]))
print(json.dumps({"idempotency_key": body["idempotency_key"]}))
PY
```

Read `recovery.json` and compare the project, confirmation and attempt. If it contains the completed formal result, use that file in place of `formal.json` in the review step. If the attempt is running, follow `read_preview` or `read_formal`. Use the recovered ID in `{"attempt_id":"ATTEMPT_ID"}` with `--input` and `--wait`. To stop an active preview, check its ID and use `cancel_preview` with the same form of input. Use `read_task_history` to review previous attempts.

If the export response was lost, check for the existing package before trying another export.

```bash
python cli.py task read_export --project-id "$PROJECT_ID" \
  --run-id "$RUN_ID" --output "$RECEIPTS/recovered-export.json"
```

See the [harness recovery instructions](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_harness.md#resume-after-interruption) for revision conflicts and changed approvals.
