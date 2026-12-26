To trace a group estimate back to its recordings, start with the run ID and contrast. Find the correct files for the way you ran the analysis.

| Starting point | Where to look |
| --- | --- |
| [File CLI](https://github.com/tianzilei/fnirs-flow/wiki/Command-Line-Workflow) | All relative paths below start in `outputs/tapping/`. |
| [WebUI](https://github.com/tianzilei/fnirs-flow/wiki/Results-and-Export) | Select the run under **Runs → Execution History**, then open **Results → Artifacts**. Use the file locations for that run. |
| [Imported ZIP](https://github.com/tianzilei/fnirs-flow/wiki/Reviewing-a-Package) | Start with `manifest.json`. A plan-only ZIP has no fitted estimates. |

## Was the whole batch processed?

Open `logs/execution_summary.json` and find `attempt_id`. Match it to the ID printed by `run`. Compare `total_runs`, `successful_runs`, `failed_runs` and `skipped_runs` with the intended scope. Check `run_results` for each recording and `logs/failure_manifest.json` for failures.

The dry-run report, `derivatives/reports/run_report.md`, can still be present after execution. Its list of planned runs tells you what was requested. Use the execution summary to establish what finished.

## Which comparison did the model estimate?

Open `compiled/plan.json` and match the contrast name to the corresponding column in a channel CSV. Match each weight to its condition by name. The table shows three task labels shared by the tutorials. Check the full condition list in each plan, including any additional labels with zero weight.

| Example | Tapping/Left | Tapping/Right | Control | Interpretation |
| --- | ---: | ---: | ---: | --- |
| Guided example on this Wiki | 1 | 0 | −1 | Left tapping minus control |
| Bundled CLI Flow | 0.5 | 0.5 | −1 | Mean of left and right tapping minus control |
| [AI Assist template](https://github.com/tianzilei/fnirs-flow/wiki/Using-AI), first contrast | 1 | 0 | −1 | Left tapping minus control |
| AI Assist template, second contrast | 0 | 1 | −1 | Right tapping minus control |

A zero weight keeps a condition out of the comparison while allowing it in the fitted model. To compare estimates across two runs, check the condition order, weights, short-channel policy and model settings as well as the recordings.

## Trace one channel through the tables

**Worked example** · In the bundled file CLI run, follow channel `0`, `hbo` and `bilateral_tapping_vs_control`. Use your own run's labels if they differ.

1. Open `derivatives/channel/sub-01_task-tapping_channel_results.csv`. Pick one row and note `channel_idx` and `chromophore`. The example reports the estimate in `bilateral_tapping_vs_control_beta`.
2. Match the individual `channel_idx` to `channel` and check both `chromophore` and `contrast` in `derivatives/group/channel_group_summary.csv`. Read `n_subjects` alongside `mean_beta` and `std_beta`. The group summary averages repeated observations within each participant first.
3. If the count is unexpected, inspect `participant_join_audit.csv` and `participant_exclusion_manifest.csv` in the group directory. Verify the participant mapping before interpreting the group value.

In the complete example, the group row for channel `0` and `hbo` has `n_subjects = 5`. Its mean combines participants, so it can differ from the first recording’s estimate. The beta column is an effect estimate. If an expert Flow uses the optional AR(1) noise model, check the reported standard errors, residual degrees of freedom and channel diagnostics as well. Missing inference on an exactly fitted channel is not a zero p value. See the [MNE model contract](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_public_api.md#mne-task-glm-noise-model).

## Check participant weights and uncertainty

For a participant-level summary, separate source Atom, channel or ROI, chromophore and contrast. Average eligible repeats within each participant and feature, then average the participant estimates. Keep visit or condition keys needed by a repeated-measures model.

For example, two runs of 2 and 4 for one person give 3. Another person with a single run of 7 contributes 7. The group has `n_subjects = 2`, mean 5 and sample standard deviation √8. The sample variance uses `n_subjects − 1` in the denominator. Reversing the run order should preserve these results. Compare the [[saved summary and model rows|Results-and-Export]] for the same feature.

With an exact MNE ordinary least squares fit, the coefficient estimate can remain valid while its t statistic is undefined. The Python result returns `NaN` for that statistic. Inspect `data_quality.not_estimable_channel_indices` and retain the missing inference. Substituting zero changes its meaning.

**Clusters based on labels** describe consecutive ordinals with matching surrounding text. `CH1 HbO` and `CH2 HbO` can be neighbors. Keep `CH3 HbR`, `S1_D1` and `S2_D9` separate. Spatial inference needs an explicit spatial model.

If an earlier build changed event bounds, fitted inputs, weights or summaries, [[decide what to rerun|Upgrade]] before comparing releases. The [participant and cluster checks](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#participant-summaries-and-clusters) give numerical examples.

## Which methods text belongs to the result?

Read `derivatives/reports/methods.txt` for the run. Check coverage, deviations and references against the execution summary. In the WebUI select the run in **Export Package** and open **Methods and references**. Selecting the current plan gives a prospective description instead.

If you changed the Flow after this run, keep the run's original report with its results. A new run creates evidence for the revised settings. Older runs may have no saved report, and a failed report write can leave the result tables intact.

For imported archives, use the file locations in [[Reviewing a package|Reviewing-a-Package]]. For preconverted signals, follow [[Vendor-processed Hb|Vendor-Processed-Hb]].
