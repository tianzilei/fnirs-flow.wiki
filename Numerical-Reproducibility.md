A passing test count tells you which cases ran. To assess an analysis, trace a known input through the reader, plan, fitted result and exported file. Keep the reference value, units, tolerance, observed error and reason for each comparison.

## Design a regression test

1. Reproduce the failure with a small input and an independent expected answer. Include a valid neighbor, a boundary and an invalid input. Check the earliest validation point and the downstream effect on saved data.
2. Compare IDs, shapes, sample indices, condition names, masks and counts exactly. For floating-point outputs, choose [tolerances by quantity](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#tolerance-levels) before measuring error. Repeat with changed scales and row orders where relevant.
3. Reload the exported artifacts. Verify the feature and participant keys, precision, units, exclusions and uncertainty. Keep diagnostic evidence separate from the qualifying coverage run.

| Change | Example to check |
| --- | --- |
| [Event and Hb readers](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#event-times-and-processed-hb) | At 10 Hz, zero and a tiny positive duration have different sample lengths. Compare both with the audit, design and preview. |
| [Design and solver](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#design-solvers-and-time-series) | Combine decimal terms before rounding. With columns `[x, y]`, the expression `0.1*x + 0.2*x - 0.3*x + y` gives `[0, 1]`. Check an exact fit and undefined t statistics. |
| [Participant summaries](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#participant-summaries-and-clusters) | One participant with repeats `[1e16, 1, -1e16]` contributes one estimate of 1/3 in either order. Compare channel and ROI summaries and the model input. |
| [Concurrent imports](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#reference-data-and-concurrent-imports) | In one isolated process, release 16 threads together per phase. Verify one manager, 16 independent successful creates and one winning same-batch create with 15 HTTP 409 responses. Read every record back from disk. |

## Set up real references once

Follow the [local configuration instructions](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/README.md#one-time-local-setup). Use pytest in the launching interpreter. Configure main MNE 1.12 and separate Cedalion MNE 1.9 environments with the scientific dependencies, pytest and coverage with TOML support. Set absolute paths in the ignored `.env.pytest.json` at the repository root. Environment variables take precedence.

Supply the tapping data, BOXY and pPOD recordings, SPM solver, reference results and matching Octave or MATLAB setup. Check each edition's fixture requirements. The suite expects these resources to exist locally. Keep local paths, recordings and licensed tools out of commits.

## Run and audit each checkout

From the root of the checkout under review, run the following command on its own.

```bash
python -m pytest
```

The [entry point](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/tests/conftest.py) runs [three test groups](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/tests/full_suite.py). Extra arguments such as `-q`, a file path or a selection filter switch to ordinary pytest selection. Use those for diagnosis.

1. Open the fresh directory under `outputs/pytest/`. Reconcile main, Cedalion and SPM test IDs with the expected inventory, logs and JUnit XML. Each ID must run once. Include the repository's real-data and reference cases.
2. Require exit code 0 and **zero failures, errors, skips and warnings**, including third-party warnings. Resolve missing dependencies and inputs. Keep failed logs and repeat the complete run after a fix.
3. Recompute the totals using only this run's three raw coverage databases. Compare with `combined.db` and `coverage.json`. Include every Python module under `fnirs_flow/`. Require **100% statements and 100% branches** with zero missing statements, missing branches or partial branches. Check counts before rounding.
4. When reviewing both editions, repeat the procedure in the other repository. Each must qualify independently. Keep earlier attempts, targeted tests, external scripts and the other checkout's traces separate.

See the [independent acceptance rules](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#independent-acceptance-run) and [evidence checklist](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/numerical_reproducibility.md#review-evidence). Record browser and package checks separately in the [[release review|Project-Development-Guidelines]]. For previously published analyses, see [[Upgrade]].
