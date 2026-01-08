Setting up, assigning and removing entities on the Senteos Portal. All entities can be edited after they have been setup.

[Setup & remove **companies**](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities#setup--remove-companies)

[Setup & remove **sites**](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities#setup--remove-sites)

[Setup & remove **users**](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities#setup-and-remove-users)

[Setup & remove **devices**](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities#setup--remove-devices)

[Setup & remove **parameters**](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities#setup--remove-parameters)

***

# Setup & remove companies
### To add a company
1. After logging in to the admin portal, select `Companies` on the left. This will show a list of existing companies.
2. Use the search bar at the top of the page to check if the company is already on the system.
3. If necessary, add the new company by selecting `+ Add Company`. This will open a form.
4. Enter the company details and select `Save`.


<p align="center">
  <img width=30% src="https://github.com/user-attachments/assets/2f846242-cc2b-4551-9533-e9eadaa86cc5">
</p>

### To remove a company
1. After logging in to the admin portal, select `Companies` on the left.  This will show a list of existing companies.
2. Use the search bar at the top of the page to find the company to be deleted.
3. Select the company name and then select `Delete` in the lower right.

***

# Setup & remove sites
### To add a site
1. After logging in to the admin portal, select `Sites` on the left.  This will show a list of existing sites.
2. Use the search bar at the top of the page to check if the site is already on the system.
3. If necessary, add the new site by selecting `Add Site` in the top right. This will open a form.
4. Assign the site to a `Company` and enter the `Site name`.
5. Select `Operatives` and `Managers` from the dropdown lists.
> [!NOTE]
> A user (operative or manager) cannot be assigned to a site until they have logged in for the first time.
6. Select `Save` when complete.

<p align="center">
  <img width=30% src="https://github.com/user-attachments/assets/141d367e-dcb2-44da-9f54-ade16da246d1">
</p>

### To remove a site
1. After logging in to the admin portal, select `Sites` on the left.  This will show a list of existing sites.
2. Use the search bar at the top of the page to find the site to be deleted.
3. Select the site name and then select `Delete` in the lower right.

***

# Setup and remove users
### To add a user
1. After logging in to the admin portal, select `Users` on the left.  This will show a list of existing users.
2. Use the search bar at the top of the page to check if the user is already on the system.
3. If necessary, add the user by selecting `Add User` in the top right. This will open a form.
4. Enter the user details.
4. If the user needs to see devices on more than one site, tick the `Manager` box.
5. Untick all notifications except those that the user should receive.

<p align="center">
  <img width=30% src="https://github.com/user-attachments/assets/fb0a6bce-9d7b-45c4-bcb7-3aaef4b3a0ad">
</p>

> [!NOTE]
> A user must login before they can be assigned to a site. When a user first logs in, the portal will be blank until they have been assigned to a site.\
> Users are assigned to sites in the `Add Site` / `Modify Site` pages not the `Add User` / `Modify User` pages
### To remove a user
> [!WARNING]
> Once a user has been deleted, the email address associated with the account cannot be used again in future.\
> It is recommended remove the user from any sites they are assigned to but leave the account active. Only delete a user account if the email address will not be needed on any future account.
1. After logging in to the admin portal, select `Users` on the left.  This will show a list of existing users.
2. Use the search bar at the top of the page to find the user to be deleted.
3. Select the user name and then select `Delete` in the lower right.

***

# Setup & remove devices
### To add a device
1. After logging in to the admin portal, select `Devices` on the left.  This will show a list of existing devices.
2. Use the search bar at the top of the page to check if the device is already on the system e.g. `envirohub1000`
3. If necessary, add the new CM01/CM02 by selecting `Add Device` in the top right. This will open a form.

4. Under `General`: 
   - Enter the EnviroHub ID in `System name`. The format is `envirohub` followed by the ID number e.g `envirohub1000`
   - Enter an optional `Display name` to be displayed instead of the system name
   - Select the `Site`
   - `System overview documents` such as PFDs can be uploaded if available.

5. Under `Characteristics`:
   - Select the `Device type` as CM01 or CM02.
   - Enter optional, additional details for `Device code version`, `Device hardware version` and `Supply voltage` if available.

6. Under `Geoposition`:
   - Set the `Time zone`. This should be set to a city within the time zone, not `GMT +/- X`
   - `GPS automatic updates` can be enabled for a CM01. The CM02 does not have GPS so this must be unticked and the location manually inputted below.
   - Enter the device location. Either enter a What3Words phrase and select `Update coordinates` or enter the coordinates manually.

7. Under observation period:
   - If you wish to hide data outside of a set date range, input the desired date range in the `Observe from` and `Observe to` fields. Otherwise leave blank.

<p align="center">
  <img width=70% src="https://github.com/user-attachments/assets/066aeeed-ffd4-4a42-8497-84673e67678a">
</p>

### To remove a device
1. After logging in to the admin portal, select `Devices` on the left.  This will show a list of existing devices.
2. Use the search bar at the top of the page to find the device you to be deleted.
3. Select the device name and then select `Delete` in the lower right.

***

# Setup & remove parameters
> [!NOTE]
> This feature is only available for CM02.
### To add a parameter
1. After logging in to the admin portal, select `Parameters` on the left.  This will show a list of existing parameters.
2. Use the search bar at the top of the page to check if the parameter is already on the system.
3. If necessary, add the new parameter by selecting `Add Parameter` in the top right. This will open a form.
4. Under `Template`, select the relevant parameter. This will auto-populate the required fields. If the parameter required is not available, select `Misc. Analogue Input`.
5. In the first section, for any fields not already populated:
   - Enter a `Graph name` to be displayed as the graph title on the portal
   - Select the `Device` that this parameter will be assigned to e.g. `envirohub1000`.
   - Select the `Data source` of the parameter.
   - Enter the `Identifier`. This is the serial number of the parameter which can be obtained from the EnviroHub CM02 app.

The following sections are optional.

5. Under `Limits`:
   - Set the soft limits, hard limits and `Target` to be shown on the portal. Warnings will be triggered when the parameter exceeds these bounds.
6. Under `Y-axis modifiers`:
   - Add a y-axis offset and multiplier.
      - _To convert NTU to TSS_,  a multiplier is included so that values measured & uploaded in NTU are converted to mg/litre. 
      - _To convert distance to tank depth_, the offset is set to the distance when the tank is empty and the multiplier set to '-1'.
7. Under `Miscellaneous`:
   - Select `Show graph` to display the parameter on a graph.
   - Select `Step chart` to change the line graph to plot discrete values instead of interpolating.
   - Select `Show maximum`, `Show minimum` and `Show average` to display the maximum, minimum and average values over the time period displayed on the graph.
   - Select `Show lamp` to display a lamp icon that illuminates in different colours dependent upon set conditions such as when a value is exceeded.
8. If `Show lamp` has been selected, under `Lamp states`:
   - Select `Add another lamp state` and input the condition and colour that the lamp should show when that condition is met.

### To remove a parameter
#### For a parameter with recorded data
If a parameter has any recorded data associated with it, it should not be deleted. If deleted, the parameter will re-create itself a few minutes later. Instead, untick "show graph" in the parameter settings instead to hide the parameter from the user's portal display.
This will also disable alerts.

#### For a parameter with no recorded data
If a parameter has no data recorded, it can be deleted.
1. After logging in to the admin portal, select `Parameters` on the left.  This will show a list of existing parameters.
2. Use the search bar at the top of the page to find the parameter to be deleted.
3. Select the parameter name and then select `Delete` in the lower right.
This specific parameter will be deleted.