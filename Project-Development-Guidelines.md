Start with the user task you want to change and the evidence that will show it still works. The [architecture tests](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/tests/test_architecture_boundaries.py), [build configuration](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/pyproject.toml) and [public sync specification](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/PUBLIC_SYNC_SPEC.md) define the v1.3.4 rules referenced here.

| If you are changing… | Start with | Evidence to keep |
| --- | --- | --- |
| A method, default or parameter | **Preserve the scientific contract** | Effective values, units and a numerical comparison |
| A save, run or export | **Keep state consistent across clients** | Revisions, attempt IDs and recovery behavior |
| An API model or browser control | **Regenerate affected files** | Generated diff and [WebUI checks](https://github.com/tianzilei/fnirs-flow/wiki/WebUI-Design-and-Acceptance) |
| A release | **Test the change** and **Prepare a public change** | Independent coverage counts, package checks and reviewed manifest |

## Set up a development checkout

Use a separate checkout for builds and test projects. From the repository root, activate a [[Python environment|Installation]] with Python 3.10 or later. For WebUI work use Node.js 22.12 or later and the checked-in lockfile. The examples below use Bash or Zsh.

```bash
python -m pip install -e ".[dev]" build
npm --prefix webui ci
npm --prefix webui exec -- playwright install chromium firefox webkit
python cli.py backends
```

Check that `python cli.py backends` reports the backend needed by your fixture. For interactive work run `python cli.py webui --dev`. Keep trial data and generated analysis outputs outside the source tree. If a method needs a different scientific environment, follow the [[backend setup examples|Developer-Guide]]. Record the interpreter and backend that actually ran the test.

## Put the change in the right layer

| Change | Where it belongs | What to check |
| --- | --- | --- |
| Flow structure or migration | `fnirs_flow/flow/` and the existing compatibility loaders | Use `flow_atoms` and `edges` for new graphs. Exercise old input through the loader and keep public model imports working. |
| A method or parameter | `fnirs_flow/registry/` and the relevant validator | Check the default, allowed values, type, units, range, input and output schemas and backend support. |
| Planning | `fnirs_flow/compiler/` | Read declarative [operation contracts](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/fnirs_flow/execution/operations.py). Compilation must work without loading the execution orchestrator or scientific runtime. |
| Analysis and execution | `fnirs_flow/analysis/`, `adapters/` and `execution/` | Keep calculations separate from job orchestration. Adapters translate data and report provenance. Test a failed or skipped recording as well as a successful one. |
| Project actions and storage | `fnirs_flow/application/`, `domain/` and `infrastructure/` | Use the project store's public operations. Keep the API and CLI out of lower layers. Test revision conflicts and project isolation. |
| User interfaces | `fnirs_flow/api/`, the CLI modules and `webui/src/` | Keep input parsing and presentation here. Match the saved state, permission checks and result identity across clients. |
| Release tooling and fixtures | `tools/` and `tests/` | Use small, reusable fixtures. Give generated files a reproducible build command and a way to check their contents. |

### Check dependencies before adding an import

- Consult `ALLOWED_INTERNAL_DEPENDENCIES` in the architecture tests. Keep exceptions limited to the listed files and imports. The tests also track existing reverse dependencies and cap module sizes for the project store and processed-Hb pipeline.
- Keep HTTP routes in the appropriate router. A CLI command calls the application service directly. Only the server entry point in `cli_commands.py` may import the API package. If a lower layer needs information from a request, pass the value through the application layer.
- Use public `ProjectStore` operations from interfaces and application services. Leave access to `_base_dir` and `_bundles` inside the store implementation.

### Keep existing projects readable

For example, a legacy payload may contain `nodes` and `type`. Keep version conversion in the [Flow migration code](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/fnirs_flow/flow/migration.py) and centralize browser compatibility in [normalization.ts](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/src/features/flow/normalization.ts). Use `flow_atoms` and `atom_type` in current models and editors. Load an old fixture, save it, reload it and compare the identities, edges, settings and compiled operations. Test the documented [public imports](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_public_api.md) after moving a model.

## Preserve the scientific contract

**Example change** · Add a choice to an existing MethodAtom.

1. Define the default in `default_config`, fixed choices in `parameter_options` and the control, range, units, group and help in `parameter_specs`. Put validation in the operation validator. See the [parameter UI contract](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/method_atom_parameter_ui_contract.md).
2. In the editor, render the recorded type and current template options. Test a saved value from an older Flow, a new valid value and a rejected value. Save and reopen the graph. A numeric option should remain numeric.
3. Compile the example and inspect the effective value, port types and downstream steps. Check that the selected backend supports the operation. Explain any change to defaults or previously saved plans.
4. Run a small fixture. Match conditions and weights by label, record the signal stage and units, and compare expected values with the output. Preserve missing values and explain exclusions. Record the tolerance and its rationale for numerical comparisons.

For more examples see [[Flows and MethodAtoms|Flows-and-MethodAtoms]], [[Atom Library|Atom-Library]] and [[Reading results|Reading-Results]].

**Example review question** · If an old Flow lacks the new setting, which value will the compiler use? Save the answer alongside the old fixture and its compiled plan.

## Keep state consistent across clients

- **Concurrent edits** · Use the latest `ETag` as `If-Match` for a Flow save. Test a missing precondition and a stale edit. Preserve the local draft so the editor can reconcile it with the saved revision. See the [[save example|Developer-Guide]].
- **Guided execution** · Bind confirmation to the plan, preview recording and formal recording list. A new confirmation needs its own successful preview. Keep older results identifiable. Use distinct submission keys and recover the original attempt after a lost response.
- **AI and scripts** · Apply the same access, validation and integrity checks to equivalent requests. An authorized assistant may prepare, sign, run, inspect and retry. A signature records a supplied name and time. It cannot establish personal review.
- **Export** · Present the exact run, settings, inclusions, exclusions, results, warnings, files and sensitive content for the user's final review. Keep the work on cancellation. Repeat the review if the selection changes. Check the returned run and snapshot against the selected execution. See the [harness contract](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_harness.md#ai-operation-and-final-review).
- **Package integrity** · A formal export takes the batch ID. Keep raw recordings separate and use portable references. Test verification, read-only import, relinking and an editable copy. Check that relinking preserves the original evidence. Imported executable MethodAtoms stay quarantined until each has a recorded trust decision. Normal validation still applies. See the [package contract](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/package_profile_spec.md).

## Regenerate affected files

Follow the [Python configuration](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/pyproject.toml) for Ruff's Python 3.10 target, 120-character lines and import checks. The [TypeScript configuration](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/webui/tsconfig.json) enables strict checking and rejects unused locals and parameters. Use English in public documentation, comments and docstrings.

For API changes, edit the underlying models and routes, then run the [generator](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/tools/schema/generate_openapi.py). Inspect all three outputs. For WebUI changes, rebuild the packaged frontend.

```bash
python tools/schema/generate_openapi.py
git diff -- generated/openapi.json webui/src/api/generated.ts fnirs_flow/resources/schemas/guided_write_v1.json
npm --prefix webui run build
git status --short -- fnirs_flow/resources/webui/dist
```

Check the generated TypeScript against the response shapes, including optional fields. Inspect the bundle for stale assets. If a second build differs, check Node.js, the lockfile and the build directory for leftover assets. Keep required generated outputs together with their source changes.

## Test the change

### Focused checks during development

Begin with a regression test for the affected behavior. For interface changes use the [[WebUI design and acceptance guide|WebUI-Design-and-Acceptance]] to select controls, states, environments and evidence.

```bash
python -m pytest -q tests/test_architecture_boundaries.py tests/test_public_sync.py
python -m ruff check cli.py fnirs_flow tests scripts tools
npm --prefix webui run test:unit
npm --prefix webui run test:e2e -- control-acceptance.spec.ts guided-timeline.spec.ts
```

### Full release checks

Complete the [one-time setup](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/README.md#one-time-local-setup) for the main and Cedalion environments, real recordings and SPM references. Run the command below from each repository root separately on the final candidate. Any pytest arguments, including `-q`, bypass the [complete entry point](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/tests/conftest.py).

```bash
python -m pytest
```

Check that the main, Cedalion and SPM groups cover the complete inventory exactly once, including the public edition's migrated references. Require zero failures, errors, skips and warnings, including dependency warnings. Each edition must independently reach 100% statement and branch coverage. [[Recompute the counts|Numerical-Reproducibility]] using only the three raw databases from the current run. A shared correction requires fresh complete runs in both checkouts.

Run frontend checks separately after the locked install and browser setup above. Replace the example path with the public tapping directory. Enable the local provider fixture for the full browser suite. Leave port `4173` free for Vite. If the API port `8000` is busy, set `export FNIRS_PLAYWRIGHT_BACKEND_PORT=18135` to an available port in this shell. The runner starts isolated servers.

```bash
npm --prefix webui run test:unit
npm --prefix webui run build
FNIRS_AI_PROVIDER_E2E=1 FNIRS_GUIDED_TEST_DATA=/absolute/path/to/extracted/dataset \
  npm --prefix webui run test:e2e -- --workers=2
```

Inspect the generated bundle and review all three browser reports. Resolve skipped scenarios before acceptance. Then check the release declarations and build a fresh wheel and source distribution.

```bash
python tools/release/check_release_version.py --tag v1.3.4
DIST_DIR="$(mktemp -d)"
python -m build --outdir "$DIST_DIR"
python tools/release/check_package_contents.py --dist-dir "$DIST_DIR"
```

Keep the exact commit, environment, package checksums and test evidence alongside the [validation baseline](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/README.md#validation-baseline). Document the input, expected result, observed error and downstream effect of numerical changes.

## Prepare a public change

Maintainers generate the public tree from a committed development revision. Follow the [sync procedure](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/PUBLIC_SYNC_SPEC.md) for history review, the dry run, clean generation and manifest verification. Make fixes in the source checkout and regenerate the candidate. A sync commit identifies the source revision with its `Source-Commit` trailer.

Review new files against the explicit allowlist. Use generic names and remove private paths, identifiers, credentials and study-specific inputs. Follow the [required Markdown review](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/PUBLIC_SYNC_SPEC.md#required-markdown-review) for the README, documentation index, changelog, generated release summary, sync specification and third-party notices. Check licenses when dependencies change.

The v1.3.4 sync copies selected files into the public code repository. The Wiki has its own Git history. Review the release target, examples, links and sidebar before publishing the Wiki separately. The person publishing or uploading material remains responsible for its contents.

### Change description template

Copy this checklist into a change description and fill in the fields that apply.

```markdown
- Change and affected user task
- Expected behavior and shortest reproduction
- Affected contracts, defaults and compatibility
- Generated files and rebuild commands
- Checks run, environment, results and skipped cases
- WebUI check IDs and evidence with sensitive details removed
- Remaining limitations and follow-up
```
