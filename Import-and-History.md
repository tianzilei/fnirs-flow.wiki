Choose the history that matches what you want to recover.

| I want to… | Open | Check |
| --- | --- | --- |
| Inspect a colleague's ZIP | **Import** in a separate project | Destination and package path |
| Revisit a previous result | **Runs → Execution History** | Original run ID and snapshot |
| Compare workflow edits | **Projects → Project History → Design History** | Branch and parent commit |
| Restore project state | **Restore a project revision** in Project History | Revision number and descendants |

## Open a ZIP in the WebUI

**Import replaces the destination project's Flow and compiled files.** Create a separate destination with **Projects → + New project** if you want to preserve an existing analysis. Keep the original ZIP for comparison.

1. In the destination project choose **Import**. Enter the full **Package path** to the `.fnirsflow.zip` file on the computer running fnirs-flow. Use a path the server is allowed to read. If it rejects the folder, [[check the allowed roots|Troubleshooting]].
2. Choose **Import…**. Check the destination and the replacement warning. Choose **Replace and import** to proceed, or cancel to retain the destination.
3. Check whether the imported package is read-only or editable. Use **View imported workflow** to inspect the steps. Choose **View imported results** if an execution is included. A plan-only package may have no results.
4. For a read-only package choose **Create editable copy** before changing the Flow. Check which project is open before saving edits.

## Relink data for a rerun

The original recordings are needed for a rerun. In **Import → Relink data**, enter **Data folder on the server**. Pick the directory above the relative recording paths listed in the manifest. Choose **Relink data** and check the reported path and missing records.

Inspect **Quarantined Atoms**. For an Atom you understand and trust, choose **Review trust…**, check the ID and destination, then choose **Confirm trust**. Leave unresolved Atoms quarantined. Keep execution on hold while any required Atom remains blocked. Review the plan, dependencies and inputs before [[running an editable copy|Checks-and-Runs]]. To verify the files and rerun from a terminal, see [[Reviewing a package|Reviewing-a-Package]].

## Resolve a competing import

An [[Atom Library|Atom-Library]] preset batch has its own create operation. If two clients create the same batch, one can succeed while the other receives HTTP 409. Reload the library and compare the saved identifiers, settings and item count with the whole intended batch. Keep a complete match. If the contents differ, resolve the differences before submitting a distinct batch. Repeating a project ZIP import cannot resolve a preset conflict.

For a concurrent Flow save, preserve the local draft, reload the server copy and merge before saving with the current [[ETag|Developer-Guide]].

## Compare two saved designs

Select the project in **Projects**. Open **Project History** and choose **Refresh**. Expand **Design History**. These branches belong to the fnirs-flow project.

- Choose **Initialize** if design history is empty. Save the Flow, then use **Commit** and enter a meaningful message for a set of changes. Select **Save commit**.
- Use **New branch**, enter **Branch name** and select **Create branch** for a separate design. Check the **Current** indicator. Commit outstanding changes before choosing **Switch** on another branch.
- Expand a branch and choose **Compare changes** on a commit with a parent. Check each change, then select **Close diff**. If there are multiple parents, select the intended comparison.
- **Rename → Save name** changes a branch name. For **Delete branch…**, verify the project and branch in the confirmation before proceeding.

## Restore a project revision

If you only need the results of an older run, open **Execution History** and leave the project unchanged. To restore the project itself, expand **Restore a project revision** and inspect the revision numbers and descendants. Use **Rename** to make a revision easier to find. Choose **Restore** for the intended revision and review the confirmation. Choose **Cancel** to exit without restoring, or **Confirm restore** to apply the selected revision.

Refresh the history. Check the new revision and its **Restored from revision** entry. Recheck the active Flow, data and any required confirmation before starting a new run. To recover the evidence for one prior analysis, use its execution ID in [[Results and export|Results-and-Export]].
