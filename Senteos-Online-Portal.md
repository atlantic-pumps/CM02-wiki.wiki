> [!TIP]
> **For Administrator guidance please click [here](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Online-Portal-%E2%80%90-Admin)**

> [!NOTE]
> **For info on latest update releases to Senteos please click [here](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Updates-Log)**

## Overview
![Senteos_device_1_med](https://github.com/user-attachments/assets/1eeaf94a-e446-4566-9547-ffa8adab97d6)


The Senteos Engine is a web portal for viewing parameters monitored by EnviroHub CM01 and CM02 devices. Information is displayed graphically for users to view with data from multiple systems and sites accessible in one place. Historical data is recorded and can be viewed for environmental compliance.

New to CM02, the portal also allows the remote actuation of systems components such as pumps and valves which can be controlled with customisable buttons.

## How to log in
1. Go to https://senteosengine.com/
2. Enter your username and password.
If you are having trouble logging in, please see the [troubleshooting guide](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting).

<p align="center">
<img src="https://github.com/user-attachments/assets/071de42b-199f-490a-9367-9a67338916fe" width=50%>
</p>
<br>

***

# How to use the portal
## Dashboard display
The dashboard is the homepage of the Senteos portal. All devices that a user is authorised to view are listed here alongside a summary of their status, the site they are assigned to and live, water quality parameters. Select a device to view all data associated with it.

![Senteos_homepage_labelled_med](https://github.com/user-attachments/assets/3882e7bc-9095-4d01-9244-0f39a2702f54)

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

## Device display
The device page displays all data related to a specific device. Each parameter monitored by the device is displayed as data values or a graph over a user-selected time period, along with any target values or limits set by the admin user. Live and historical data can be reviewed and exported for download.

* Targets and limits are plotted as dashed lines on graphs: blue represents the target, yellow represents a soft limit and red represents a hard limit. Notifications will be triggered when the parameter exceeds the bounds of these limits.
* The data shown alongside each graph such as lamps and maximum/minimums can be modified by the admin user in the settings for that parameter in the admin portal.
* The time period for which data is displayed can be modified by selecting the shortcuts for `Last Week`, `Last Month` or `Last Year`, or by selecting dates in the calendar view. To select a viewing period of one day, select the same date twice.
* Use the `Export Report` and `Export CSV` button to export data for download. The date range of the data exported will match that currently set for the displayed data.
* The device status indicates whether the device is online. An online device will upload data to the portal every 60 seconds. Any device that has not reported data for over 5 minutes is marked as offline.
* Any actions that have been configured for the device will display in the top header as buttons to send commands to the device. If a user does not have authorisation for the action, the button will be greyed out.

![Senteos_devicepage_labelled_med](https://github.com/user-attachments/assets/799c8f5f-f14d-4fd2-8432-475e28de9516)

|Label|Feature||Label|Feature|
|:---:|---|---|:---:|---|
|1.|Device name||7.|Action buttons|
|2.|System name||8.|Device location|
|3.|Site name||9.|Device data|
|4.|Export report||10.|Parameter data|
|5.|Export csv||11.|Modify date range|
|6.|Device status||12.|Customise parameter data view|

## Site page
The sites page is found via the `Sites` tab in the left sidebar. Selecting a site from the list will display all data from that site on a single page. This allows a simple and quick overview of all monitoring points on the site, with data from multiple devices collected together by parameter.

![Senteos_sitepage_labelled_med](https://github.com/user-attachments/assets/73c2a05d-6d43-4474-874f-89f6728677fc)

|Label|Feature|
|:---:|---|
|1.|Site name|
|2.|Site location|
|3.|Site data|
|4.|Parameter data|
|5.|Modify date range|
|6.|Customise parameter view|