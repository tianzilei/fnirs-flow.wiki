**Manual WebUI · 3 of 4** · [[Confirm and preview|Guided-Task-Analysis]] → Inspect and run → [[Results and export|Results-and-Export]]

Use the preview to match **Tapping/Left** to the original event at **212.864 s**. After the batch finishes, check the quality-control (QC) flags for individual channels. The times and counts below apply to the [public tapping example](https://doi.org/10.5281/zenodo.5529797).

## Find the left tapping event

1. In **Guide**, find **Preview completed** for `sub-01_task-tapping` and the current confirmation. If it is missing, [[confirm the plan and run a preview|Guided-Task-Analysis]].
2. Scroll to **Recording timeline**. Read the pair name, processing stage, units and **Representative-pair QC** above the chart.
3. On **Modeled events**, select the **Tapping/Left** bar at **212.864 s**. Check for **Tapping/Left · Source row 8**. In this example it is item 7 of 92.
4. If the bar is hard to find, choose **Reset view**. From item 1, an excluded `15.0` event on source row 2, choose **Next item** six times. The row number refers to the original event table.

![A representative HbO and HbR pair for S1_D2 with the selected Tapping/Left event and modeled sample bounds.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/recording-timeline.png)

The red and blue lines show one automatically chosen pair of oxygenated and deoxygenated haemoglobin (HbO and HbR) traces at the general linear model (GLM) input, in µM. The viewer favors complete pairs retained in the model and uses pair QC to break ties. The example shows `S1_D2`. A pair can pass while other channels are flagged.

## Read the selected interval

For row 8 the original onset is **212.864 s** and the duration is **5 s**. The model uses samples `[1663, 1702)`. Sample 1663 is included and 1702 is the first sample after the interval. At 7.8125 Hz those 39 samples span 4.992 s. This explains why the displayed end is 217.856 s.

For your own data, check the event file first. An applicable explicit events table takes precedence over embedded task markers. Keep [[Hb-derived candidates|Native-Recordings]] separate from measured events.

**At the recording boundary** · An impulse before the first sample stays outside the recording. A block ending at or before zero contributes no samples. For a block crossing zero, the design and preview start at zero and round only the observed duration, with at least one sample. The audit retains the original onset. A zero-duration event is an impulse with zero duration samples. Even a very short positive duration can occupy one sample. See the [event boundary rules](https://github.com/tianzilei/fnirs-flow/blob/v1.3.4/docs/specs/fnirs_flow_public_api.md#event-sample-boundaries).

| Track | What to inspect |
| --- | --- |
| Modeled events | Match the condition and source row to the original onset, duration and sample bounds. A modeled condition can have zero weight in this contrast. |
| Excluded events | Select a bar or step through items to read the reason, such as an include flag or excluded condition. An event without a usable time may have no bar. |
| Signal intervals | Check whether the reason names an acquisition gap, a recorded bad segment or non-finite GLM input. A non-finite value can belong to another channel. |

- **Move between events** with **Previous item** and **Next item**, or focus an item control and press the left or right arrow.
- **Page through the list** with **Next page** or **Previous page** when available. This keeps the same time window.
- **Change the window** with **Zoom in**, **Pan earlier** or **Pan later**. Zoom centers on the current window. **Reset view** restores the overview.

**Try it yourself.** In [[Raw Recordings|Raw-Channels]], display the two `S1_D2` wavelengths from 205 to 225 seconds and mark 212.864 seconds. Return to Guide and find row 8. The times agree. The raw voltages and the processed concentrations have different units. Use the saved contrast estimate to assess the comparison.

## Run the batch once

If you already have a completed batch, skip to the channel flags. Otherwise return to **Guide**, review the preview warnings and choose **Run full analysis**. If it is disabled, check that the successful preview belongs to the latest confirmation.

Save the **formal run ID**. Compare the recording counts with the approved list. For this example expect five successes, zero failures and zero skips. [[Resolve unexpected counts|Troubleshooting]] before interpreting the results.

## Inspect individual channel flags

1. Open **Runs → Execution History**. Select the formal run ID you saved and open its **Results**.
2. Select **QC Results**. Find the `sub-01` summary JSON. In **Channel QC** choose **View 56 channels**.
3. Check the filename at the top of the dialog, then turn on **Flagged only**. The numbers still refer to the original QC rows. They cannot identify a processed HbO or HbR estimate on their own.

![Filtered Channel QC for sub-01 showing 16 flags among 56 channels with the original indices preserved.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/qc-filter.png)

In this run 16 of 56 channels are flagged. The first three displayed indices are 0, 1 and 4. Filtering preserves the original zero-based QC indices. Read `sci_values` for the scalp coupling index and `bad_channel_mask` for the saved decision. Hover over a rounded score for the stored value. A dash means the value is missing.

Clear the filter to see all rows and press Escape to close the dialog. A summary without a mask has no **Flagged only** control. The count of QC flags and the number of channels excluded from the GLM describe separate decisions.

Open the **Channel** tab for estimates. Match the recording, signal stage, channel labels or mapping, chromophore and contrast before comparing files. Continue with [[Results and export|Results-and-Export]].
