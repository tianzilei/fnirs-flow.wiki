A **template** is a reusable method definition in **Atom Library**. Adding it to a Flow creates a **node** with its own saved settings. To change just one analysis, edit that node in the [[Flow editor|Flow-Editor]].

| Goal | Control |
| --- | --- |
| Compare implementations | **Search atoms** and the variant selector |
| Reuse settings for an existing operation | **New JSON Atom** |
| Bring in a saved definition | **Import Atom** and **Preview JSON** |
| Try a new implementation | **New Python Atom** and **Test Atom** on trusted code |

## Inspect an existing method

1. Enter a method name in **Search atoms**. Select a category such as **Preprocessing**. Clear the search and choose **All** to restore the full list.
2. Select a method card. If it has multiple implementations, use the variant selector. Check **Operation**, the execution route and environment status, **Ports: in** and **Ports: out**. Look for the required inputs and the exact output type your next step expects.
3. Read the available evidence, restrictions and defaults. Check **System → Execution backends** if a method reports missing dependencies. A library entry can describe a method that needs additional implementation or configuration.

## Create a reusable JSON preset

Choose **New JSON Atom**. Under **Base method**, pick an existing operation to reuse its implementation. Give it a descriptive **Name** and a unique **Template ID**, for example `lab_bandpass`. Review the category, operation, description and default settings, then choose **Create template**.

**Start from a blank template** is useful for defining a new interface. A blank declaration needs an execution handler. Check its execution route and environment status on the method card before using it in a runnable Flow.

### Edit or remove a preset

Select a locally managed preset and choose **Edit JSON**. Keep the original template ID and choose **Save changes**. Review existing Flow instances separately because they can retain their saved template settings. To remove a local template, check its identity in **Delete template** and confirm only the intended deletion. If a newer edit is reported, reload and inspect it first.

## Import a preset

- **From a file** · Choose **Download template (JSON)** to inspect the example format. Open **Import Atom** and choose the JSON file, or use **Use example** to inspect the supplied preset.
- **From text** · In **Import Atom**, choose **Paste JSON** and enter one template, an array or an object with a `templates` array. Choose **Preview JSON** again after every edit.

1. Compare the preview count, names, operations and port types with the source.
2. Select **Confirm import**. For a batch, select the intended imported template in **Atom Library**.
3. Choose **Find in Flow**, drag the template to the canvas, connect it and **Save**. Check the node's settings before compiling.

If another client created the same presets, [[reload and compare the complete batch|Import-and-History]] before retrying. Check that each saved template has the ID and settings you intended.

## Test a Python Atom

Use a trusted source file and a project with non-sensitive test data. **Test Atom** runs code on the server. Review the code and input choice before starting it.

1. Use **Download Python template** to inspect the single-file format. Choose **New Python Atom** or **Import Atom** and select the Python file.
2. Check the source and declared signal type. Under **Test input**, choose a linked recording when available. If the list is empty, first [[discover the SNIRF data|Projects-and-Data]].
3. Choose **Test Atom**. Read the log and inspect the output type and sample count. Test again after an edit. **Register Atom** saves the local implementation. Use **Edit Code → Save changes** for a revision.
4. Choose **Find in Flow**, add the Atom, connect its ports and compile. In **Runs**, review any quarantine notice for that Atom and project. Use **Review trust** and **Confirm trust** only after reviewing its source and intended behavior.

A passing test covers the chosen input. Inspect the actual execution and its saved outputs under [[Runs|Checks-and-Runs]]. The [research Atom reference](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/research_atoms.md) explains the methods available for more specialized workflows.
