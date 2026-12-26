**AI assistant and CLI · 1 of 4** · [[Choose a route|Home]] → Install and connect → [[Set up data|Harness-Data]]

The **harness** is the local tool that lets an assistant such as Codex run `python cli.py task` and read the reply. It uses its own model connection. You can also follow these commands yourself without configuring [[AI Settings|AI-Settings-and-Suggestions]].

**Choose who will run the commands.** Give the first prompt to the assistant, or start at **Install packages** below. Both paths should leave you with a running service, a working client and a saved action catalog. Avoid starting a second server if one is already running.

## Give the assistant a first task

Use the [v1.3.4 harness instructions](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_harness.md) from the release. Replace `DATA_FOLDER` with the extracted [finger-tapping dataset](https://doi.org/10.5281/zenodo.5529797) directory or your own approved directory. Supply private paths through the local tool environment where appropriate.

```prompt
Use the fnirs-flow v1.3.4 source and its docs/specs/fnirs_flow_harness.md.
Create a dedicated Python environment, install the API and MNE extras,
check the backend and start the local service for DATA_FOLDER.
Read the action catalog. Report the full Git commit, interpreter, backend status,
service origin and whether Guided Task is enabled. Save the catalog in a
private receipts folder and keep its path for the next step. Stop before creating
a project or changing an existing one. Keep credentials out of your report.
```

## Install packages in the host environment

The following commands use Bash or Zsh. Run them from the parent of a new checkout. For an existing checkout, start at `git rev-parse HEAD`. Check for `dda2462f7949cfad515c20275dadf738cacf1032` before installing. If it differs, [[identify the build|Upgrade]] and use a fresh checkout. On Windows use the [[PowerShell environment commands|Installation]] or ask the host to translate the shell examples.

```bash
git clone --branch v1.3.4 --depth 1 https://github.com/tianzilei/fnirs-flow.git
cd fnirs-flow
git rev-parse HEAD
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[api,mne]"
python -c "import sys; print(sys.executable)"
python -m pip check
python cli.py backends
```

Check that the interpreter is in `.venv` and `mne_nirs` is available. A harness that starts a fresh shell for each command can call `.venv/bin/python cli.py` directly from the checkout. On Windows use `.venv\Scripts\python.exe`. The CLI and service should use the same environment.

| Goal | Package selection |
| --- | --- |
| Validate and compile a Flow without data | `python -m pip install -e .` |
| Run the guided example through the local API | `python -m pip install -e ".[api,mne]"` |
| Work with converted Hb files | Use the [processed-Hb workflow](https://github.com/tianzilei/fnirs-flow/wiki/Vendor-Processed-Hb) and its extras. |
| Use Cedalion | Create a separate compatible environment as described in the [developer guide](https://github.com/tianzilei/fnirs-flow/wiki/Developer-Guide). |

## Choose how to open a project

| Starting point | Before launching the service |
| --- | --- |
| Existing project | Keep its full project ID. You can skip the creation token. |
| Two independent terminals | Create a project in the [WebUI](https://github.com/tianzilei/fnirs-flow/wiki/Projects-and-Data) and attach by ID in step 2. |
| A host that can start both processes | For host-side creation, set the operator token once in the parent environment. Both processes need the same value. |

## Start the service in terminal A

If the project already has a running service, keep it and continue in terminal B. For a new service, choose an absolute directory containing the subject folders. Set the allowed roots in the service process. A host with background processes can keep terminal A running.

**Only for host-side creation** · Run the following in the shared parent shell **before** it starts the service and client. Running this twice creates two different tokens. Independent terminal windows do not inherit variables from each other.

```bash
export FNIRS_GUIDED_OPERATOR_NAME="Tutorial operator"
export FNIRS_GUIDED_OPERATOR_TOKEN="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
```

Skip the creation credential if you are attaching to an existing project. In terminal A, launch the service.

```bash
export DATA_ROOT="/absolute/path/to/extracted/dataset"
export FNIRS_ALLOWED_PATH_ROOTS="$DATA_ROOT"
python cli.py webui --port 8000
```

If you set `FNIRS_API_KEY` for the server, supply the same key to the client through its local environment. Keep keys and tokens out of prompts, command history, receipts and the repository. The service key, project creation token and model credentials have different purposes.

## Connect from terminal B

Open a second terminal in the same checkout. Run these commands once per tutorial session. Retain the receipt directory across steps. The JSON files can include recording identifiers and paths.

```bash
source .venv/bin/activate
export FNIRS_TASK_API_URL="http://127.0.0.1:8000"
export RECEIPTS="$(mktemp -d)"
echo "$RECEIPTS"
python cli.py task actions --output "$RECEIPTS/actions.json"
python cli.py task actions --only prepare_task --from "$RECEIPTS/actions.json"
```

Check that the saved `actions.json` has `"enabled": true` at the top level. Read the fields and allowed values printed for `prepare_task`. A saved catalog describes that point in time. Use `python cli.py task actions --only prepare_task` for the current definition. If the service is disabled, use a Guided Task service or the [[file CLI|Command-Line-Workflow]].

**Next** · Keep terminal A running. In terminal B, keep `FNIRS_TASK_API_URL` and `RECEIPTS` for [[data setup|Harness-Data]]. If a host starts a new shell, restore those values and the Python environment. Keep the original receipts directory when resuming an attempt.

## Optional dependency check for a custom Flow

This optional check belongs to the file workflow. Run it in a fresh workspace if you have a Flow that may need more packages.

```bash
python cli.py compile configs/demo_task_glm_real.json --outdir outputs/dependency-check
python cli.py deps resolve outputs/dependency-check/compiled
python cli.py deps env list
```

Read `dependency_plan.json` in the compiled directory. Check the plan ID, revision, affected Atoms, versions, Python compatibility and network requirements. The bundled demo can report zero additional requirements. Check the execution backend separately with `backends`. If there are no additional requirements, skip the installation commands below.

If installation is needed, replace the placeholder below with the ID printed by `deps resolve`. Run from a directory containing the intended `compiled` folder below it. Avoid multiple plans with the same ID in the search tree.

```bash
PLAN_ID="REPLACE_WITH_PLAN_ID"
python cli.py deps status "$PLAN_ID"
python cli.py deps install --plan "$PLAN_ID"
```

Review the package list if the installer asks for approval. Inspect the task status and error log, resolve the dependencies again and recheck the backend. Continue with [[Harness data setup|Harness-Data]].
