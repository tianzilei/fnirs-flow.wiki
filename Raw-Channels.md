Open **Data → Raw Recordings** after finding the SNIRF files. In this exercise you will plot two wavelengths from one source–detector pair, mark the event at **212.864 seconds**, then look for it in the [[processed recording timeline|Recording-Timeline]].

| Question | View | What the values mean |
| --- | --- | --- |
| What did the instrument record? | **Raw Recordings** | Intensity at each wavelength, in volts in this example |
| Which events entered the model? | **Guide → Recording timeline** | Processed oxygenated and deoxygenated haemoglobin (HbO and HbR) for a representative pair |
| Which channels were flagged? | **Results → QC Results** | The saved quality-control (QC) decisions for a completed run |

For [[native recordings|Native-Recordings]], compare acquisition annotations with the event source in the task manifest. A separate task events table can contain reviewed timing edits that the raw display does not show.

## Pick two channels

1. Use **Find recordings** in [[Guide|Guided-Task-Analysis]] or [[Data → Dataset|Projects-and-Data]]. For this exercise use the [finger-tapping example](https://doi.org/10.5281/zenodo.5529797).
2. Select **Data → Raw Recordings**. From **Participant matching**, **Inspect raw recordings** opens the same panel when a join preview is available.
3. In **Recording**, choose `sub-01/nirs/sub-01_task-tapping_nirs.snirf`. Check the header for 56 channels, 23,239 samples and 7.8125 Hz.
4. Expand **Channel settings**. Choose **Clear all**, type `S1_D2` in **Filter channels** and select **S1_D2 760** and **S1_D2 850**. If only those two names match, **Select all** selects both. Collapse the settings to see more of the plots.

![Two matching wavelength channels selected for source 1 and detector 2.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/channel-settings.png)

Check **Selected** before closing the panel. It should read **2**. If extra traces appear, hidden selections may still be active.

| Control | Scope |
| --- | --- |
| **Matching** / **Selected** | Names that pass the filters / traces currently plotted |
| **Select all** / **Invert selection** | Matching names only |
| **Clear all** | All selections, including hidden ones |
| **Only marked bad** | Existing marks in the recording. Viewer notes and analysis QC flags are separate. |

## Inspect the same seconds on every trace

In the bottom bar, enter **Start** `205` and **End** `225`, then choose **Set range** or press Enter. Keep **Smooth** off. Both plots should span 205–225 seconds.

![Two S1_D2 intensity traces in volts over the same 20 seconds with the range controls below.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/raw-recording.png)

Read the unit and **Range** on each plot. The plots scale their vertical axes independently. Equal heights on screen can represent different voltages. Here, both traces dip around 217 s, but their voltages differ. Compare the timing first. A dip alone cannot tell you what caused it.

- **Zoom in** halves the displayed span. **Zoom out** widens it. Use the left and right arrows to move all plots together. **Full recording** resets the time window.
- A long overview preserves local minima and maxima. Zoom in to inspect individual samples. If the axes use relative labels, read the offset printed above the curve.
- **Smooth** shows a moving average. Set the window in seconds from 0.1 to 60. Turn it off to inspect the original samples. This display setting leaves the analysis unchanged.

## Leave a note and find it again

Click a curve near the point of interest or choose **Add annotation** below it. On `S1_D2 760`, set **Time (s)** to `212.864` and enter `Check Tapping/Left onset against source row 8.` Choose **Save annotation**.

Click the saved timestamp to center the view on that point. Reopen the same recording and channel after a reload to see the note. Use **Edit annotation → Save annotation** to revise it, or **Delete annotation → Confirm delete** to remove it.

The server stores these notes separately for this project and recording. They leave the SNIRF file, event table and model exclusions unchanged. For a review with a colleague, include the recording, channel and time in your notes.

## Optional channel clustering

Expand **Channel settings** and choose **Auto → Cluster channels**. Clustering uses detrended raw signals in the current window. The status line gives the interval, sample count and correlation threshold. **Fixed k (K-medoids)** lets you set a total number of clusters. Try `4` on the full example recording.

Choose a **Channel cluster** to narrow the list. To plot just that group, clear the search and **Only marked bad**, then choose **Clear all → Select all**. A cluster groups similar traces. It leaves the bad-channel marks unchanged. Inspect each trace before making a quality decision.

After changing the time range or clustering settings, choose **Re-cluster view**. Widen a very short window if the sample count is insufficient. **Clear clusters** restores the ungrouped list.

**Next** · Return to **Guide**. If you have not run the recording preview, [[confirm the comparison and start it|Guided-Task-Analysis]]. Once it completes, [[find source row 8 on the timeline|Recording-Timeline]].
