You can verify a `.fnirsflow.zip` and inspect its contents without the original recordings. A **plan** describes intended steps. A **run** also carries execution evidence and the available results.

- **Checking a download?** Follow step 1 through `Package Verification: PASS`.
- **Reviewing a collaborator's results?** Import a read-only copy, then use the table in step 2.
- **Reproducing the analysis?** You also need the original data and a compatible backend. Follow step 3 with a run ZIP.

## 1. Verify and import a copy

Use the active environment from [[Installation]]. The default path below comes from its optional plan-only export. In Bash or Zsh, replace the first path with the file you received, or use `outputs/tapping/tapping_package.fnirsflow.zip` from the [[CLI tutorial|Command-Line-Workflow]].

```bash
PACKAGE="outputs/demo/demo_package.fnirsflow.zip"
python cli.py verify-package "$PACKAGE"
```

Continue when the check reports `Package Verification: PASS`. If verification fails, keep the original file unchanged and check the reported issue with the sender. Use an empty destination for each import.

```bash
python cli.py import-package "$PACKAGE" --outdir outputs/review
```

Expect `Read-only: True` and `Relinked: False` when importing without a data root. Note the quarantine count. You can inspect the workflow even when execution of a custom Atom requires a trust decision.

## 2. Identify the contents

In `outputs/review/`, follow the files in this order. These locations describe the tutorial packages. For other archives, follow the paths in `manifest.json`. Execution files may be inside a run-specific directory.

| Question | Where to look |
| --- | --- |
| What did the sender include or omit? | `manifest.json` lists members, size limits and `excluded_members`. Both plans and runs can use the `reproducibility_package` profile. |
| What was specified? | Compare `flow.json`, `plan.json` and `execution_dag.json`. Check the condition order, contrast weights and model settings. |
| Did an analysis run? | In the CLI run ZIP, `execution_summary.json` records the attempt ID and counts. Inspect `failure_manifest.json` and the available `derivatives/` tables. |
| Which methods were used? | A plan's `methods.txt` describes planned steps. Check the run's `derivatives/reports/methods.txt` against the execution summary when available. |
| What would I need to rerun it? | Check `RELINK_INSTRUCTIONS.json`, `data_manifest.json` when present and the backend requirements in `dependency_plan.json`. |

If you expected results but received only the plan, ask for the completed run's ZIP and its run ID. Verification checks the package. It cannot establish whether the contrast answers the research question.

### Did a model help prepare the analysis?

Look in `RELINK_INSTRUCTIONS.json` for the following records when present.

- `ai_generation` identifies how the Flow was drafted. A `generation_source` of `template` means the built-in template created the draft. A value of `external_model` identifies model-assisted generation.
- `ai_parameter_sources` lists accepted suggestions that still match the saved Atom settings.
- `ai_participant_mapping` records the accepted participant column mapping when available.

These records describe [[WebUI assistance|Using-AI]]. An [[external agent|AI-Agents]] can call the ordinary CLI directly. The absence of WebUI records cannot rule out that kind of assistance. Check the run itself to establish what executed.

## 3. Rerun only when the inputs are available

The following commands switch to the **tapping run ZIP** from the [[file CLI tutorial|Command-Line-Workflow]]. Verify that ZIP first if you used the plan in step 1. Import it into a new directory. The plan-only exercise has no discovered recordings. Install the MNE extras and point `DATA_ROOT` at the original dataset with the same relative file layout.

```bash
DATA_ROOT="/absolute/path/to/extracted/dataset"
python cli.py import-package outputs/tapping/tapping_package.fnirsflow.zip --outdir outputs/imported
python cli.py relink-data outputs/imported --data-root "$DATA_ROOT"
```

Check for `Missing: 0`. Resolve any missing inputs before proceeding. If a package contains quarantined executable Atoms, review their code and provenance. Keep unresolved Atoms quarantined and [[review trust in the WebUI|Import-and-History]] before rerunning them.

```bash
python cli.py rerun outputs/imported --outdir outputs/rerun
```

Record the [[build identity|Upgrade]] and both attempt IDs. Compare the new run counts, condition weights, channel tables and [[participant-level summaries|Reading-Results]] with the imported results. Keep the original and rerun in separate folders. If you need to change the Flow, fork the read-only import into an editable WebUI project.

## Before sharing

An editable `.fnirsflow` project can retain the full participant table and its revisions. Keep it with the study data. The ZIP excludes raw recordings and the original participant table, but derived tables, filenames and identifiers still need review. Review the selected run and its contents personally before sharing, including when an assistant prepared the analysis.

See the [package specification](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/package_profile_spec.md) for size limits, archived runs and older formats.
