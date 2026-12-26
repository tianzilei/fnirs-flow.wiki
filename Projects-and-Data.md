Choose the project folder once in **Projects**. In **Data**, find the recordings and, if your study needs participant metadata, match each recording to a table row. The [[guided example|Guided-Task-Analysis]] can discover recordings directly in Guide.

## Create or resume a project

If you already have a project, go to **Projects**, select it and check its details. Choose **Continue guided analysis** or **Open project**. **Data**, **Runs** and **Export** open that project's saved work. For previous designs see [[project history|Import-and-History]].

| For a new project | Select in **Projects** | Opens |
| --- | --- | --- |
| Public tapping example | **Set up the example** | Guide with the example's event policy |
| Your own BIDS-NIRS task | **Analyze my data** | Guide with your recording labels |
| Custom processing graph | **+ New project** | Expert Flow editor |

1. Start the [[local WebUI|Installation]] and choose the entry above that matches your goal.
2. Enter a **Project name** such as `Tapping tutorial`. Use letters, numbers, spaces, underscores or hyphens. Keep the description portable.
3. Paste the full **Data folder path** on the server, or click **Choose**. In **Browse data folders**, select an available root and open subfolders until you reach the directory containing `sub-01` through `sub-05`. Use **Up** to go back and **Use this folder** to select it.
4. Check for **The server can read this folder**. Use **Change** to correct it before selecting **Create**. If the root is absent, check `FNIRS_ALLOWED_PATH_ROOTS` and restart the server.

## Find recordings

For MATLAB `.nirs`, NIRx and Aurora, check the companion files and event source before guided preflight. The [[native recording guide|Native-Recordings]] also covers the separate `local-study` file command and Kernel Flow Moments in expert Flows. Keep converted copies outside the original tree to avoid double counting.

With the project open, go to **Data → Dataset** and choose the dataset card that matches the files. For this example select **BIDS-NIRS Finger Tapping**. Leave **Dataset folder** blank when the project folder already contains the subject directories. Otherwise use **Browse project folders** or enter a path relative to that folder.

Choose **Find recordings** and inspect the discovery summary. Check the dataset ID, **Files**, **Runs** and metadata tables. The complete tapping example should have five runs. If you see only files, check the directory level and recording names. Use [[Raw Recordings|Raw-Channels]] to inspect one file before choosing processing settings.

## Optional participant table

Skip this step if the analysis does not use participant metadata. The two-row example uses `participant_id` for matching, `include` for inclusion and `cohort` for grouping.

```csv
participant_id,include,cohort
sub-01,1,A
sub-02,1,B
```

1. In **Data → Participants**, select a discovered table or type its project-relative **Table path**, such as `participants.csv`. Both CSV and TSV are supported.
2. Match **ID column**, **Include column** and **Group column** to the actual headers. Clear unused defaults. For help proposing these roles, try [[AI-assisted metadata import|AI-Settings-and-Suggestions]].
3. Select **Show advanced column roles** for an outcome label, site, scanner, covariates, session or timepoint. Pair ID, dyad ID and participant role support paired designs. Only assign roles that the table documents.
4. Select **Import table**. Review the validation messages, column roles and preview. A changed CSV needs another import.

![Participant import form with the advanced roles expanded. The fields are editable defaults.](https://raw.githubusercontent.com/wiki/tianzilei/fnirs-flow/images/participant-table.png)

## Reconcile the IDs

Open **Participant matching**. Compare **Matched**, **Results without participant metadata**, **Participants without data**, **Duplicate IDs** and **Excluded** with the intended population. For one unmatched row, compare the exact ID spelling with the recording. Check whether duplicates represent separate sessions before changing any row.

**Participant matching complete** means the table has at least one match and no table errors. **Ready** summarizes that check. Before running, account for every unmatched, duplicate and excluded row. If discovery changed, repeat the table import and review the matches again.

Return to [[Guide|Guided-Task-Analysis]] for a guided project or continue with the [[expert Flow editor|Flow-Editor]]. Converted recordings have additional eligibility checks in [[Vendor-processed Hb|Vendor-Processed-Hb]].
