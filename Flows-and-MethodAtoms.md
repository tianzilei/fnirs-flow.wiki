A Flow describes which operations to perform and how their inputs connect. A MethodAtom describes a single operation, such as converting intensity to optical density. The same method can appear in more than one Flow with different settings.

| Term | Example |
| --- | --- |
| Template | A reusable definition in [Atom Library](https://github.com/tianzilei/fnirs-flow/wiki/Atom-Library) |
| Node or FlowAtom | One use of that method in your graph, with an ID and settings |
| Port | A named input or output such as `od_data` |
| Edge | A connection from one output port to another node's input |
| Execution DAG | The dependency graph used to order the steps after compilation |

## Which file should I open?

| File | Purpose |
| --- | --- |
| `flow.json` | Inspect the analysis graph, named connections and configured parameters. |
| `.fnirsflow` | Continue work on an editable project. It can retain the full participant table and earlier revisions. |
| `.fnirsflow.zip` | Share or inspect a compiled plan or a run with results. The raw recordings stay separate. See [Reviewing a package](https://github.com/tianzilei/fnirs-flow/wiki/Reviewing-a-Package). |

## Follow a signal through the demo

Use **Practice without recordings** in [[Installation]] to create `outputs/demo`. Open `outputs/demo/compiled/flow.json`. Find the instance with `id` set to `optical_density`. Its output port `od_data` carries data with the schema `OpticalDensityData`.

Two edges leave that port. One feeds the quality check, the other feeds motion correction. You can read the dependencies directly from the compiled graph.

```text
read_run
  └─ optical_density
       ├─ qc_metrics
       └─ motion_correction → filtering → beer_lambert_law
                                             ↓
design_matrix ────────────────────────→ first_level_glm
                                             ↓
                                       estimate_contrast
```

This excerpt shows why the example can have 12 steps in 10 layers. Some steps share an input and can occupy the same layer. The general linear model (GLM) must wait for both the converted signal and the design matrix. Layers describe dependencies. Execution uses a single process by default.

## Check the graph against the plan

Start Python in the source directory and paste the snippet below. If you chose another output directory, replace `outputs/demo` first. It reads only the generated graph.

```python
import json
from pathlib import Path

path = Path("outputs/demo/compiled/execution_dag.json")
dag = json.loads(path.read_text(encoding="utf-8"))
for step in dag["atoms"]:
    if step["atom_id"] in {"qc_metrics", "motion_correction", "first_level_glm"}:
        print(step["atom_id"], step["dependencies"])
```

Look for `optical_density` on both preprocessing lines. The `first_level_glm` line should list `beer_lambert_law` and `design_matrix`.

Use `plan.json` to check the intended conditions and weights. Use `execution_dag.json` to check dependencies and effective parameter sources. After a run, use the [[execution summary|Reading-Results]] to see what finished.

## Build a new Flow

New Flows use schema `0.4.0`. The [task demo](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/configs/demo_task_glm_real.json) loads through the legacy importer, so its `nodes` field is historical. When creating a new graph, use `flow_atoms` and `edges`.

- Choose a template from `GET /api/atom-templates`. A **FlowAtom** is an instance of a method in this graph. Give each instance a unique `id` and put its settings in `config`.
- Connect an output to an input using the two Atom IDs and their named ports, `source_handle` and `target_handle`. Check the schemas on both ends. Use a registered adapter when conversion is required.
- Validate, compile into a fresh directory and check the new plan before running. For a change to the first-level noise model, compare the saved setting with the run diagnostics.

See the [Flow schema](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/schemas/fnirs_flow.schema.json), [parameter controls](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/method_atom_parameter_ui_contract.md) and [research MethodAtoms](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/research_atoms.md) for details. The [[developer guide|Developer-Guide]] shows how to generate a current-schema draft.

## Choose inputs for a standalone analysis

A graph with configured root `observations` can run once as `analysis`, even if the project contains multiple recordings. Leave participant and recording filters off for this graph. A mixed graph with a recording reader still needs the source files.

- For a fixed matrix, follow [project arrays and provenance](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/research_atoms.md#project-arrays-and-provenance). Preserve the array, relative path, digest and axis order. Check the independence assumption before using a causal method.
- For a long table with repeated visits, see [[random intercepts and repeated observations|Native-Recordings]]. A participant mean answers a different question.
- For literature-based ROI decoding, use the [offline NiMARE example](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/nimare_roi.md#run-the-small-offline-example) in its own environment and inspect the [example Flow](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/configs/nimare/roi_decoding.json). The reported associations describe reference studies. An individual recording needs its own analysis.
