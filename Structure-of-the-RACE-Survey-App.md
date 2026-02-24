Many of the content elements on the app are maintained in a [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1AIQ0JEUA20D-g32uRQfRMZb0wW4SXl2n8Lwb_62uW-o/edit#gid=0).

This spreadsheet functions as the primary content management system for the app. Most routine annual updates (links, text, section organization, task lists) should be made here rather than directly editing HTML files.

---

# Spreadsheet Structure

## `entries` Tab

The **`entries`** tab holds many of the records for the different pages on the app. Each row corresponds to a content element rendered on the website.

### Updating Links (Annual Survey Updates)

To update links according to the year/survey:

- Modify the link in the **`url_loc`** column.
- Follow the same formatting convention used in existing rows.
- Ensure the link is consistent with:
  - Your local clone/fork of the repository
  - The G: drive version of the repository (`G:\RACE_Survey_App`)
- Verify that the linked file exists in:
  - The local `files/` folder
  - The corresponding location in the G: drive version

> **Important:** Broken links will render on the page but will fail when clicked. Always test links locally before rebuilding the app using the `checkLinks()` function.

---

### Updating Text

To update displayed text:

- Modify the text in the **`title`** column.
- This updates the visible content on the page.
- Maintain consistent formatting and capitalization across entries.

---

### Reorganizing Sections

Sections on a page are determined by the **`section`** column.

To reorganize content:

- Modify the text in the `section` column.
- Rows with identical `section` values are grouped together.
- The order of sections follows their appearance in the processed data.

> **Case Sensitivity Warning**
>
> The workflow is case-sensitive.
>
> For example:
> - `Metis`
> - `METIS`
>
> These will be treated as two separate sections.
>
> Always ensure:
> - Consistent capitalization
> - No trailing spaces
> - No duplicate section names with slight variations

---

## `task_list_data` Tab

The **`task_list_data`** tab controls the task list content displayed in the app.

Key points:

- The order of rows in the spreadsheet determines the order in which tasks appear on the app.
- Reordering rows in the spreadsheet will reorder them in the rendered app.
- Edits are made directly to the spreadsheet (no code changes required).

---

## `taxa_guides` Tab

The **`taxa_guides`** tab controls the taxonomic guides content displayed in the app.

Key points:

- The order is determined first by the section and then by the subsection

---

# How Changes Flow Into the App

When changes are made in the Google Sheet:

1. Changes are automatically saved and versioned within Google Sheets.
2. When `sub_tasks/03_data.R` is called within the `run.R` script:
   - The updated Google spreadsheet is pulled.
   - The data are processed and cleaned.
   - A local copy is saved in the `data/` folder.
3. The remaining scripts render pages using this updated data.

---

# Annual Update Workflow (Recommended Process)

To ensure updates are consistent and reproducible each year:


## Step 1 – Ensure all files are updated

You can refer to the spreadsheet ![here](https://docs.google.com/spreadsheets/d/1V-jY808DWnWPu_90WDWBxW8Ih91XwlcGRWwzmopv9os/edit) for the files that should be regularly updated on the survey app, as well as the POC for each document. New versions of the files must be places in the `files` folder on the G drive in the correct subdirectory. 

- Ensure the previous version of the file is deleted to avoid confusion between versions
- **Important** ensure the file path and name matches the path in the `url_loc` colu


## Step 1 – Update the Google Sheet

- Update links (`url_loc`)
- Update text (`title`)
- Reorganize sections (`section`)
- Update task list (`task_list_data` tab)

## Step 2 – Sync Files

- Confirm all linked files exist in:
  - The G: drive `files/` folder
  - Your local repository `files/` folder
- If needed, copy the latest `files/` folder from the G: drive.

## Step 3 – Rebuild the App

- Run `run.R`
- Confirm:
  - No errors in the console
  - Pages render as expected
  - Sections appear correctly grouped
  - Links work locally

## Step 4 – Commit Changes

- Commit updated code (if applicable).
- Do **not** commit large data files from `files/`.
- Push changes to GitHub.

---

# Common Issues to Watch For

- Case mismatches in `section` column
- Trailing spaces in section names
- Broken or outdated links in `url_loc`
- Forgetting to sync the `files/` folder from the G: drive
- Spreadsheet rows reordered unintentionally

---

# Key Principle

The Google Sheet controls most content.  
`run.R` pulls that content.  
The `sub_tasks/` scripts render it.  

If something looks wrong on the app, first check the spreadsheet.
