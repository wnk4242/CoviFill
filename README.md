# Covidence Autofill

A browser-based tool for transferring extracted study data from a spreadsheet to Covidence for systematic reviews and meta-analyses.

## Background and purpose

Many systematic reviewers prefer to extract study data in Excel spreadsheets, but manually transferring these data into Covidence involves repetitive work and can introduce transcription errors. To streamline this process, I developed **Covidence Autofill**. The tool adds a floating panel to the Covidence interface that allows reviewers to import their extracted data and automatically populate, verify, and complete data extraction forms for multiple studies in batches.

## Key features and how to use them

### 1. Load the data extraction spreadsheet

Once the userscript has been installed and configured for your review, open the **Extract** study list in Covidence. Click **Choose CSV…** on the autofill panel and select your extraction spreadsheet, saved as `DataExtractionSheet.csv`.

The panel displays the studies in the spreadsheet, their Covidence study numbers, short citations, and the total number of studies marked as ready or not ready for autofill. You can move the panel by dragging its heading or collapse it when you need more space to read an article.

If you make changes to the spreadsheet outside Covidence, click the circular arrow (↻) next to the file name to load the updated data. In Chrome or Edge, the browser can remember the selected file, so you do not need to locate it again each time you refresh the panel, provided the required file access is available.

### 2. Manage and select studies for autofill

Not all studies in an extraction spreadsheet are necessarily ready to be entered into Covidence. Some may still need to be checked by another reviewer, while others may require clarification or additional data extraction.

The panel uses a **Go/No-go** system to help reviewers manage this process:

- **Go:** The study is ready for automated data transfer.
- **No-go:** The study should not be processed automatically at this time.

You can change this status directly in the panel without switching back to your spreadsheet. When the browser has permission to edit the CSV file, the change is also saved in the original file. These statuses refer to readiness for autofill, not to study inclusion or exclusion decisions.

On the Extract study list, the panel also displays the designated reviewer's extraction progress in Covidence (e.g., *Not started*, *In progress*, *Completed*, or *Not assigned*). This makes it easier to identify which studies still need attention. Click **Refresh statuses** to update this information from Covidence.

You can sort studies by Covidence number, audit entry (if your team uses one to track data checks), or autofill status. You can also filter the list to display only Go or No-go studies.

![Study selection panel displaying fictional studies, reviewer progress, Go/No-go switches, and range selection.](docs/figures/study-selection.png)

*Figure 1. Study selection panel. All studies and reviewer labels used in the illustrations are fictional.*

To select studies for autofill, tick their checkboxes individually or enter a range of Covidence study numbers and click **Select range**. For example, entering `901–904` in Figure 1 selects Hillview Trial 2021 (#902) and Harbor Trial 2023 (#904). Alder Trial 2020 (#901) is not selected because the designated reviewer has already completed its extraction, and Linden Trial 2022 (#903) is excluded from the batch because it is marked No-go.

### 3. Autofill an individual study

If you prefer to work on one study at a time, open its extraction form in Covidence. The panel identifies the corresponding record in your spreadsheet by matching the article title with the study number or short citation. It then displays a preview of the information to be entered.

![Individual study autofill panel with a preview of the fictional Harbor Trial.](docs/figures/single-study.png)

*Figure 2. Individual study panel. In this fictional example, the spreadsheet contains the study design and the number of randomized participants (98). The fields shown depend on the extraction template used for the review.*

After reviewing the preview, click **Fill and complete this study**. The panel automatically navigates through the configured sections of the extraction form and enters the corresponding values, replacing existing values where needed. It distinguishes between a reported count of zero and an empty spreadsheet cell; zero is entered as a valid value, while a blank count is skipped rather than replaced with zero.

Before marking the extraction as complete, the tool reloads the form and checks whether the values entered have been saved correctly in Covidence. If the checks pass, it selects **Complete** and checks for confirmation from Covidence. If it encounters a problem, it reports the issue so that the reviewer can address it.

This feature is particularly useful when you want to transfer and check individual studies before processing a larger batch.

### 4. Autofill multiple studies in a batch

For reviews with many included studies, the batch autofill feature reduces the need to open and complete each extraction form manually.

Select the studies you want to process in the study selection panel and click **Fill and complete selected studies**. The tool opens a separate browser tab and processes the selected studies one at a time in ascending order of their Covidence study numbers. For each study, it follows the same entry, verification, and completion process described above before moving on to the next study.

The original study list remains open so you can monitor the progress of the batch. Keep both tabs open during the process. If the browser blocks the new tab, allow pop-ups for Covidence and try again.

### 5. Monitor progress and handle studies that need manual review

Extraction forms may differ in structure across studies. For example, a study may have several result rows when the spreadsheet contains only one count, making it unclear where that count should be entered. In such cases, the panel reports the problem and pauses instead of guessing which row to use.

![Batch progress panel with controls to skip the current study or stop after it finishes.](docs/figures/interrupted-batch.png)

*Figure 3. Controls available while a batch is running.*

You can use **Skip** to leave the current study for manual review and continue with the remaining studies. Any entries already saved in Covidence may remain in the form. Alternatively, click **Stop after this study** to finish the current study without starting another one. The remaining unprocessed studies stay selected.

![Batch summary reporting a skipped study and a successfully completed study.](docs/figures/batch-summary.png)

*Figure 4. Example of a batch summary.*

In the fictional example above, Hillview Trial 2021 (#902) requires manual review because its results table has two rows, while Harbor Trial 2023 (#904) has been successfully completed. The summary helps reviewers identify which studies require follow-up without having to check every extraction form individually.

Skipping a study does not exclude it from the systematic review or undo entries that have already been saved. If completion was already requested, check the study's actual status in Covidence before attempting it again.

## Installation and use in other reviews

Covidence Autofill runs through Tampermonkey, a browser extension that allows users to add custom features to websites. Desktop Google Chrome or Microsoft Edge is recommended for the ability to refresh the spreadsheet and update Go/No-go statuses directly in the original CSV file.

The current version was developed for a specific review rather than as a universal tool that works with every Covidence extraction template. Before using it in another review, the userscript needs to be adapted to the review's Covidence ID, the designated reviewer's name, and the corresponding spreadsheet columns, form questions, fixed entries, and results tables.

Once this configuration is ready:

1. Install Tampermonkey in your browser.
2. Create a new userscript in Tampermonkey, paste in the configured script, and save it.
3. Prepare the extraction spreadsheet using the column names expected by the configured script and save it as `DataExtractionSheet.csv` (CSV UTF-8 is recommended). Include the Covidence study number, short citation, full article title, extraction data, number of extraction rows, and Go/No-go status. An audit entry number can be included if applicable.
4. Open your review in Covidence, refresh the page, and open the autofill panel to load the CSV.

The current version supports studies with a single extraction row in the spreadsheet and an unambiguous result cell for each count to be transferred. More complex forms require manual extraction or further adaptation of the script. The fictional examples in this guide illustrate the workflow, rather than a ready-to-use configuration for a trial review.

I recommend testing the tool on a small number of studies before using the batch feature. Keep a backup of the extraction spreadsheet and review the configured entries, including any existing Covidence suggestions that the script is set to accept. The automatic verification checks whether the intended values have been saved, not whether the original extracted data are scientifically correct or whether all questions in the form have been answered.

Covidence Autofill is an independent browser tool, not an official Covidence feature. The tool reads a locally selected spreadsheet and enters data through the existing Covidence interface; it does not use an external AI service. Its main purpose is to make the transfer of extracted data more efficient, so reviewers can spend less time on repetitive data entry and more time on reviewing the quality of the evidence.
