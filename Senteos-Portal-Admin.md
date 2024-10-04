## Senteos Overview
The Senteos Engine is a web portal for viewing parameters monitored by EnviroHub CM01 and CM02 devices.  It puts this information into a graphical format for users to view.
## Senteos Fundamental Aspects
* Companies - For example "Tarmac".
* Sites - For example "Tunstead", which are assigned to a company.
* Users - Either managers (who can see several sites), or non-managers (who can see just the one site they are assigned to).
* Devices - Monitors such as CM01 and CM02s.  These are each assigned to sites.
* Parameters - Measured variables such as pH.  These are each assigned to devices.
* Actions - Configurable switches and inputs e.g. to change dose rates (CM02 only).  These are each assigned to devices.

![Senteos diagram](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/Senteos/senteos.jpg)
## Logging In
1. Go to https://senteosengine.com/
2. Enter your username and password.
3. Click the settings cog on the left, this will take you to another login page (for the admin side).
4. Enter the same username and password again, this should then display a page titled "XYZ Company Administration".

![Senteos logging in](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/Senteos/senteos1.JPG)
## Adding Companies
1. After logging in to the admin side, click "Companies" on the left.  This will give you a list of existing companies.
2. Use the search functionality at the top of the page to check if the company you want is already on the system.
3. If necessary, add the company you want by clicking "Add Company" in the top right.

![Senteos adding company](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/Senteos/senteos2.JPG)
## Removing Companies
1. After logging in to the admin side, click "Companies" on the left.  This will give you a list of existing companies.
2. Use the search functionality at the top of the page to find the company you wish to delete.
3. Click the company name you wish to delete, and then click "Delete" in the lower right.
## Adding Sites
1. After logging in to the admin side, click "Sites" on the left.  This will give you a list of existing sites.
2. Use the search functionality at the top of the page to check if the site you want is already on the system.
3. If necessary, add the site you want by clicking "Add Site" in the top right.

![Senteos adding site](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/Senteos/senteos3.JPG)
## Removing Sites
1. After logging in to the admin side, click "Sites" on the left.  This will give you a list of existing sites.
2. Use the search functionality at the top of the page to find the site you wish to delete.
3. Click the site name you wish to delete, and then click "Delete" in the lower right.
## Adding Devices (CM01 or CM02s)
1. After logging in to the admin side, click "Devices" on the left.  This will give you a list of existing devices.
2. Use the search functionality at the top of the page to check if the site is already on the system, e.g. envirohub1000
3. If necessary, add the CM01/CM02 you want by clicking "Add Device" in the top right.
4. "System Name" is the EnviroHub ID, which is "envirohub" followed by the number, e.g. envirohub1000
5. "Time zone" should be set to a city in the time zone e.g. "London", not "GMT +/-X"
6. Latitude & longitude should be set to the intended location of the device.
7. If you wish to hide data outside of a set date range, fill in the "Observe from" and "Observe to" fields.
## Removing Devices
1. After logging in to the admin side, click "Devices" on the left.  This will give you a list of existing devices.
2. Use the search functionality at the top of the page to find the device you wish to delete.
3. Click the device name you wish to delete, and then click "Delete" in the lower right.
## Adding Parameters (CM02)
1. After logging in to the admin side, click "Parameters" on the left.  This will give you a list of existing parameters.
2. Select "Add Device" in the top right, this will open a form.
3. Under "Template" select the relevant parameter e.g. pH. If the parameter you want is not available, use "Misc. Analogue Input".
4. For "Device", select the EnviroHub device ID e.g. envirohub1000
5. For "Identifier", type in the serial number of the parameter, which can be obtained from the EnviroHub Installer app.
## Removing Parameters
1. After logging in to the admin side, click "Parameters" on the left.  This will give you a list of existing parameters.
2. Use the search functionality at the top of the page to find the parameter you wish to delete.
3. Click the parameter you wish to delete, and then click "Delete" in the lower right.
## Adding Actions (CM02)
"Actions" are switches or user inputs which can be used to send information to CM02 units.
1. After logging in to the admin side, click "Actions" on the left.  This will give you a list of existing actions.
2. Select "Add Action" in the top right.
3. Select the EnviroHub number in the "Device" field, e.g. envirohub500
### Flow totaliser zeroing
With 4G cards purchased after 3rd October 2024, and firmware version 2.4 or greater on the core board, flow totals can be zeroed.
4. Type "Flow zero" or simmilar in the "Name" field.
5. In the "Parameter serial" field type "TRS" followed by the flow total parameter serial number (found in the app), e.g. "TRS123" for flow total with serial number 123 (00123).
6. For "Type" select "Digital".
7. For "Input type" select "Boolean".
8. Leave "Units" blank.
9. In "Authorised users" select the users who are permitted to zero the flow total.
10. Click "Save".
## Adding Users
1. After logging in to the admin side, click "Users" on the left.  This will give you a list of existing users.
2. Use the search functionality at the top of the page to check if the user is already on the system.
3. If necessary, add the user by clicking "Add User" in the top right.
4. If the user needs to see devices on more than one site, tick the "Manager" box.
5. Untick all notifications except those the user wants.
## Removing Users
Once a user has been deleted, the email address associated with the account cannot be used again in the future.
By default, always remove the user from any sites they are assigned to, but leave the account active.
Only delete a user account if the email address will not be needed on an account in the future.
1. After logging in to the admin side, click "Users" on the left.  This will give you a list of existing users.
2. Use the search functionality at the top of the page to find the user you which to delete.
3. Click the user you wish to delete, and then click "Delete" in the lower right.