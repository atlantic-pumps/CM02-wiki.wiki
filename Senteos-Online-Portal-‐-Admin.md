An admin user of the Senteos Online Portal has access rights to the management of the portal for their company. This user type is able to add, remove 
and manage companies, sites, devices and users as well as modify other settings such as configuring action buttons.

## User types
The following user types are available within the Senteos portal:
<p align="center">
<img width=40% src="https://github.com/user-attachments/assets/eada4759-aebc-4484-b155-8571ed653b1d">
</p>

<br> <br>


| User type | Description | Assigned to |
| --- | --- | --- |
| Companies | E.g Tarmac | NA |
| Sites | E.g. Tarmac Tunstead | Assigned to a company |
| Users (manager) | Can view data from several sites | Assigned to several sites |
| Users (standard) | Can view data from a single site | Assigned to a single site | 
| Devices | PLC monitors such as CM01 and CM02 | Assigned to a site |
| Parameters | Measured variables such as pH | Assigned to a device |
| Actions (CM02 only) | Configurable switches and inputs e.g. to change dose rates | Assigned to a device |
||||
| Admin | System administrator for management of sites & users on the portal | Assigned to a company |

## Log in as an admin
1. Go to https://api.senteosengine.com/admin/login or select the `Settings` gear icon in the left sidebar of the Senteos Portal.
2. Enter your username and password. This is the same as your Senteos portal login.

A page titled `"XYZ Company" Administration` should be displayed.
> This admin login page can also be accessed from within the Senteos Portal via the `Settings` cog on the left side of the screen.

<p align="center">
  <img width=40% src="https://github.com/user-attachments/assets/801ac6a7-9de3-4c94-a174-8768053bb1cf">
</p>

[diagram settings gear]

***

# How to...
### [1. Setup & remove entities (companies, sites, users, devices & parameters)](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities)
### [2. Create an action to change dose rate](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-Admin-%E2%80%90-Dose-Rate-Changes)
### [3. Create an action to reset flow totals to zero](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-Admin-%E2%80%90-Zeroing-Flow-Totals)