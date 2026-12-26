Use **fnirs-flow v1.3.4** to analyze functional near-infrared spectroscopy (fNIRS) recordings on your computer. Both tutorials use the [public finger-tapping recordings](https://doi.org/10.5281/zenodo.5529797) to estimate **left-hand tapping minus control**.

**Already using 1.3.4?** The release was reissued on 26 December 2026. [[Check your build and decide what to rerun|Upgrade]] before reusing an installation or comparing previous results.

## Choose your route

Start at step 1 of either route. Each includes installation. You will preview one recording, analyze five and review the files yourself before exporting a verified ZIP.

### 1. Manual WebUI

Follow **Guide** in a desktop browser. You choose the conditions, check the signals and start each run. No AI setup is required.

1. [[Install and open the WebUI|Installation]]
2. [[Find recordings and confirm the plan|Guided-Task-Analysis]]
3. [[Check the timeline and run the batch|Recording-Timeline]]
4. [[Review results and export the ZIP|Results-and-Export]]

### 2. AI assistant and CLI

An external assistant runs commands through a local tool called a **harness**. You can also run the commands yourself. For a ready-to-use assignment, see [[Agent prompts|AI-Agents]].

1. [[Install packages and connect|Harness-Setup]]
2. [[Select a project and check its data|Harness-Data]]
3. [[Confirm, preview and run the batch|Harness-Analysis]]
4. [[Review, export and verify|Harness-Export]]

## Which tool should I use?

**AI Assist** lives inside the WebUI. It helps you draft or edit a Flow, the graph of analysis steps. An **external assistant** can operate the project from installation through export using the command-line interface (CLI).

| Goal | What to use | Start here |
| --- | --- | --- |
| Compare two conditions in my own recordings | Choose **Projects → Analyze my data**. Check the event labels before choosing the contrast. | [Guided analysis](https://github.com/tianzilei/fnirs-flow/wiki/Guided-Task-Analysis) |
| Build or change the processing steps | Expert Flow, with a visual editor and a list of required inputs. | [Flow editor](https://github.com/tianzilei/fnirs-flow/wiki/Flow-Editor) |
| Compare left and right tapping separately with control | AI Assist in the WebUI, with a local template or model suggestions. | [AI Assist walkthrough](https://github.com/tianzilei/fnirs-flow/wiki/Using-AI) |
| Give the assistant a complete assignment | Copy a prompt and specify the data folder, comparison and scope. | [Agent prompts](https://github.com/tianzilei/fnirs-flow/wiki/AI-Agents) |
| Run a saved Flow directly, without the service | The file CLI example compares the mean of both hands with control. | [File CLI](https://github.com/tianzilei/fnirs-flow/wiki/Command-Line-Workflow) |

## Pick up where you left off

- **I have a project** · [[Resume a saved project|Projects-and-Data]] or [[attach the assistant to its ID|Harness-Data]].
- **I have a preview** · [[Find the event at 212.864 seconds|Recording-Timeline]]. This time belongs to the example recording.
- **I have a run ID** · [[Open its results|Results-and-Export]] or [[review the batch from a terminal|Harness-Export]].
- **I need to inspect the data** · [[Match participants|Projects-and-Data]], [[view raw channels|Raw-Channels]], [[inspect a MethodAtom|Atom-Library]] or [[resolve validation issues|Checks-and-Runs]].
- **I have a ZIP** · [[Inspect a read-only copy|Import-and-History]] or [[verify and rerun a ZIP|Reviewing-a-Package]].
- **Other data and versions** · [[Native recordings and Hb timing|Native-Recordings]], [[Vendor-processed Hb|Vendor-Processed-Hb]], [[Troubleshooting]] and [release history](https://github.com/tianzilei/fnirs-flow/releases).

## Develop and test fnirs-flow

- [[Project development guidelines|Project-Development-Guidelines]] · Choose the right module, preserve existing projects, rebuild generated files and prepare a change for review.
- [[WebUI design and acceptance|WebUI-Design-and-Acceptance]] · Check layouts, keyboard access, AI actions and task completion. Copy the evidence templates for your review.
- [[Developer guide|Developer-Guide]] · Work with the CLI, project API, revision conflicts and backend environments.
- [[Numerical reproducibility|Numerical-Reproducibility]] · Trace a result to its inputs and verify independent statement and branch coverage.
