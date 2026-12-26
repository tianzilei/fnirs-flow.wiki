Use **Flow** to change processing steps, their connections or the comparisons you want to estimate. Each box is a **node**. A **port** is a named input or output that connects it to another node.

| Goal | Start here |
| --- | --- |
| One comparison with a guided preview | Use [Guide](https://github.com/tianzilei/fnirs-flow/wiki/Guided-Task-Analysis). **Open expert Flow** lets you inspect its saved steps. |
| Mean of both hands minus control | Load the example graph below in a separate expert project. |
| Separate left and right comparisons | Try [AI Assist](https://github.com/tianzilei/fnirs-flow/wiki/Using-AI) or edit the Study Design node. |

## Start from a working graph

1. Select **Projects → + New project**, name it and choose the extracted data directory. Click **Create**. If you already have an expert project, select **Open project → Flow**.
2. In **Example Flow** select **Load Demo Task GLM Real Data** for the finger-tapping example. The demo compares the mean of both hands with control. Other options include a blank template, task and resting examples, and experimental vendor Hb.
3. If a replacement prompt appears, use **Download draft** to retain unsaved work. Choose **Replace draft** only if you want the example to replace the canvas. Inspect the new graph and select **Save**.
4. Use [[Data → Dataset|Projects-and-Data]] to discover the example recordings. Return to **Flow**. To draft two separate contrasts instead, follow [[AI Assist|Using-AI]] in a separate project.

## Add steps and connect ports

1. Under **Method Atoms**, find a method with **Search atoms** or a category such as **Preprocessing**. Click its add control or drag it onto the canvas.
2. Select the node and read **Ports: in / out**. Drag the output handle to the intended input on the next node.
3. Compare port names and data types at both ends. In this example the filter accepts optical density. [[Trace the two inputs of the first-level GLM|Flows-and-MethodAtoms]] to see how a later step combines signals and design information.
4. Drag a node to move it. To remove it, select it and press Delete. Check the remaining links before saving.

If a connection fails, read the canvas message. Inspect the expected signal type and processing order. For an unfinished draft, **Allow out-of-order links** marks order violations for review. **Allow empty links** can add empty markers. When switching it off, inspect the removal list before **Remove and turn off**. Cancel to keep the current draft.

## Use the Flow Checklist

Choose a **Scenario** such as **Task GLM**. Read each step's prerequisite, required inputs and connection count.

| Goal | Control and check |
| --- | --- |
| Find an existing step | **Focus** locates its node. Inspect the selected operation. |
| Add one missing method | Choose a method and select **Add**. Use **Link** where offered to supply a missing connection. |
| Review several changes together | Select **Preview missing steps**. Read the proposed additions and choose **Add steps and links** or **Cancel**. |
| Connect existing steps | Select **Connect steps**, then inspect the new edges and remaining input counts. |
| Document an intentional omission | For an eligible step, select a reason or enter a custom **Skip reason** before **Skip**. Inspect the resulting marker and its effect on the next input. |
| Retain a checklist | Choose **Download report**. Validate the Flow separately before execution. |

## Inspect or edit a setting

Click the filtering node and expand **Parameters → Basic parameters**. Read the unit and the stored field name. The guided example shown here uses `l_freq` of 0.01 Hz and `h_freq` of 0.2 Hz. Choose values appropriate to your recording and plan.

![Filtering node inspector with optical density ports and the lower and upper cutoff fields in Hz.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/filter-settings.png)

Review advanced parameters when available. Use **Confirm settings** on a newly configured node when offered. For help checking a parameter against the sampling rate, use [[AI parameter suggestions|AI-Settings-and-Suggestions]]. Review changes and **Save** before leaving.

### Import parameters as a batch

Check the field types before applying a CSV or JSON batch. A malformed row, repeated column or parameter, duplicate decoded JSON key, invalid Boolean, blank number, unsafe integer, overflow or underflow invalidates the batch. The previous settings should remain intact. Fix the source file and retry the complete import. For text fields keep identifiers like `0007` and literal text like `false` as strings. In JSON, quote them.

## Set conditions and contrasts

For a graph with a **Study Design** node, select it and expand **Parameters**. Compare the recording counts beside each condition. If the list is empty, discover the recordings in Data and choose **Retry event labels** when offered.

Select the conditions to model. Changing the selection excludes unselected event labels. Choose **Add contrast**, enter a distinct name and set a weight for each condition. For left minus control use +1 for `Tapping/Left`, −1 for `Control` and 0 for other modeled conditions. A zero weight keeps the condition in the model but leaves it out of this comparison. After changing any label or selection, reopen the contrasts and recheck every name, sign and weight.

Weights follow condition names. For a legacy single-condition contrast on `right`, inserting a distractor gives `[0, 0, 1]` in the order `[left, distractor, right]`. Keeping just `left` gives `[0]`. Restore the target or define a new comparison before continuing.

Click **Save** and continue to [[Checks, Compile and Runs|Checks-and-Runs]]. If this graph came from an AI draft, review changed parameters via **AI Assist → Review saved parameters** before compiling. Reopen the saved Flow and compare the condition order, contrast name and weights with the compiled plan.
