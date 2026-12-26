Run the [finger-tapping example](https://doi.org/10.5281/zenodo.5529797) from files on disk. Use the [[verified v1.3.4 checkout|Upgrade]] and its active Python environment. Run the commands from the directory containing `cli.py` and `configs/`. The WebUI server can stay off.

**Check the question first.** This Flow fits a general linear model (GLM) for each recording. It estimates the **mean of left and right tapping minus control**. For left tapping alone, use [[Guide|Guided-Task-Analysis]] or the [[guided task CLI|Harness-Data]]. Changing only the data path leaves the model unchanged.

## Optional prompt for an assistant

Set `DATA_ROOT` to the extracted folder in the assistant's local environment. If you are running the commands yourself, start at step 1.

```prompt
Use the local file CLI and configs/demo_task_glm_real.json. Create
a fresh workspace. Confirm the contrast averages both hands before
subtracting Control. Validate, compile and discover DATA_ROOT.
Check that the dry run lists the five intended IDs. If they match,
run and report all statuses, exclusions and proposed files.
Wait for my review before exporting or sharing anything.
```

## 1. Prepare a separate workspace

Start with a fresh `outputs/tapping` directory. If it already contains work, choose another directory and use it consistently in every command. Use the first two steps of [[Installation]] to install the `api,mne` extras. You can leave the WebUI server off. Download and extract the example. The data root is the directory containing `sub-01` through `sub-05`. Replace the path below. Shell examples on this page use Bash or Zsh.

```bash
DATA_ROOT="/absolute/path/to/extracted/dataset"
python cli.py backends
python cli.py validate configs/demo_task_glm_real.json
python cli.py compile configs/demo_task_glm_real.json --outdir outputs/tapping
```

Keep the no-data plan in `outputs/demo` separate. Open `outputs/tapping/compiled/plan.json` before proceeding. For the ordered conditions `Tapping/Left`, `Tapping/Right` and `Control`, the example weights are `[0.5, 0.5, -1.0]`.

## 2. Check what will run

```bash
python cli.py discover bids-nirs-tapping --outdir outputs/tapping --data-root "$DATA_ROOT"
python cli.py dry-run outputs/tapping --outdir outputs/tapping
```

The complete example should show **5 planned runs**. Compare the IDs with `outputs/tapping/compiled/run_table.csv`. Each recording in `compiled/data_manifest.json` should point to its matching events table. Read `derivatives/reports/run_report.md` under the same workspace for the planned scope.

Stop here if the count or event mapping is wrong. A dry run enumerates recordings without testing whether the model can be fitted. See [[Troubleshooting]] for zero runs or ambiguous event tables.

**Running a subset?** Use a separate workspace. Append the same filter, such as `--participant-label sub-01`, to both `dry-run` and `run`. A filter on the planning command alone leaves execution unrestricted.

## 3. Execute the plan

```bash
python cli.py run outputs/tapping --outdir outputs/tapping --data-root "$DATA_ROOT"
```

Save the **Attempt ID** printed at the end. The expected counts for this example are five successful, zero failed and zero skipped. Check all three counts, even when some tables already exist.

If a recording failed or was skipped, inspect `outputs/tapping/logs/failure_manifest.json` and [[troubleshoot the run|Troubleshooting]] before exporting.

## 4. Review and export

Start with `outputs/tapping/logs/execution_summary.json`. Then check the contrast, channel tables, exclusions and methods using [[Reading results|Reading-Results]]. Review the selected results, recording IDs, exclusions, warnings and file contents personally. When an assistant is running the commands, have it stop here for your export confirmation.

```bash
python cli.py export outputs/tapping --outdir outputs/tapping
python cli.py verify-package outputs/tapping/tapping_package.fnirsflow.zip
```

Look for `Package Verification: PASS`. The ZIP holds the available analysis files. Keep the recordings separately. Follow [[Reviewing a package|Reviewing-a-Package]] to import it into a fresh directory and compare a rerun with the original.

The [example Flow](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/configs/demo_task_glm_real.json) records the parameters and wiring. See the [CLI contract](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_public_api.md) for other commands.
