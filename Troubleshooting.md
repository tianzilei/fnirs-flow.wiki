Start at the first step that gave an unexpected result. Keep the original Flow, run ID and output directory until you know which step needs to be repeated.

If an operation timed out, look up the original request before retrying it. A lost reply can hide a successful submission.

## Installation and startup

**System says 1.3.4 but the behavior differs.** Check the [[reissued commit or wheel digest|Upgrade]]. An existing tag, cached download or installed package can predate the reissue. Use a fresh directory, verify the files and restart the server from the intended environment. Reload the browser with its cache bypassed and check the service address.

**Validation passed, but the task backend is missing.** Validation can run with only the core dependencies. In the same terminal you use for execution, check which interpreter is active.

```bash
python -c "import sys; print(sys.executable)"
python cli.py backends
```

If `mne_nirs` is unavailable, activate the intended environment and install `python -m pip install -e ".[api,mne]"` there. Keep Cedalion in a [[separate environment|Developer-Guide]].

**The WebUI does not open.** Check the server terminal for missing API dependencies. If port 8000 is busy, run `python cli.py webui --port 8001` and visit [the service on port 8001](http://127.0.0.1:8001). Set `FNIRS_TASK_API_URL` to that same address in the client terminal. If the browser shows the width notice, widen the window to at least 900 CSS pixels.

## Data and plan checks

| Symptom | What to check |
| --- | --- |
| The WebUI rejects the folder | Set `FNIRS_ALLOWED_PATH_ROOTS` in the terminal that starts the server. Include the absolute dataset root and restart the server. See the [setup commands](https://github.com/tianzilei/fnirs-flow/wiki/Installation). |
| Discovery lists files but zero runs | For the BIDS-NIRS example, check that the extracted root contains `sub-*` directories with files ending in `_nirs.snirf`. Check the **Runs** count separately from **Files**. |
| `Ambiguous BIDS events` | Inspect the reported paths. More than one events table matches at the same directory level. Resolve the filename or acquisition labels, then repeat discovery. |
| A condition is missing | Check the selected recording, its `events_path` in the manifest, the exact `trial_type` values and any excluded conditions. |
| Short-channel regression is unavailable | Check the geometry and the reported number of channels below the threshold. If omission fits the analysis plan, enter the reason. |
| A generated Flow fails validation | Review the unresolved parameter list. The [developer guide](https://github.com/tianzilei/fnirs-flow/wiki/Developer-Guide) explains the expected block for a new draft. |
| AI Assist cannot reach a provider | Save the model selection and test it in [AI Settings](https://github.com/tianzilei/fnirs-flow/wiki/AI-Settings-and-Suggestions). To draft without a model, select **Local template**. |
| Compilation stops after editing a reviewed AI Flow | Save the edited Flow. Use **AI Assist → Review saved parameters** to validate and approve the current settings. |
| Processed-Hb discovery reports missing inputs | Check all four filenames in the [input table](https://github.com/tianzilei/fnirs-flow/wiki/Vendor-Processed-Hb). Keep the manifest and signal roots distinct when the files are in different directories. |

## Channels and timeline

**No raw traces appear.** Check **Data → Dataset** for discovered SNIRF files. In **Raw Recordings**, choose a recording, remove search and cluster filters and select at least one channel. Use **Full recording** if the current range has no finite samples. See [[Raw channels|Raw-Channels]].

**An event is visible but there are no HbO/HbR curves.** Check the representative-pair message and the signal intervals. Reset the view and confirm the preview belongs to this plan. For an older preview without a timeline, run the recording again. See [[Recording timeline and channel QC|Recording-Timeline]].

## Harness and CLI

**The host cannot create a project.** Check the server and trusted client environment for the creation credential. You can attach to an existing project using its full ID. If the server reports a revision conflict, reread `read_task_state` before changing the project. See [[data setup|Harness-Data]].

| Interrupted action | How to resume |
| --- | --- |
| Project creation | Use `recover_project_creation` with the saved creation key. Keep the returned project ID. |
| Preview or batch submission | Use `recover_submission` with the key saved for that stage. Read the returned attempt before submitting again. |
| Export | Use `read_export` with the formal batch ID. Check whether a verified package already exists. |
| `FileExistsError` or `Output file already exists` | Preserve the original request and receipts. Use a fresh filename for a new read. Check the original attempt before generating a new key. |

See [[setup and binding|Harness-Data]] and [[recovery commands|Harness-Export]]. In the WebUI, reopen the same project and inspect the active attempt. See the [interruption guide](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_harness.md#resume-after-interruption) for changed approvals.

## Execution and recovery

**The full analysis button is disabled.** Check that the current plan is confirmed and its own preview succeeded. Recheck changed settings and repeat the preview after a new confirmation. A failed, cancelled or older preview cannot unlock this batch.

**The command printed “Execution complete” but returned an error.** Compare the counts with the requested scope. Look for failed and skipped recordings, failure IDs and group errors. In a CLI workspace inspect `logs/execution_summary.json` and `logs/failure_manifest.json`. Check the data binding before repeating a skipped run.

## Package review

**The ZIP has no result tables.** Check whether the sender selected the current plan. For formal results, select the completed batch in **Export Package**, check the ID and review **Files to export**. A preview ID cannot select a formal batch.

**The ZIP exceeds the size limit.** The default limits are 10 MiB for the archive, 10 MiB for its extracted contents and 8 MiB per member. Review `size_policy` and any `excluded_members` in the manifest. For a trusted archive with larger declared limits, pass `--allow-large-package` to both `verify-package` and `import-package`. Other integrity checks still apply.

**Relinking reports missing files.** Compare `RELINK_INSTRUCTIONS.json` and the relative paths in `data_manifest.json` with the local directory. Point `--data-root` at the directory above those paths. Continue with [[Reviewing a package|Reviewing-a-Package]] after the missing count reaches zero.

## Browser regression checks

The Playwright runner launches its own API. Keep port `4173` free and choose an unused backend port with `export FNIRS_PLAYWRIGHT_BACKEND_PORT=18135` if `8000` is already occupied. Leave unrelated services running. If Node reports a conflict between `NO_COLOR` and `FORCE_COLOR`, remove the conflicting color settings in the test shell before rerunning. See [[WebUI acceptance|WebUI-Design-and-Acceptance]] for fixture paths and the browser commands.

## Before reporting an issue

If you need to [report an issue](https://github.com/tianzilei/fnirs-flow/issues), include the release, source commit or verified wheel SHA-256, operating system, Python version, failing step and a minimal example. Remove participant identifiers, local paths, credentials and private data from logs and screenshots.
