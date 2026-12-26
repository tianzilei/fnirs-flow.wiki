**Manual WebUI · 1 of 4** · [[Choose a route|Home]] → Install → [[Confirm a plan|Guided-Task-Analysis]]

Start here to run fnirs-flow in a browser. You need Git, Python and a desktop window at least 900 CSS pixels wide. The release includes the WebUI. You can complete the example without a model account or AI settings.

## 1. Get the release

The project requires Python 3.10 or newer. Use Python 3.12 for the commands below. These tutorials use the [v1.3.4 source](https://github.com/tianzilei/fnirs-flow/tree/v1.3.4) for `cli.py` and example configurations. For the packaged WebUI alone, see [[wheel installation|Upgrade]]. Start in a fresh parent directory. To reuse a checkout, run only the last command from its root and verify the result.

```bash
git clone --branch v1.3.4 --depth 1 https://github.com/tianzilei/fnirs-flow.git
cd fnirs-flow
git rev-parse HEAD
```

Check for `dda2462f7949cfad515c20275dadf738cacf1032`. Both December builds report version 1.3.4. If the commit differs, [[check the reissue|Upgrade]] before installing.

On macOS or Linux, create and activate a virtual environment.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

On Windows, use PowerShell.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

The rest of the Wiki assumes the environment is active and you are in the source directory. Activate it again when you open a new terminal.

## 2. Install the analysis packages

Install the API server and MNE-NIRS in the active environment. The release includes the WebUI.

```bash
python -m pip install -e ".[api,mne]"
python -m pip check
python cli.py backends
```

**Check the output.** Look for `mne_nirs: [OK] Available`. You can continue if Cedalion is unavailable. If MNE-NIRS is missing, [[check the active interpreter|Troubleshooting]] before starting the server.

## 3. Open the WebUI and check System

Download the [public tapping dataset](https://doi.org/10.5281/zenodo.5529797), extract it and locate the directory containing the five subject folders. For your own study, use the authorized data folder on this computer.

Allow the server to read the dataset directory. Replace the example path before starting the server in this terminal.

**macOS or Linux**

```bash
export FNIRS_ALLOWED_PATH_ROOTS="/absolute/path/to/extracted/dataset"
python cli.py webui
```

**Windows PowerShell**

```powershell
$env:FNIRS_ALLOWED_PATH_ROOTS = "C:\Data\BIDS-NIRS"
python cli.py webui
```

Leave the terminal running. Open the address printed by the server, normally [http://127.0.0.1:8000](http://127.0.0.1:8000), and choose **System** in the navigation.

| Check | Expected result |
| --- | --- |
| **Backend API** | **Connected** and version 1.3.4 |
| **Execution backends → MNE-NIRS** | **Available** |

If either check fails, inspect **Health response**, verify the active Python environment and restart after installing any missing packages. To stop the service, press Ctrl+C in its terminal.

## 4. Choose a project type

- **For the tutorial**, choose **Projects → Set up the example**. Follow [[Guided task analysis|Guided-Task-Analysis]] from discovery to the verified ZIP.
- **For your own task data**, choose **Projects → Analyze my data**. See [[Projects and data|Projects-and-Data]] for folder selection, event files and participant matching.
- **To design a different analysis**, choose **Projects → + New project**. Use the [[expert Flow editor|Flow-Editor]] or [[AI Assist|Using-AI]].

**Next for the tapping example** · [[Confirm the plan and preview one recording|Guided-Task-Analysis]]. The remaining sections are optional.

## Practice without recordings

You can try these commands after step 2. Use a second terminal with the environment active if the WebUI is running. This example uses a different contrast from Guide.

```bash
python cli.py validate configs/demo_task_glm_real.json
python cli.py compile configs/demo_task_glm_real.json --outdir outputs/demo
```

Look for `passed validation` followed by **12 steps** and **10 layers**. Open `outputs/demo/compiled/plan.json` in a text editor. Find `study_design` and read the names and weights in `contrasts`. The example averages the left and right tapping conditions and subtracts the control condition.

The plan describes the calculation. You have not read a recording or fitted a model yet.

### Try a plan-only export

```bash
python cli.py export outputs/demo --outdir outputs/demo
python cli.py verify-package outputs/demo/demo_package.fnirsflow.zip
```

Look for `Package Verification: PASS`. To see what the recipient gets, use this ZIP in [[Reviewing a package|Reviewing-a-Package]] and open `methods.txt`. Its heading says **Planned fNIRS analysis**. There are no result tables until you run an analysis.

## Other environments

| Goal | What to do next |
| --- | --- |
| Run the task example from a terminal | Continue with the [command-line workflow](https://github.com/tianzilei/fnirs-flow/wiki/Command-Line-Workflow). |
| Work with converted haemoglobin data | Use `python -m pip install -e ".[processed-hb,scientific,mne]"` and follow [Vendor-processed Hb](https://github.com/tianzilei/fnirs-flow/wiki/Vendor-Processed-Hb). |
| Work with Cedalion | Use a separate Python 3.11 or 3.12 environment with Git. See the [developer guide](https://github.com/tianzilei/fnirs-flow/wiki/Developer-Guide). |

If the interpreter or backend is missing, start with [[Troubleshooting]]. The [release dependency list](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/pyproject.toml) gives the version ranges for each option.
