**Manual WebUI · 2 of 4** · [[Installation]] → Confirm and preview → [[Inspect the timeline|Recording-Timeline]]

Compare **Tapping/Left minus Control** in the [public finger-tapping dataset](https://doi.org/10.5281/zenodo.5529797). First check what the software found. Then confirm which recordings to analyze and run one preview.

## 1. Open the dataset

Follow [[Installation]] to start the WebUI with access to the extracted data. If it is already running, continue in that browser. For your own BIDS-NIRS data, check for SNIRF intensity recordings and matching events tables. For converted HbO/HbR see [[Vendor-processed Hb|Vendor-Processed-Hb]].

In **Projects**, choose **Set up the example** for the downloaded dataset or **Analyze my data** for your own recordings. Give the project a name, enter the dataset root in **Data folder path** and select **Create**.

![The Projects page offers Set up the example and Analyze my data.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/project-start.png)

1. Under **Compare task conditions**, select **Find recordings**. The full example should list five recordings. If you see zero, [[check the folder level|Projects-and-Data]] before continuing.
2. In **Recording to inspect**, choose `sub-01_task-tapping`. Check the event labels and counts. In example mode, look for `15.0` under **Excluded conditions**. With **Analyze my data**, use the effective labels shown for your data.
3. **Optional** · To inspect the original signals, choose **Open Data workspace → Raw Recordings**. [[Mark the onset at 212.864 seconds|Raw-Channels]], then return to **Guide**.

## 2. Prepare and confirm a plan

For the public example, make these selections in **Prepare plan**.

| Field | Select | Why |
| --- | --- | --- |
| **Condition of interest** | **Tapping/Left** | This condition has weight +1. |
| **Comparison condition** | **Control** | The model subtracts this condition, with weight −1. |
| **Short-channel regression** | **Apply short-channel regression** | Use the short channels in this example. |

![Prepare plan with Tapping/Left, Control and Apply short-channel regression selected.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/prepare-plan.png)

In the example, `Tapping/Right` remains in the model with zero weight. The [[file CLI demo|Command-Line-Workflow]] assigns each hand a weight of 0.5. Choose the comparison that matches your question.

For your own study, check channel geometry and your analysis plan. If you choose **Omit short-channel regression**, enter a specific **Reason for omission**. To enable saving, select two different conditions and complete the short-channel choice.

1. Select **Save and check task**. Expand **Review recordings and effective parameters**.
2. Check that the preview is `sub-01_task-tapping` and all five intended recordings appear in the full-analysis list. Open **Show effective parameters as JSON**. Match weights by condition name. Other modeled conditions have weight zero in this contrast.
3. If anything differs, edit the plan and repeat the check. Use **Open expert Flow** to inspect individual steps.
4. Enter a name in **Operator Signature** and choose **Sign & Confirm**. The signature records a supplied name and server time. It does not authenticate the signer. An edit requires a new check and confirmation.

## 3. Inspect the preview

Select **Run recording preview**. Wait for **Preview completed** and check the recording ID and contrast. Under **Channel quality**, choose **Open quality control (QC) report**. Check how the software handled short channels and investigate warnings in the report and channel results file.

Use **Cancel preview** to stop an active preview. An edited plan may still show older evidence. Only a successful preview for the current confirmation enables the full analysis.

**Next** · [[Find source row 8 on the timeline and run the batch|Recording-Timeline]]. If the timeline is missing, run a new preview for the current plan.

## Already checked the timeline?

In **Guide**, select **Run full analysis** once. Save the formal run ID. Reconcile successful, failed and skipped counts with the approved list. Use **Cancel full analysis** to stop a running batch. Inspect the failed step before choosing **Retry full analysis**.

When the batch finishes, [[review its results and create the ZIP|Results-and-Export]]. The **Export full analysis package** button opens the file review for that batch.

See the [task checklist](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/mvp_task_glm_acceptance_checklist.md) for the checks behind this walkthrough.
