## Senteos Overview
The Senteos Engine is a web portal for viewing parameters monitored by EnviroHub CM01 and CM02 devices. Information is displayed graphically for users to view and data from multiple systems and sites is accessible in one place. Historical data is recorded and can be viewed for environmental compliance.

New to CM02, the portal also allows the remote actuation of systems components such as pumps and valves which can be controlled with customisable buttons.

[Logo senteos]
[Images of senteos]

## Senteos Fundamental Aspects
| Stakeholders | Description | Assigned to |
| --- | --- | --- |
| Companies | E.g Tarmac | NA |
| Sites | E.g. Tarmac Tunstead | Assigned to a company |
| Users (manager) | Can view data from several sites | Assigned to several sites |
| Users (standard) | Can view data from a single site | Assigned to a single site | 
| Devices | PLC monitors such as CM01 and CM02 | Assigned to a site |
| Parameters | Measured variables such as pH | Assigned to a device |
| Actions (CM02 only) | Configurable switches and inputs e.g. to change dose rates | Assigned to a device |

![Senteos diagram](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/Senteos/senteos.jpg)
[Contents & numbered list. Section splits]

## Logging In
1. Go to https://senteosengine.com/
2. Enter your username and password.

To log in as an admin:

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

New User needs to login before they can see reporting