An admin user of the Senteos Online Portal has access rights to the management of the portal for their company. This user type is able to add, remove 
and manage companies, sites, devices and users. They can change some settings such as configuring button controls for pump dose rates and resetting cumulative flowrates to zero.

## Logging In as an admin
1. Go to https://senteosengine.com/
2. Enter your username and password.
3. Click the settings cog on the left to access the admin login page.
4. Enter the same username and password again. A page titled "_XYZ Company Administration_" should be displayed.

![Senteos logging in](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/Senteos/senteos1.JPG)

## Adding & removing companies, sites, users, devices & parameters

<details>
<summary markdown='span'> Adding & removing companies </summary>

### To add a company
1. After logging in to the admin side, click "Companies" on the left.  This will give you a list of existing companies.
2. Use the search functionality at the top of the page to check if the company you want is already on the system.
3. If necessary, add the company you want by clicking "Add Company" in the top right.

![Senteos adding company](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/Senteos/senteos2.JPG)
### To remove a company
1. After logging in to the admin side, click "Companies" on the left.  This will give you a list of existing companies.
2. Use the search functionality at the top of the page to find the company you wish to delete.
3. Click the company name you wish to delete, and then click "Delete" in the lower right.
</details>

<details>
<summary> Adding & removing sites </summary>

### To add a site
1. After logging in to the admin side, click "Sites" on the left.  This will give you a list of existing sites.
2. Use the search functionality at the top of the page to check if the site you want is already on the system.
3. If necessary, add the site you want by clicking "Add Site" in the top right.

![Senteos adding site](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/Senteos/senteos3.JPG)
### To remove a site
1. After logging in to the admin side, click "Sites" on the left.  This will give you a list of existing sites.
2. Use the search functionality at the top of the page to find the site you wish to delete.
3. Click the site name you wish to delete, and then click "Delete" in the lower right.
</details>

<details>
<summary> Adding & removing users </summary>

### To add a user
1. After logging in to the admin side, click "Users" on the left.  This will give you a list of existing users.
2. Use the search functionality at the top of the page to check if the user is already on the system.
3. If necessary, add the user by clicking "Add User" in the top right.
4. If the user needs to see devices on more than one site, tick the "Manager" box.
5. Untick all notifications except those the user wants.
### To remove a user
Once a user has been deleted, the email address associated with the account cannot be used again in the future.
By default, always remove the user from any sites they are assigned to, but leave the account active.
Only delete a user account if the email address will not be needed on an account in the future.
1. After logging in to the admin side, click "Users" on the left.  This will give you a list of existing users.
2. Use the search functionality at the top of the page to find the user you which to delete.
3. Click the user you wish to delete, and then click "Delete" in the lower right.
</details>


<details>
<summary> Adding & removing devices </summary>

### To add a device
1. After logging in to the admin side, click "Devices" on the left.  This will give you a list of existing devices.
2. Use the search functionality at the top of the page to check if the site is already on the system, e.g. envirohub1000
3. If necessary, add the CM01/CM02 you want by clicking "Add Device" in the top right.
4. "System Name" is the EnviroHub ID, which is "envirohub" followed by the number, e.g. envirohub1000
5. "Time zone" should be set to a city in the time zone e.g. "London", not "GMT +/-X"
6. Latitude & longitude should be set to the intended location of the device.
7. If you wish to hide data outside of a set date range, fill in the "Observe from" and "Observe to" fields.
### To remove a device
1. After logging in to the admin side, click "Devices" on the left.  This will give you a list of existing devices.
2. Use the search functionality at the top of the page to find the device you wish to delete.
3. Click the device name you wish to delete, and then click "Delete" in the lower right.
</details>

<details>
<summary> Adding & removing parameters (CM02 only) </summary>

### To add a parameter
1. After logging in to the admin side, click "Parameters" on the left.  This will give you a list of existing parameters.
2. Select "Add Device" in the top right, this will open a form.
3. Under "Template" select the relevant parameter e.g. pH. If the parameter you want is not available, use "Misc. Analogue Input".
4. For "Device", select the EnviroHub device ID e.g. envirohub1000
5. For "Identifier", type in the serial number of the parameter, which can be obtained from the EnviroHub Installer app.
### To remove a parameter
1. After logging in to the admin side, click "Parameters" on the left.  This will give you a list of existing parameters.
2. Use the search functionality at the top of the page to find the parameter you wish to delete.
3. Click the parameter you wish to delete, and then click "Delete" in the lower right.
</details>

### [How to change dose rate](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-Admin-%E2%80%90-Dose-Rate-Changes)
### [How to zero flow totales](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-Admin-%E2%80%90-Zeroing-Flow-Totals)
# Assigning users to sites
New User needs to login before they can see reporting
***
