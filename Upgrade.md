The [26 December 2026 release](https://github.com/tianzilei/fnirs-flow/releases/tag/v1.3.4) replaces the 25 December build. Both report `1.3.4` and use the same filenames. Keep the original data, Flow, plan and results in their own directory before upgrading.

## Identify your build

- **Source checkout** · Run `git rev-parse HEAD` in the directory containing `cli.py`. The reissued tag points to [`dda2462f7949cfad515c20275dadf738cacf1032`](https://github.com/tianzilei/fnirs-flow/commit/dda2462f7949cfad515c20275dadf738cacf1032). A local tag can still point to the earlier commit. If the hashes differ, follow [[Installation]] in a fresh parent directory. Keep any local changes in your original checkout.
- **Installed wheel** · Check the digest of the downloaded wheel you installed. The package version and the WebUI health response alone cannot distinguish the builds. If you lack a record of the digest, install from a verified download in a clean environment.

## Install the reissued wheel

Use this route to run the packaged WebUI. For the Wiki commands that use `cli.py` and `configs/`, follow the [[source installation|Installation]] instead.

Download `SHA256SUMS` and **both** files listed below from the [release assets](https://github.com/tianzilei/fnirs-flow/releases/tag/v1.3.4) into an empty directory. Choose the named `.tar.gz` distribution in the asset list. GitHub also generates source archives with different checksums.

| File | SHA-256 |
| --- | --- |
| `fnirs_flow-1.3.4-py3-none-any.whl` | `89d7e03c62f5e8e19c04e4d6b2e8c987740391f0889cc083362aa0802eeb2fae` |
| `fnirs_flow-1.3.4.tar.gz` | `cff0f1a4658e755cef7dbb9911c11e9d31b2fcf3ac5500a4e5b288dbfe28190f` |

From the download directory, run `shasum -a 256 -c SHA256SUMS` on macOS or `sha256sum -c SHA256SUMS` on Linux. Both files should report `OK`. In PowerShell, compare each hash below with the table, ignoring letter case.

```powershell
Get-FileHash -Algorithm SHA256 -Path .\fnirs_flow-1.3.4-py3-none-any.whl, .\fnirs_flow-1.3.4.tar.gz | Format-List Path, Hash
```

Stop on a mismatch. Activate a fresh Python environment. If you deliberately reuse an environment with the original build, stop its server, check `python -m pip show fnirs-flow` and remove that copy with `python -m pip uninstall fnirs-flow` first. Pip can keep an older installation with the same version.

```bash
python -m pip install "fnirs_flow-1.3.4-py3-none-any.whl[api,mne]"
python -m pip check
fnirs-flow backends
```

Set `FNIRS_ALLOWED_PATH_ROOTS` as in step 3 of [[Installation]] and start the server with `fnirs-flow webui`. Record the wheel digest or source commit alongside the run ID and environment.

## Decide what to rerun

| What changed? | Action |
| --- | --- |
| Counts, signal values, events, sample bounds or time units were ambiguous or lost precision | Reimport the originals. Check the [timeline](https://github.com/tianzilei/fnirs-flow/wiki/Recording-Timeline) and [Hb metadata](https://github.com/tianzilei/fnirs-flow/wiki/Vendor-Processed-Hb) before repeating affected steps. |
| Condition order, named weights, input values, centering or model scaling changed the fit | Check the saved and compiled contrasts. Refit affected models and regenerate downstream statistics. |
| Only participant weighting, the summary denominator or label adjacency changed | Rebuild the affected [group summaries and reports](https://github.com/tianzilei/fnirs-flow/wiki/Reading-Results) from verified estimates. |
| Only the display rounded a value | Compare the saved and exported values. If both are correct, keep the fit. |

Keep previous results available for comparison. See the [upgrade notes](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/CHANGELOG.md#upgrading-from-the-original-build) and [criteria for assessing earlier results](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#assess-earlier-results).
