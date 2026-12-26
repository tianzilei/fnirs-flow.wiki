After saving an expert Flow, work through **Checks → Compile → Runs**. For a guided project, use [[Guide|Guided-Task-Analysis]] through confirmation and execution. Both routes use **Runs** to review completed work.

## Which action should I choose?

| Control | What it does |
| --- | --- |
| **Compile Flow** | Builds a plan for the saved revision. You can compile before discovering recordings. |
| **Preview run plan** in Runs | Lists intended recordings without fitting a model. |
| **Run recording preview** in Guide | Fits one recording for the confirmed comparison. |
| **Run analysis** in Runs | Executes the compiled expert Flow. |
| **Run full analysis** in Guide | Runs the confirmed batch after its successful preview. |

## Locate a problem in Checks

1. In **Flow**, select **Save** and **Validate**. Follow **View checks** or select **Checks** in the sidebar.
2. Read the status and issue count. In **Fix Queue**, filter by **Severity** or **Domain** when available. Start with errors and fatal risks. Reset both filters to see every issue.
3. Choose **Open node** on a finding. The canvas centers the affected node. Check its ID and expand **Parameters**. For a missing input, compare the port schema with the upstream output and reconnect it in the [[Flow editor|Flow-Editor]].
4. After a fix, wait for **Updating checks** to finish. Choose **Retry update** if the refresh failed. Save the corrected Flow and use **Run validation again**. Check any remaining warnings even when validation passes.

If a reviewed AI Flow changed, open **AI Assist → Review saved parameters**. Complete the current review before compiling. An eligible recommendation may offer **Reviewer name → Confirm selection**. When **Review required** is disabled, inspect the reasons and resolve the underlying issue.

## Inspect the compiled plan

Choose **Open Compile** or **Compile** in navigation, then **Compile Flow**. Check the readiness list for unsaved changes, validation issues and missing data. A plan can be compiled before data discovery. The run still needs recordings.

In **Compile Summary**, check the Flow ID and revision. Expand **Execution layers** under **Execution DAG**, then expand a layer to see which steps depend on earlier outputs. Look under **Compiled output files** for `plan.json` and `execution_dag.json`. The step count changes when you include more methods.

Choose **Create snapshot** when you need an immutable reference for tracking. Record the snapshot ID alongside the Flow revision. Recompile if you edit the graph before running.

After a condition edit, compare the saved names and weights with the compiled contrast. For a QC mask, trace the connection to the GLM input. A parallel QC report alone leaves the model unchanged. See [[paired exclusions|Native-Recordings]].

## Preview the run plan or execute

For an expert project, finish [[data discovery|Projects-and-Data]] and open **Runs**.

- **Preview run plan** lists the proposed recordings. Check subject, task and run IDs. This is a dry run. Use **Guide → Run recording preview** for a fitted single-recording preview in a guided project.
- **Run analysis** starts execution. The top toolbar also opens **Run Monitor** when starting an expert run. If disabled, read its tooltip. Resolve outstanding errors in **Checks**, recompile the saved revision and confirm discovery and any required Atom trust reviews.
- **Cancel** requests cancellation of the active job. Wait for its recorded status before deciding on a retry. For a guided batch use **Cancel full analysis** in Guide.

## Read the Run Monitor

![Five successful recordings in Run Monitor, with individual Atom counts, a formal attempt, its snapshot and the progress stream.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/run-monitor.png)

A completed recording can contain skipped steps. Click the count in a recording's **Atoms** column. Inspect **Atom execution order**, status, errors and derivative locations. Here all five recordings completed with one skipped step each. Check each skip against your intended outputs before accepting the run.

Check **Execution Summary** and the **Progress stream**. For a failure, expand the affected recording and note the first failing step, its input and the message. Retain the original attempt ID while investigating.

Use **Execution History** to select an older attempt. Match its ID, timestamp, snapshot and signatures. **Back to latest** returns to the current run. Choose **Results** on the intended entry or **View results** above the table to [[inspect and export that run|Results-and-Export]].
