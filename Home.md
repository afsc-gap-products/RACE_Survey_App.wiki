# Structure of the RACE Survey App

All the information associated with updating the content of the survey app can be found in [this Google folder](https://drive.google.com/drive/folders/1KoOCGzrBn7u6YuoxpRW-VBAuJt3ZBOAy) on google drive.

This [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1AIQ0JEUA20D-g32uRQfRMZb0wW4SXl2n8Lwb_62uW-o/edit#gid=0) functions as the primary content management system for the app. Most routine annual updates (links, text, section organization, task lists) should be made here rather than directly editing HTML files.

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

> **Important:** Broken links will render on the page but will fail when clicked. Always test links locally before rebuilding the app using the `subtasks/00_housekeeping.R` script.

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

The **`task_list_data`** tab controls the [task list content](https://afsc-gap-products.github.io/RACE_Survey_App/Tasklists_Beginning_of_Survey_or_Leg.html) displayed in the app.

Key points:

- The order of rows in the spreadsheet determines the order in which tasks appear on the app.
- Reordering rows in the spreadsheet will reorder them in the rendered app.
- Edits are made directly to the spreadsheet (no code changes required).

---

## `taxa_guides` Tab

The **`taxa_guides`** tab controls the [taxonomic guides content](https://afsc-gap-products.github.io/RACE_Survey_App/Species_Info_Species_ID_Guides.html) displayed in the app.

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

## Step 0 - Create archive of previous Survey app

On the `G drive`, first copy the zipped versions of the app (lite and full), as well as the entire RACE_Survey_App folder to the appropriate year subfolder in the  RACE_Survey_App Archive folder. This will ensure that we maintain a record of each year's survey app for posterity.


## Step 1 – Ensure all files are updated

You can refer to the spreadsheet [here](https://docs.google.com/spreadsheets/d/1V-jY808DWnWPu_90WDWBxW8Ih91XwlcGRWwzmopv9os/edit) for the files that should be regularly updated on the survey app, as well as the POC for each document. New versions of the files must be places in the `files` folder on the `G drive` in the correct subdirectory. I recommend sending an [email](https://docs.google.com/document/d/1Ghk9mZJqJw5-RLby6Co6HL5iX32aNVmJTU5fRlFkGVQ/edit?tab=t.0) requesting files in February each year. It is helpful to have people upload the files to a [google poll link](https://docs.google.com/forms/d/e/1FAIpQLSe6B1kfnZ9D8kwebVv1vyxODKQjJyaTRcb91XX27v38-rw6Zg/viewform?usp=dialog) so they are all found in one place. 

- Ensure the previous version of the file is deleted to avoid confusion between versions
- **Important!** ensure the file path and name matches the path in the `url_loc` column of the survey_app_data spreadsheet EXACTLY


## Step 2 – Update the Google Sheet content, if needed

Content here: [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1AIQ0JEUA20D-g32uRQfRMZb0wW4SXl2n8Lwb_62uW-o/edit#gid=0)

## Step 3 – Rebuild the App

- Run `run.R`
- Confirm:
  - The correct surveys are being rendered (i.e. the `srvys` variable on line 14 includes either `GOA` or `AI`, as appropriate for the year)
  - No errors in the console
  - Links work locally (run the `00_housekeeping.R` script)
  - Pages render as expected
  - Sections appear correctly grouped
- Recommended to keep `remake_species_pages` set to FALSE. This will ensure that the pages linked on the [Fish ID by Taxa page](https://afsc-gap-products.github.io/RACE_Survey_App/Species_Info_Fish_ID_by_Taxa.html) do not re-render. Otherwise, this will take an extended amount of time and generally is not necessary as content doesn't change. Note: the data for these pages is pulled from the `survey_app_species_id` [spreadsheet](https://docs.google.com/spreadsheets/d/172nNe_qrK0CWGNC4kR9gh27B-nyTgEj03uf4opGv5iU/edit?gid=1291948377#gid=1291948377) in google drive.
> Tip: Periodically run the entirety of the `subtasks/00_housekeeping.R` script. It will automatically run the first three sections which check link functionality but the script also contains commented out functions to identify duplicate files, orphaned files, and old files to help maintain an organized file system.

## Step 4 – Commit Changes

- Commit updated code (if applicable).
- Do **not** commit data files from `files/`. These are already exempted using the .gitignore file
- Push changes to GitHub.

## Step 5 – Launch version

- When the app is completed for that year, create a new version on Github
- Generate zipped versions on G drive. 
>   1. Open Command Prompt
>   2. Add 7Zip to your 'path' so the system can access the program 
> 	`set PATH=%PATH%;C:\Program Files\7-Zip\`
>   3. Navigate to the G drive
>       `G:`
>   4. Navigate to survey app folder
> 	`cd G:/RACE_Survey_App`
>   5. Zip folder without movie files (Note that this will trigger an error if a zip folder of the same name already exists)   
> 	`7z a -tzip ../RACE_Survey_App_Lite.zip * "-xr!*.mp4" "-xr!*.mov" "-xr!*.avi" "-xr!*.wmv" "-xr!*.mkv" "-xr!*.flv"`
>   6. Zip folder with movie files      
> 	`7z a -tzip ../RACE_Survey_App.zip *`
- Ensure the new version of the survey app is present on the "golden image" versions of the Wheelhouse and Metis computers.
- (Email)[https://docs.google.com/document/d/16tS6eUIoIkSKA4PwM7Uen7E_FnmApqaDmwRsqHPrUJo/edit?usp=drive_web&ouid=105804473066631278798] RACE that the new version is ready to be copied and carried up for the survey!

---

# Common Issues to Watch For

- Case mismatches in `section` column
- Trailing spaces in section names
- Broken or outdated links in `url_loc`

---
