### Summary
![image](https://user-images.githubusercontent.com/38195799/179776288-a7cf0f3d-9478-4c51-ae5e-13d71b784127.png)

Environment Manager can be broken down into 4 sections:
* Dynamics GP Management: Allows the user to run their Dynamics GP Installations (In the future, the ability to install different versions of GP)
* SQL Service Management: Allows the user to start/stop their SQL (And soon SalesPad) Services (In the future, the ability to install different SQL Server Versions)
* Database Management: Allows the user to create new database backups, delete/restore/overwrite existing database backups
* Build Management: Allows the user to install new builds for SalesPad Products (SalesPad, Inventory Manager, SalesPad Mobile, Ship Center, Web Portal) or launch existing installations of these products.

### Dynamics GP Management
![image](https://user-images.githubusercontent.com/38195799/179774792-61fbb9af-1599-4bf1-8e50-f6fc81abb235.png)
- GP Installations Listbox: A Listbox containing GP folders (Installs) in `C:\Program Files (x86)\Microsoft Dynamics`
- Launch GP: Launches GP from the selected GP Installation folder (If shift is held while pressing this button, the folder for the selected GP will be opened)
- Launch GP Utils: Launches GP Utilities from the selected GP Installation folder
- Select a GP Version To Install: Combobox containing a list of GPs to "Install" - not currently enabled
- Install GP: "Installs" the GP Version selected in the above Combobox - not currently enabled

### SQL Service Management (Soon to be Service Management)
![image](https://user-images.githubusercontent.com/38195799/179775399-b8dc7340-7e93-4240-b239-cf1062e9e8cf.png)
- SQL Services ListView (Soon to be Services): A list of installed SQL Services/SalesPad Services and their status (running/stopped)
- Start Service: Starts the selected Service, stopping other services in the process if conflicting
- Stop Service: Stops the selected Service
- Install Service: The ListView originally listed many versions of SQL Server to install, pressing this button on one that wasn't installed would allow the user to install it. Reworking this.
- Stop All Services: Stops all of the services in the list

### Database Management
![image](https://user-images.githubusercontent.com/38195799/179776024-958a2846-3f9b-4eb1-9cef-95e79545a870.png)
- Select a Database Backup: Combobox, a list of zipped database backups stored in the settings defined directory
- Folder button: Launches the settings defined directory for database backups
- Database Description Textbox: When making backups with Environment Manager, the user is able to add a description of the backup (List of DLLs needed, special configurations), and they are written to a Description.txt file within the zipped backup file. This textbox displays the contents of that file for the selected database backup
- Restore DB: Restores the selected database backup over the current environment
- Overwrite DB: Overwrites the selected database backup using the current environment
- New DB Backup: Creates a new database backup to the settings defined directory, prompting the user to enter a name (required) and description
- Delete DB Backup: Deletes/Removes the selected database backup file from the settings defined directory. This action cannot be undone

### Build Management
![image](https://user-images.githubusercontent.com/38195799/179776143-8b0c86e2-0de2-40fe-9706-2d982728d3b0.png)
- Product Combobox: A combobox that displays the supported products Environment Manager can Install (SalesPad, Inventory Manager, SalesPad Mobile, Ship Center, Web API, GP Web)
- Version Combobox: A combobox that lets the user select what version (SalesPad only) of the selected Product they want to Install (Pre is still in progress)
- Install: Opens an install form, allowing the user to select where they want the product to be installed to, and if there are any Custom/Extended modules to add to the install. Shift-clicking on this button opens a form of previous installs and any DLLs that were added
- Launch Product: Opens a form displaying a list of installed builds for the selected product, allowing them to view any installed dlls and launch the install
- DLL Manager: Not currently working
- Build Folder: Opens up the Settings defined directory the selected product is typically installed to (not working for SmartBear/Kyle modes)

### Other
![image](https://user-images.githubusercontent.com/38195799/179776247-28753a12-1261-4eb2-9480-3c5682aa85da.png)
- Wi-Fi IP: The current IPv4 address
- VPN IP: The IP used when connected to the SalesPad VPN
- Always On Top: Checking this box forces Environment Manager to always be in the foreground

### FileMenu
- File > Settings: A Settings page, the user can configure SQL server connections, default paths, and "Mode". Saved to ..\Files\Settings.json

![image](https://user-images.githubusercontent.com/38195799/179776467-5fc08072-f986-432a-987c-6c2d64b59148.png)

- Tools > Reset Database Version: A list of databases the user can run the sppResetDatabase procedure against
- Tools > Delete Build Installs: A list of installs for the different products, the user can select any/all and delete them (Not working for SmartBear/Kyle modes)
- Tools > Database Log: A log of database activity from Environment Manager
- Tools > Kill SalesPad: Kills open instances of SalesPad

