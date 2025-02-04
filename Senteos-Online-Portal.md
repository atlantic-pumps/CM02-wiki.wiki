> [!TIP]
> For admin information please click [here](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Online-Portal-%E2%80%90-Admin)
## Overview
![Senteos_device_1_med](https://github.com/user-attachments/assets/1eeaf94a-e446-4566-9547-ffa8adab97d6)

The Senteos Engine is a web portal for viewing parameters monitored by EnviroHub CM01 and CM02 devices. Information is displayed graphically for users to view and data from multiple systems and sites is accessible in one place. Historical data is recorded and can be viewed for environmental compliance.

New to CM02, the portal also allows the remote actuation of systems components such as pumps and valves which can be controlled with customisable buttons.

## User types
| Stakeholders | Description | Assigned to |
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

<br>
<img width=50% src="https://github.com/user-attachments/assets/eada4759-aebc-4484-b155-8571ed653b1d">


## How to log in
1. Go to https://senteosengine.com/
2. Enter your username and password.

If you are having trouble logging in, please contact your company's system administrator or Atlantic Pumps.

# How to use the portal
## Dashboard display
The dashboard is the homepage of the Senteos portal. All devices that a user is authorised to view are listed here alongside a summary of their status, the site they are assigned to and live, water quality parameters. Select a device to view all data associated with it.

![Senteos_homepage_labelled_med](https://github.com/user-attachments/assets/04b49a53-7bd7-40cc-97f5-80baf71a27d0)

|Label|Feature||Label|Feature|
|:---:|---|---|:---:|---|
|1.|Dashboard tab||9.|Search bar|
|2.|Sites tab||10.|Device status|
|3.|Devices tab||11.|Device name|
|4.|Admin portal||12.|System name|
|5.|User profile settings||13.|Site name|
|6.|Devices summary||14.|Live flow parameters|
|7.|Device locations||15.|Customise list view|
|8.|Device list||||


Sidebar\
1. Dashboard homepage. A summary with a list of all devices
2. Sites. List of all sites
3. Devices. List of all devices
4. Admin portal. 
5. User profile settings. Update username, phone number and password.

Dashboard\
1. 
2. 
3. 
4. 
5.  - online/offline. A device is considered offline if data has not been received for over 5 minutes.
6. 
7. Device site name
8. 
9. 

The device page displays each parameter monitored by that device such as pH, dissolved oxygen or total flow.

The time period for which data is displayed can be selected using the shortcuts for `Last Week`, `Last Month` or `Last Year` or specified via the calendar view. To select a one day view, select the same date twice.

For a parameter with a set target and limits, these are shown on the graph. The blue line is the target, the yellow line is the soft limit and the red line is the hard limit. Notifications will be triggered when the parameter exceeds the bounds of these limits.

Each parameter view can be formatted in the admin portal to modify the data that is shown such as lamps, maximum/minimum and graphs.

Use the `Export Report` and `Export CSV` button to export data from the device. The date range of the data exported will match that currently shown in on the device page.
[Labelled view of device page]

Device page\
1. Device name
2. System name
3. Site name
4. Export report
5. Export csv
6. Device status - online / offline
7. Device location
8. Device data
9. Parameter data. Hard limits are shown in red, soft limits are shown in yellow. The target value is shown in blue.
10. Modify date range displayed
11. Customise parameter data view


### Site page
The `Sites` tab in the sidebar allows a site to be selected to view all data from a site on a single page. This allows a simple overview of water quality at all monitoring points on the site.

Data is displayed similarly to the device page. Data from multiple devices is collected together by parameter.

Site page\
1. Site name
2. Site location
3. Site data
4. Parameter data. 
10. Modify date range displayed
11. Customise parameter data view
### 

## Site display
[Labelled view of site]
###

[Open a site]
[What is displayed]
[What the user can do]
[Customisation]