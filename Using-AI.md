Use **AI Assist** in the expert Flow editor to draft **two comparisons** for the tapping example. You can complete this exercise with **Local template** and no API key. A model is optional.

| Goal | Where to start | What happens |
| --- | --- | --- |
| Draft a Flow without an API key | **AI Settings → Local template** | fnirs-flow assembles a graph from built-in methods. No language model is called. |
| Ask for changes to a draft, table mapping or single MethodAtom | [WebUI model setup](https://github.com/tianzilei/fnirs-flow/wiki/AI-Settings-and-Suggestions) | A selected model proposes changes for review. You choose what to apply. |
| Have an assistant inspect a project or run an analysis | [External AI agents](https://github.com/tianzilei/fnirs-flow/wiki/AI-Agents) | A tool such as Codex can use the local CLI or HTTP API with its own model and permissions. |

## 1. Try a task draft without a provider

Follow [[Installation]] with the `api,mne` extras. Download the [finger-tapping example](https://doi.org/10.5281/zenodo.5529797) and use the [[server setup instructions|Installation]] to allow access to its extracted directory.

1. In **Projects**, choose **+ New project**. Enter a project name, set **Data folder path** to the directory containing the five subject folders and select **Create**. The expert Flow editor opens.
2. In **AI Settings**, set **Model** to **Local template** and choose **Save settings**.
3. Open **Flow → AI Assist**. In **AI Draft Review**, choose **Task GLM** and **SNIRF**. Enter `Tapping/Left, Tapping/Right, Control` under **Planned conditions**.
4. Check **Recorded labels**. Each requested label should occur in all five recordings. If the list is empty, [[find the recordings in Data|Projects-and-Data]] and return to **AI Assist**. If coverage differs, inspect the event tables before continuing.

![AI Draft Review showing the three planned conditions and recorded labels across five recordings.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/ai-draft.png)

Select **Generate draft**. When you see **Draft saved for review**, the current Flow is still intact. Use **Preview draft graph** to inspect the candidate and **Show current Flow** to switch back.

## 2. Check the two comparisons

1. Choose **Validate draft** and read **Validation & risks**. Resolve any errors. **Review required** can remain even at zero errors because some settings still need confirmation.
2. Choose **Review draft** or the **Review** step. If you see only the confirmation list, choose **Show changes and assumptions**.
3. Read **Diff from current flow** and check the assumptions. The example uses `Control` as the reference. If that label is absent, the template uses the last planned label.
4. Match each draft weight to the condition name using this table.

| Contrast | Tapping/Left | Tapping/Right | Control | 15.0 |
| --- | ---: | ---: | ---: | ---: |
| Left minus control | 1 | 0 | −1 | 0 |
| Right minus control | 0 | 1 | −1 | 0 |

The additional recorded label `15.0` remains in this model with zero weight in both comparisons. Match weights by label, since the order can differ between Flows. The [[command-line example|Command-Line-Workflow]] instead averages both tapping conditions into a single comparison. Choose the example that matches your question.

## 3. Optional model suggestions

For the local template, skip to step 4. To compare a model's proposal with the template, first note the settings you want to preserve. [[Connect a provider|AI-Settings-and-Suggestions]], return to **Generate** and keep the same planned conditions. The **Analysis intent** field now accepts a request like this one.

```prompt
Keep separate comparisons of Tapping/Left and Tapping/Right
against Control. Preserve the template structure. Suggest changes
only to supported settings with a clear rationale. List assumptions
and flag any decisions that need more information from me.
```

Use the condition fields to define the comparisons. The model can propose values for eligible template fields. It cannot add arbitrary processing steps. If a candidate already exists, **Replace pending draft** replaces it on success. Repeat validation and compare the new settings with your analysis plan.

## 4. Apply the reviewed Flow

Review the quality thresholds, motion correction, filtering, partial pathlength factor and short-channel settings. Check units carefully. A short-channel distance of `0.01 m` means 10 mm. A valid value can still be inappropriate for your recordings.

Under **Required confirmations**, use **Next unchecked** to move to each outstanding decision. Compare each proposed value with your protocol. The screenshot shows the local template's values for this example. For instance, check the short-channel threshold and the regression method separately.

![AI Draft Review showing parameters to confirm, Next unchecked and the Reviewer field.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/ai-confirmations.png)

- **To revise the proposal**, choose **Edit draft inputs** under **Validate**, or **Discard** and **Confirm discard** to leave the current Flow unchanged.
- **To accept it**, resolve any unsaved edits, check each required item you agree with, enter the **Reviewer** and select **Apply reviewed draft → Confirm apply**. Applying replaces the editable Flow. Execution is a separate step.

After saving, reopen the Flow. If you changed the condition list, [[verify both contrasts by name|Flow-Editor]] before compiling. Compare their effective weights with the two comparisons you reviewed.

### Run the applied Flow

1. Wait for **AI draft applied**. Close the panel, then choose **Validate Flow** and **Compile Flow**.
2. Confirm the five recordings in **Data**. If discovery is still needed, choose **BIDS-NIRS Finger Tapping → Find recordings**.
3. Open **Runs → Preview run plan**. Check the IDs, choose **Run analysis** and watch **Run Monitor**. See [[Checks, Compile and Runs|Checks-and-Runs]] if a step fails.

## 5. Trace the settings to the run

Check **Results → Channel** for both contrasts and compare the saved methods with the execution summary. Choose **Export this run** and [[review the ZIP before confirming|Results-and-Export]].

After export, find `metadata.ai_generation.generation_source` in `flow.json`. The values `template` and `external_model` distinguish how the draft was generated. The approval record includes the reviewer name, reviewed settings and graph digest. Changes to the parameters or wiring require a new review.

See [[Reading results|Reading-Results]] to trace an estimate, [[Reviewing a package|Reviewing-a-Package]] to inspect an archive or the [[developer guide|Developer-Guide]] to generate a local draft.
