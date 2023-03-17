Many of the content on the app are in this [survey_app_data](https://docs.google.com/spreadsheets/d/1AIQ0JEUA20D-g32uRQfRMZb0wW4SXl2n8Lwb_62uW-o/edit#gid=0) spreadsheet. The entries tab in the spreadsheet holds many of the records for the different pages on the app. Types of changes that are made here include:

* Updating links according to the year/survey: to do this, modify the link in the url_loc column in a similar format to the other records in that column. Make sure the link is consistent with your local clone/fork of the repo and the G:drive version of the repo. 
* Updating text: to do this, modify the text in the title column. 
* Reorganizing sections: you can reorganize the sections in the page by modifying the text in the section column. Note that you workflow is case-sensitive, e.g., creating specifying "Metis" and "METIS" in the section column will create two separate sections.
* Updating the task list: the task list content is in the task_list_data tab in the survey_app_data spreadsheet. Note that the order of the contents in the spreadsheet is how it appears on the app.

When you make changes on the googlesheet, changes are automatically saved and versioned and then when sub_tasks/03_data.R is called within the run.R script, the updated google spreadsheet is pulled and locally saved in the data/ folder. 