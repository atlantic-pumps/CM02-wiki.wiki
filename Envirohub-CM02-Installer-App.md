>[!NOTE]
Currently the Envirohub CM02 Installer app is only available on Android. An iOS version will be released in a future update.

<p align="center">
<img src="https://github.com/user-attachments/assets/f9c92c82-e346-4408-989e-08882bcfbe5c" width=40%>
</p>

The Envirohub CM02 Installer app allows a mobile device to connect to the CM02 via Bluetooth. This is intended for use by installers and maintenance technicians to update firmware and view the live status of inputs and outputs.

It is not intended as a means for end users to view monitored parameters. This should be done via the [Senteos online portal]().

The app can be found on the Google Play Store by searching for `Envirohub Installer`. 



## Connect to a device
The CM02 must be switched on.
1. Connect power to the CM02. Open the EnviroHub CM02 Installer app and switch on bluetooth.
2. Select `Search`.
3. A list of nearby devices will be displayed. Select `Connect` next to the appropriate device.

<p align="center">
<img src="https://github.com/user-attachments/assets/99b74d64-230a-401e-9fcd-93b4ec587659" width=50%>
</p>

## Device homescreen
The device homescreen is displayed once the app is connected to a specific CM02 device. The device name is displayed at the top of the screen with the following options & fields below:
* `Firmware Version` The current firmware version installed on the CM02 is shown. Select this to search for available updates.
* `State machines` [....]
* `Configurators` Select this to configure the CM02 to a standard setup. Refer to...
* `LTE APN` 
* Card parameters. Any parameter inputs & outputs from cards inserted into the CM02 are listed here. 

## Configurators
Configurators are used to configure the CM02 device to a specific, preset system type such as an EnviroHub HL150 or TU02. 

## Card parameters
All parameter inputs & outputs from cards inserted into the CM02 are listed here. This replicates the information displayed on the core board screen. The displayed name for the parameters can be edited via the pencil icon.

If a pH sensor is connected, the calibration process can be started by selecting `Calibrate`.
* Homescreen. Device name. Firmware version. Supply voltage. LTE signal category. Time. 
* Configurators. All shown. Will check for cards required. If all found, wipes all setup data and creates new setup. If not found, reports error (app does nto yet.)
* Firmware update
* check updated newest version.
* how to disconnect.