**Manual WebUI · 4 of 4** · [[Timeline and batch|Recording-Timeline]] → Results and export → [[Verify a package|Reviewing-a-Package]]

Use the **formal run ID** from the completed batch. A preview ID identifies just one recording. If you are still looking at a preview, [[run the confirmed batch|Recording-Timeline]] first.

1. Open **Runs → Execution History**. Select the matching entry and choose **Results**.
2. Check the ID in **Results Workspace**. **Back to latest** changes the selection.
3. For the tapping example, start with **QC Results**, then **Channel**. Find the left-minus-control estimate for the intended recording before moving to **Group**.

## Choose a result tab

| Tab | What to do |
| --- | --- |
| Artifacts | Read the Atom derivative locations table and match each step to its status and outputs. Use **Copy portable URI** for a reference within the project. Keep **Full paths** for troubleshooting on your own computer. Inspect the derivative file index for the saved files. |
| QC Results | Find the recording, select **View … channels** and use **Flagged only**. See the [channel QC example](https://github.com/tianzilei/fnirs-flow/wiki/Recording-Timeline) for the indices and missing values. |
| Channel | Match the file, `channel_idx` and `chromophore` to the contrast column. The guided example uses `guided_task_contrast_beta`. |
| ROI | Look for region-of-interest estimates. A run needs a channel-to-region mapping to produce these summaries. |
| Group | Check the contrast and contributing participants. Use [Reading results](https://github.com/tianzilei/fnirs-flow/wiki/Reading-Results) to trace a group estimate back to individual records. |

Use the scrollable table and **Next page** or **Previous page** when available. Look at the file column as you move between rows. If **source preview limited** appears, use the saved result file for the full table. An empty tab can mean that the Flow produced no such output.

### Match the saved group results

In **Artifacts**, stay on the same formal run. Under `derivatives/group/`, compare `channel_group_summary.csv` with `channel_group_summary.json` for the tapping example. Check `group_summary.json` for ROI summaries and `analysis_table.csv` for model inputs when those steps ran. A channel-only run can omit both files.

Match the source Atom, feature, chromophore and contrast. Verify participant IDs in the join audit, check exclusions and [[recalculate a participant mean|Reading-Results]] before interpreting the group estimate. Keep the precision in the files when comparing values. For results from a previous build, follow the [[rerun criteria|Upgrade]].

## Select exactly what to export

Choose **Export this run** from Results, or open **Export → What to export** and select the intended entry in **Export scope**.

| Selection | Check before continuing |
| --- | --- |
| Current project plan | The ZIP describes the compiled configuration. It can be useful before any execution. |
| Completed run | Match the displayed **Run ID**, recording count, timestamp and results. Choose this for a reproducible analysis with run evidence. |
| Methods only | Review the available methods text. Select a completed run to create its results ZIP. |

Open **Methods and references** for the selected scope. Use **Copy text** or **Download TXT** if you need the plain text. A planned procedure and a saved execution report answer different questions. Recheck the heading after changing the selection.

## Review and confirm the ZIP

**If you came from Guide**, **Export full analysis package** opens **Review ZIP contents** directly. Apply the same checks there and continue at step 3.

1. Read **Files to export** and **Excluded files**. Check the settings, included and excluded recordings, results, warnings, file names and potentially identifying content. Raw recordings stay outside the ZIP. Derived tables and names may still reveal study information.
2. Choose **Create ZIP**. In **Review ZIP contents**, compare the run ID and scroll through the proposed files. For an execution, look for the execution summary and the expected tables. If anything changed, review the revised list.
3. Choose **Cancel** to keep the run and any prior ZIP unchanged. For a new local run archive, enter the intended name in **Operator Signature**. The plan and archive signatures are recorded separately.
4. After your personal review, choose **Confirm & Create ZIP**. Keep the verified download. Use **Download ZIP** if offered.

![Review ZIP contents with a formal run ID, file list, archive signature, Cancel and Confirm and Create ZIP.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/export-review.png)

## Find the run again

The WebUI archives a newly exported run locally after verification. Keep its archive with the project. **Runs → Execution History** still shows the attempt and its signatures. Re-exporting that run preserves its original archive. A plan-only export leaves runs in place.

If archiving fails, keep the verified ZIP. Reopen **Export → What to export**, check the run ID again and retry from **Create ZIP**. To inspect the download independently, use [[Import and project history|Import-and-History]] or [[verify the ZIP from the CLI|Reviewing-a-Package]]. The [[direct harness export|Harness-Export]] has its own separate archive action.
