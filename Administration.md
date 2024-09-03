# Administration

For Fetchalon there is a tool to do some minor administration, like update files from development and list logs and errorlogs. The tool is reachable from the __Tools__ menu

## Update
Here files that have been updated in the *Development*-folder can be listed and updated to the production folder.

Click __Search for updates__ and all files will be listed in the grid below.

Select one or more files that should be copied to production.

### File status
#### Dev
A file with the *Dev*-status will be listed with a red background and can not be selected for update

#### Test
A file with the *Test*-status will be listed with red text

#### Prod
A file with the *Prod*-status will be listed without any styling

#### Updated or New
The "File is ..."-column indicates if the listed file is updated, compared to the file in the production folder with the same name, or if it is a new file.

### Opening diffwindow
With the __Open diff window__ button, a diff is made between the dev and prod files and listed in a separate window.

### Opening files
Above the filelist grid, are buttons to open the files in either Notepad or Notepad++ (depending on if Notepad++ is installed).

### Updating files
When files are updated a check is first made to see if the updated file passes some tests:
 * If the script writes to log
 * If there are any localization variables that are not used or are being used but does not exist in the script- or XAML-file
 * If script contains necessary script information
 * If file contains any TODO notes
 * If any obsolete functions are used, these are functions marked as obsolete in an older verion of Fetchalon, though the functionality can still be used. A function will be marked as obsolete if the CodeInfo contains a definition following this format:
   * [Obsolete \<Description for being obsolete\>]

If any of these tests fail, the file will be listed in the FailedUpdates list. In the list is a summary of what test failed.

From the list, each failed file can be checked to be allowed to update anyway.

When a file is updated, the current file in production will be copied to the *Rollback*-folder. With this a failed update can be rolled back to its previous version.

## Logs
Parse logs and list them per function/tool

## Errorlogs
Parse errorlogs and list them per function/tool

## Rollbackmachine
List previous versions of a file that have been updated and copy that version back into production.

## KB Summary
Create a summary of all functions and tools to be used in a HTML-based knowledge base. The summary will have a style guide as preamble. Each row will contain the name of the function/tool, followed by its description that is placed in its CodeInfo.

Depending on other settings in CodeInfo, the summary will inform this. Some predefined permission groups will place the function/tool in a separate list at the end of the summary.