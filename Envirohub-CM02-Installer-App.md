>[!NOTE]
Currently the Envirohub Installer app is only available on Android. An iOS version will be released in a future update.

<p align="center">
<img src="https://github.com/user-attachments/assets/bfa6941a-28b3-4db6-a76e-8b85f2aabb61" width=40%>
</p>

The Envirohub Installer app allows a mobile device to connect to a CM02 via Bluetooth. This is intended for use by installers and maintenance technicians to update firmware, calibrate probes and view the live status of inputs and outputs.

It is not intended as a means for end users to view monitored parameters. This should be done via the [Senteos online portal]().

The app can be found on the Google Play Store by searching for `EnviroHub Installer`. 



## Connect to a device
The CM02 must be switched on.
1. Connect power to the CM02. Open the EnviroHub CM02 Installer app and switch on bluetooth.
2. Select `Search`.
3. A list of nearby devices will be displayed. Select `Connect` next to the appropriate device.

<p align="center">
<img src="https://github.com/user-attachments/assets/99b74d64-230a-401e-9fcd-93b4ec587659" width=50%>
</p>

## Device homescreen
The device homescreen is displayed once the app is connected to a specific CM02 device.

1. `Device name`
2. `Firmware Version` The current firmware version installed on the CM02 is shown. Select this to search for available updates.
3. `State machines` [....]
4. `Configurators` Select this to configure the CM02 to a standard setup. Refer to...
5. `LTE APN` 
6. Card parameters. Any parameter inputs & outputs from cards inserted into the CM02 are listed here. 

<p align="center">
<img src="https://github.com/user-attachments/assets/16afa437-6793-48ee-9086-5c03d8a0f312" width=30%>
</p>

## Configurators
Configurators are used to configure the CM02 device to a preset system type such as an EnviroHub HL150 or TU02.

> [!NOTE]
> All the required cards for a system type must be inserted into the CM02 before the device can be configured.

1. Select `Configurators`.
2. A list of available system types will be displayed. Select `Apply`.

The CM02 will check that all the required cards are inserted. Once all cards are confirmed present, all existing rules and states will be reset and the system configured to this new system type. A confirmation message will be displayed. If not all required cards are found, the configuration will cancel and return to the device homescreen

## Card parameters
All parameter inputs & outputs from cards inserted into the CM02 are listed here. This replicates the information displayed on the core board screen. The displayed name for the parameters can be edited via the pencil icon.

If a pH sensor is connected, the calibration process can be started by selecting `Calibrate`.
* Homescreen. Device name. Firmware version. Supply voltage. LTE signal category. Time. 
* Configurators. All shown. Will check for cards required. If all found, wipes all setup data and creates new setup. If not found, reports error (app does nto yet.)
* Firmware update
* check updated newest version.
* how to disconnect.