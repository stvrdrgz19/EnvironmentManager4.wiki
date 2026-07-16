07/16/2026-----------------------------------------------------------------------------------------------------------------------------

2.0.0

**REMOVED** The Help option under the Help menu was removed, anything that would have been featured here can instead be shown on the About page.

**REMOVED** The Project link on the About Form.

**ADDED** The Team section on the About Form, as well as a link to my github.

**ADDED** A new Reload option from the File menu. Clicking on this option will reload Environment Manager according to Settings Values.

**UPDATED** Environment Manager Settings are no longer stored in a Settings.json file, instead, they are written to and read from built-in application settings. The first time this build or later builds are opened, if there are existing Settings.json settings being used, they will be migrated to application settings, and the Settings.json file will get deleted.

**FIXED** Environment Manager no longer blows up when trying to install ShipCenter builds.

**FIXED** Environment Manager no longer blows up when launching or accessing the About page when not connected to the Cavallo Network or VPN (it was trying to retrieve the latest build version from the fileserver and would throw an exception if it couldn't access it)

01/31/2026-----------------------------------------------------------------------------------------------------------------------------

1.1.5.0

**UPDATED** Exceptions are now logged to the `Log.txt` file in a way where new exceptions are prepended to the beginning of the log, so newer exceptions appear first.

**ADDED** An `Exception Log` form, available from the `Tools` menu. Clicking on this option will open the form, loading the contents of the `Log.txt` file. The user can then press the `Open File` button to open the `Log.txt` file, or press the `Close` button to close the form. 


01/31/2026-----------------------------------------------------------------------------------------------------------------------------

1.1.4.0

### Database Management – Changes & Removals

**REMOVED** `Run sppResetDatabase after restore` setting from Database Management.

**REMOVED** `Database to Reset/Update` setting from Database Management

**REMOVED** Reset Database Version checkbox from the Install form.

**UPDATED** The Reset Database Version tool now requires the user to explicitly select a database.

### UI & Form Updates

**ADDED** Database combobox to the Install form.

**ADDED** Database combobox to the Launch Build form.

**UPDATED** Button label Restore DB → Restore DB Backup.

**UPDATED** Button label Overwrite DB → Overwrite DB Backup.

**UPDATED** Button label New DB Backup → Create DB Backup.

**UPDATED** Form name New Database Backup → Create Database Backup.

**REMOVED** Confirmation prompt when selecting Create DB Backup.

### Database Backup/Restore/Overwrite UI Enhancements

**UPDATED** Backup Name and Description fields moved into a `Backup Details` group box.

**ADDED** `Databases to Include` group box below Backup Details.

**ADDED** `Check All` button to select all databases in the lvDatabase list view.

**ADDED** `Uncheck All` button to deselect all databases in the lvDatabase list view.

**ADDED** Read-only label displaying the configured SQL Server connection.

**ADDED** List view displaying all available databases for the configured SQL Server connection.

### Behavior Improvements & Bug Fixes

**FIXED** Database Management no longer throws an exception when a database backup is missing a description.txt file.

**UPDATED** Restore DB Backup, Overwrite DB Backup, and Create DB Backup actions now allow users to select specific databases to back up or restore.

**FIXED** Exceptions are no longer thrown when restoring databases that do not exist in the local environment.

12/12/2025-----------------------------------------------------------------------------------------------------------------------------

1.1.3.0

FIXED: An exception is no longer thrown when scrolling to or selecting a database backup that has no `description.txt` file available.

10/27/2025-----------------------------------------------------------------------------------------------------------------------------

1.1.2.0

FIXED: Exceptions thrown when `Overwrite DB` or `New DB Backup` actions of Database Management will no longer silently throw and log the exception, instead, the Exception Form will be shown (the exception will still be logged to the log file).

FIXED: Logging exceptions to the log file will no longer just overwrite any prior log entries, instead, new log entries will be appended to the end of the log file.

03/22/2023-----------------------------------------------------------------------------------------------------------------------------

1.0.45.0

UPDATED: Waterbot now uses windows toast notifications and is visible again

UPDATED: ListView grids now sort date columns by date as expected, instead of numerically. 

03/21/2023-----------------------------------------------------------------------------------------------------------------------------

1.0.44.0

ADDED: Beta Waterbot (currently disabled while some kinks are getting worked out)

UPDATED: Replaced some strings with constants

FIXED: Moved/re-wrote some of the SQL stuff, better handle not being connected to the SP network

12/13/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.38.0

ADDED: Versioning for Settings File. This should make updating its layout easier to roll out in the future.

UPDATED: Removed Core Modules file generation/calls. Core Modules lists are now stored in code, which should prevent getting out of sync.

UPDATED: Now detect and delete pass/fail database update logs that are generated when running the database update for SalesPad on Install.

UPDATED: Now display a failed database update message when the database update for SalesPad fails when running the update on Install.

11/28/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.37.0

ADDED: Unlocked "Install GP" - ripped from Manage Setup

FIXED: Refreshing grids that are scrollable should no longer constantly reduce the size of columns

11/08/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.36.0

REMOVED: The "Stop All" Services button was replaced with a "Restart Service(s)" one that now restarts the selected service(s)

ADDED: New Setting "Run sppResetDatabase after restore" - if enabled, will run this proc to reset the db version for the selected db after restoring a backup

ADDED: New Setting "Database to Reset/Update" - The target database to reset for the above setting, and the target database used to run the db update for when installing SalesPad builds (if the option is selected on install). If nothing is set here, it defaults to "TWO"

UPDATED: SQL Password setting label was updated, was missing a space and colon

UPDATED: Update Database Description no longer prepends "Updated on" Text to the top of the description

UPDATED: Launch Build now supports deleting DLLs from installed builds with a warning

UPDATED: Start Service button was renamed to Start Service(s). This also now supports multi-select

UPDATED: Stop Service button was renamed to Stop Service(s). This also now supports multi-select 

10/24/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.35.0

REMOVED: Settings - Database List

UPDATED: Reset Database Version now pulls db list from stored SQL server connection, not settings

UPDATED: New/Overwrite Database now queries the stored SQL Server connection for databases to backup

UPDATED: Restore Database now queries the selected backup file for database files

FIXED: Added Vertical scrollbars to New Backup and Edit Description Forms

FIXED: The Business Analyzer folder will no longer appear for GP Installations

9/14/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.34.0

ADDED: Settings - Added a "Save & Exit" (btnSaveExit) button that combines the functionality of the "Save" button and the "Exit" button

REMOVED: Settings - btnSave (Removed the "Save" button from the Settings Screen)

REMOVED: Settings - btnExit (Removed the "Exit" button from the Settings Screen)

9/13/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.33.0

FIXED: Delete Builds now no longer throws object reference error due to product name change

9/13/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.32.0

UPDATED: Updated product names / Configurations.json / CoreModules.json to reflect this

9/12/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.31.0

ADDED: Added version number to the main form for quick reference

UPDATED: Copying DLLs from the Build Installs form now trims the x86/x64 versions and file extensions

FIXED: Launch Build > ShipCenter no longer displays core modules in the DLLs listbox

FIXED: Launch Build > SalesPad Mobile no longer displays any DLLs, since there aren't any extended/custom DLLs for that project at this time

9/1/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.30.0

FIXED: Launch build should now successfully display installed custom modules for non-SalesPad products. 

UPDATED: Non-Steve users now have access to the "Regenerate Core Modules File" "Tool" option. This replaces the existing CoreModules.json file residing in ..\Environment Manager\Files with an updated version. 

8/31/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.29.0

FIXED: Installing DataCollection DLLs should no longer cause DC to blow up (Properly renaming them on copy now).

8/31/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.28.0

FIXED: Clicking the Install button > Closing the OpenFileDialog window and then clicking the install button again would not re-launch the OpenFileDialog window. This was introduced in 1.0.18.0 "Users should no longer be able to open duplicate forms". Clearing out the form instance variable when closing the OpenFileDialog window now.

1.0.27.0

UPDATED: Minor adjustments in preparation for demo

8/29/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.19.0 - 1.0.26.0

UPDATED: Auto-update now works as expected

8/29/2022-----------------------------------------------------------------------------------------------------------------------------

1.0.18.0

UPDATED: Users should no longer be able to open duplicate forms

UPDATED: Tabbing should be better in each form

UPDATED: The show/hide button for SQL Password Settings has been updated to have actual icons

8/25/2022-----------------------------------------------------------------------------------------------------------------------------

ADDED: Created and implemented the About form

ADDED: About form - Displays current version of the app

ADDED: About form - Checks for updated versions of the app

ADDED: About form - A button with the Environment Manager logo - clicking this will prompt the user to install the latest version of the app

ADDED: About form - Links to pages for the project were added

ADDED: On launch of Environment Manager, if there is a new version of the app the user will be prompted to update to the new version