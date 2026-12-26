Use this experimental workflow when the instrument has already converted the signals to oxygenated and deoxygenated haemoglobin (HbO and HbR). For raw intensity recordings, use the [[guided task|Guided-Task-Analysis]] or the [[command line|Command-Line-Workflow]].

The workflow starts at the supplied haemoglobin time series. It cannot recover the original intensity, optical density, motion correction, filtering, short-channel regression or Beer–Lambert conversion. Establish units from the input provenance before reporting absolute concentrations.

## Check the four required inputs

Use the same input checks for both routes. For a visual inspection, open a separate expert project in the WebUI. For the file workflow, follow CLI steps 1–3 below.

The v1.3.4 CLI expects all four files below in the directory passed as `--manifest-root`. Point `--data-root` to the directory containing the corresponding signals and any external masks.

| File | What to check |
| --- | --- |
| `fnirs_signal_provenance.csv` | Each `fnirs_record_id` resolves to the intended signal file. |
| `analysis_population_manifest.csv` | The same IDs connect signals to the population. Check inclusion flags and the `record_pair_id` used as the analysis unit. |
| `fnirs_events.tsv` | Onsets, durations, event eligibility and condition labels match each recording. |
| `contrast_matrix.csv` | Each contrast names the intended model and regressors. The column order alone cannot define the comparison. |

See the [synthetic example](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/tests/integration/test_processed_hb_golden_path.py) for table headers and a matching signal layout. Its thresholds serve the software test only.

## Compare headers with the samples

Both readers check original numeric tokens and declarations. A point count of `3e0` is exactly three. `3.0000000000000001` is fractional and must be rejected. Resolve conflicting declarations, including aliases, at the source. A nonzero measurement too small to represent must never silently become zero.

For sample times 10, 11 and 12 s, the absolute end is 12 s and elapsed duration is 2 s. If a valid declaration disagrees with observed data beyond tolerance, retain the observed samples and investigate the [reader flags](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/vendor_processed_hb_analysis.md#reader-validation).

| Reader | Point count | Time |
| --- | --- | --- |
| `parse_vendor_processed_hb` | `HEADER_POINT_COUNT_MISMATCH` | `HEADER_END_TIME_MISMATCH` |
| `read_vendor_processed_hb` | `declared_points_mismatch` | `declared_start_mismatch` or `declared_end_mismatch` |

Before comparing HbT with HbO + HbR, match the sample times, channel identities and array shapes exactly. Broadcasting can hide misalignment. If an earlier import lost precision, [[reimport from the originals|Upgrade]] before fitting again.

## WebUI inspection

1. In a separate expert project, choose **Flow → Example Flow → Load Vendor Processed-Hb (Experimental)**. Review the replacement if prompted. Choose **Save** and check the dataset and manifest settings.
2. In **Data → Dataset**, select the matching source and choose **Find recordings**. Under **Vendor-processed Hb manifest join**, compare the eligible pairs per model. Use **Record status** to inspect **Missing** and **Frozen excluded** rows. Check record IDs, pair IDs, reasons, channel counts and expected fits.
3. If saved decisions are available, use **Header / QC decisions** to check **Warn** or **Fail**. Compare the observed value, threshold and policy ID before editing any inputs.
4. For a completed run, use **Runs** and **QC status** to inspect failed series, the solver, AR(1), IRLS convergence, design and covariance status. Verify that each intended channel and chromophore has a usable result. Follow [[Results and export|Results-and-Export]] for the selected run.

For separate manifest and signal roots use the explicit paths below.

## CLI 1. Check eligibility before fitting

Run these commands from the source directory after [[Installation]]. Replace both paths in Bash or Zsh. Install all three extras below. When v1.3.4 writes the run record, it imports both Statsmodels and MNE to record their versions.

```bash
python -m pip install -e ".[processed-hb,scientific,mne]"
MANIFEST_ROOT="/absolute/path/to/frozen-inputs"
SIGNAL_ROOT="/absolute/path/to/signals"
python cli.py validate configs/vendor_processed_hb_flow.json
python cli.py compile configs/vendor_processed_hb_flow.json --outdir outputs/hb
python cli.py discover vendor-processed-hb --outdir outputs/hb --manifest-root "$MANIFEST_ROOT" --data-root "$SIGNAL_ROOT"
python cli.py dry-run outputs/hb --outdir outputs/hb --data-root "$SIGNAL_ROOT"
```

Read `outputs/hb/derivatives/processed_hb_first_level/dry_run.json`. Compare `counts.eligible` with the intended population and inspect each record's `reason_code`. Resolve missing bindings and unexpected exclusions before fitting.

## CLI 2. Review the scientific settings

Open `outputs/hb/compiled/processed_hb_preset.json`. Discovery creates it once and preserves it on later discovery. If you reuse a workspace, inspect it for settings from a previous analysis.

1. Match `expected_channel_count` and `allowed_probe_roles` to the recording.
2. Set `channel_annotation_path`. Compare vendor channel numbers with the signal and mask.
3. Review time regularization, the study design, models and contrasts. Specify the solver, covariance and quality-control thresholds.
4. Compare any remaining `null` values with the [preset](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/configs/presets/vendor_processed_hb_v1.json).

Keep `scientific_parameters_frozen` set to `false` until the scientific choices are complete and reviewed. Setting it to `true` records that decision. The bundled experimental preset alone cannot support confirmatory inference.

## CLI 3. Run and inspect the outputs

After review and freezing, repeat the dry run with the same signal root.

```bash
python cli.py dry-run outputs/hb --outdir outputs/hb --data-root "$SIGNAL_ROOT"
```

Reopen `dry_run.json`. Run the fit only if the eligibility counts still match your intended population.

```bash
python cli.py run outputs/hb --outdir outputs/hb --data-root "$SIGNAL_ROOT"
```

Under `outputs/hb/derivatives/processed_hb_first_level/`, reconcile `run_manifest.csv` with `exclusion_manifest.csv`. Check `design_matrix_manifest.csv` and `residual_qc.csv` before reading `first_level_contrasts.csv`. Use `analysis_manifest.json` and `methods.txt` to trace the analysis.

The example declares 18 operations. Eight form the connected first-level workflow. The ten optional declarations alone do not establish that feature extraction or regression ran. See the [processed-Hb specification](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/vendor_processed_hb_analysis.md) for model definitions, window checks and output semantics.
