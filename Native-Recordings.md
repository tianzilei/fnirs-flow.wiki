Start with the original recording and its companion files. For vendor exports that already contain haemoglobin concentrations and frozen study manifests, use [[Vendor-processed Hb|Vendor-Processed-Hb]] instead.

## Find recordings

Use the [[v1.3.4 source checkout|Installation]] with the MNE backend. Run these Bash or Zsh commands from its root. Replace the path with an extracted directory and put each new workspace outside it. Keep the inventory local because it can contain source paths.

```bash
python -m pip install -e ".[mne,acquisition,scientific]"
DATA_ROOT="/absolute/path/to/recordings"
python cli.py discover local-study --data-root "$DATA_ROOT" --outdir outputs/local
```

Inspect `data_manifest.json` and `run_table.csv` in `outputs/local/compiled/`. A path-derived run key can change after a move. Verify participant, visit and run identities against the study table before grouping.

| Input | Check before proceeding |
| --- | --- |
| MATLAB CW `.nirs` | Use pre-v7.3 files with regular times in seconds, positive intensities, a complete wavelength set for each active pair and explicit probe units. Check marker column numbers even if earlier columns are empty. |
| NIRx | Keep the `.hdr`, `.wl1`, `.wl2` and the remaining MNE vendor companions together. Check trigger alignment and any `frame_base_verified=false` flag against acquisition evidence. |
| Aurora | Keep `<run>_config.hdr` and its matching configuration JSON beside the wavelength and trigger files for `<run>`. |
| BIDS-style `*_nirs.snirf` and OMM | Keep converted trees separate. A same-stem MATLAB file takes precedence over the NIRx header in one folder. Other folders, stems or converted files can add separate runs. |

The file command writes a discovery workspace. In the WebUI, select the data in [[Projects and data|Projects-and-Data]] and inspect the preflight and [[raw channels|Raw-Channels]] before a guided preview. Check the event source in the manifest. A matching explicit events table takes precedence over embedded task events. The raw reader still shows acquired annotations.

### Stage a MATLAB recording

Use a separate folder containing the original MATLAB recordings and companions. This optional conversion reconstructs events from those inputs. Incorporate edits from a separate events table in the task workflow.

```bash
python cli.py prepare-nirs /absolute/path/to/matlab-files --outdir outputs/staged
```

Read every status in `outputs/staged/recordings.json`. Successful conversions remain on disk if another input fails. Compare the source, sidecar and output digests, effective units and `duration_basis` before using the staged SNIRF and any generated events table. Supply study metadata separately for BIDS submission.

## Select Kernel moments and QC inputs

For Kernel Flow Moments SNIRF use `kernel_reader` with `data_type=time_domain`. Verify a shared, uniform clock across the three blocks. Only `moment_order=0` gives photon counts suitable for intensity-to-optical-density conversion. Orders 1 and 2 retain their own units as miscellaneous channels.

For paired exclusion in an [[expert Flow|Flow-Editor]], connect **QC Metrics** output `qc_report` to **First-Level GLM** input `qc_exclusions`. A flag on either wavelength masks both haemoglobin series of that pair. Inspect `data_quality.qc_excluded_indices` and `channel_indices` for the original indices. A disconnected report remains descriptive. Check each separate analysis branch for its own QC policy.

## Investigate missing triggers

Use measured triggers whenever available. To explore possible timings from Hb, choose protocol-appropriate durations in seconds and document the preprocessing and search settings. The following values illustrate a search that includes an impulse.

```bash
python cli.py infer-stimuli "$DATA_ROOT" --outdir outputs/candidates \
  --durations 0 8 24 --hrf-model spm --polarity either \
  --min-score 0.6 --min-fraction 0.5 --min-separation-s 12 --baseline-s 8
```

Inspect `support_mode_used`, `support_groups`, `pairs_excluded` and warnings. In paired scoring a positive response favors rising HbO and falling HbR relative to the template. Negative polarity reverses the directions. A score measures shape agreement. No peaks is a valid outcome.

The **Hb Stimulus Inference** Atom emits `HbStimulusCandidates`. Keep these separate from measured events on the [[timeline|Recording-Timeline]]. Check misses, extra peaks and timing errors against held-out triggers. Using the same signal to choose timings and claim independent evidence of activation would bias the result.

## Model repeated observations

For a long table, supply one continuous outcome and one feature per fit. This example assumes columns named `estimate`, `participant`, `visit`, `condition` and `stage`, with replication within visits. Adjust the factors to the protocol.

```bash
python cli.py fit-mixed observations.tsv --outcome estimate --group participant --nested visit \
  --factor condition --factor stage --interaction condition:stage --output model.json
```

The fit uses participant and within-participant visit intercepts. Omit `--nested visit` for a single level. Inspect reference levels, variance components, warnings, convergence and uncorrected p values. Account for multiple outcomes when interpreting results. For a participant summary, see [[Reading results|Reading-Results]]. For model assumptions and command options, see the [native recording and Hb guide](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/native_recordings_and_hb.md).
