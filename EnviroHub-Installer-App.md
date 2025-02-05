>[!NOTE]
Currently the Envirohub Installer app is only available on Android. An iOS version will be released in a future update.

<p align="center">
<img src="https://github.com/user-attachments/assets/bfa6941a-28b3-4db6-a76e-8b85f2aabb61" width=40%>
</p>

The Envirohub Installer app allows a mobile device to connect to a CM02 via Bluetooth. This is intended for use by installers and maintenance technicians as the primary method to configure systems, update firmware and calibrate probes.

It is not intended as a means for end users to view monitored parameters. This should be done via the [Senteos online portal]().

The app can be found on the Google Play Store by searching for `EnviroHub Installer`. 

[Connect to a device]()\
[Device homescreen]()\
[State machines]()\
[Configurators]()\
[Card parameters]()\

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
6. Card parameters. Any parameter inputs & outputs from cards inserted into the CM02 are listed here. The 5 digit prefix number is the serial identifier required to create custom state machines.

<p align="center">
<img src="https://github.com/user-attachments/assets/16afa437-6793-48ee-9086-5c03d8a0f312" width=30%>
</p>

## State machines
A state machine is used to control any CM02 that updates system outputs based upon a system input. Systems that do not control outputs such as an EnviroHub Monitoring Unit do not require a state machine.

A state machine has a number of states in which outputs and variables are set to certain values, and conditions that trigger the transition between states.\
The standard configurators in the EnviroHub Installer app are a shortcut that avoids the need to create a state machine manually. If the system is not a standard setup, an existing state machine can be modified or a new state machine created. For advanced systems, multiple state machines can be created on a single device and will run in parrallel. Cases where this may be useful include if a single CM02 is controlling two systems simultaneously.

> [!WARNING]
> Care must be taken when creating state machines, states, rules & conditions to ensure that the logic will function as intended. The state machine setup process must be considered dumb as it will not verify for errors or conflicts in rules and conditions.

To modify or create a new state machine:
1. Select `State Machines`. This displays a list of all state machines currently running on the device. These state machines can be renamed using the pencil icon.
2. Select an existing state machine or select `Add state machine`. This displays a list of all states within that state machine. These state can be renamed using the pencil icon.
3. A state machine requires a minimum of two states. Select an existing state to modify it or select `Add state`. This displays a summary of the state name and and state machine name, and options for `Rules` and `Conditions`. A rule sets an output whilst in that state and a condition triggers a transition to a different state when the condition is met.
4. To create a rule, select `Rules` then select `Add rule`.
   - Under `Output peripheral serial`, enter the 5 digit reference number for the output to be set. This can be found on the device homepage as the prefix to each parameter e.g. 00263.
   - Rule type can be set to `Set`, `Map`, `PID` and `Limit`
      -`Set` will set the output to a value.
      -`Map` will apply linear interpolation from an input to an output within specified ranges.
      -`PID` will apply PID control to the output based upon an input and a target value.
      -`Limit` will limit the output to a minimum or maximum value.
   - Select `Submit` to create the rule.
5. To create a condition, select `Conditions` then select `Add condition`.
   - Under `Peripheral serial`, enter the 5 digit reference number for the output to be set. This can be found on the device homepage as the prefix to each parameter e.g. 00263.
   - Set the `Operator` and `Setpoint`.
   - Set the state to transition to if the condition is `True`.
   - If the condition is to be an AND or OR statement, select this option.
   - Select `Submit`.
6. If the condition is to be an AND or OR statement, create another condition. The AND / OR previously selected will apply to this subsequent condition.
7. Add further rules and conditions as required. The state machine is now complete and active.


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

## Firmware updates
Regular updates are released to the hardware and firmware of the CM02 and the software of the Senteos portal.

The process to update firmware on the CM02 must be initiated by the user and is found below. Please contact Atlantic Pumps with enquiries regarding hardware upgrades. The Senteos portal will update automatically for all users.
>[!NOTE]
> The Updates Log can be found [here](https://github.com/user-attachments/assets/16edd02a-2861-406b-a998-ee2d5a0e459c)

The recommended method to update the firmware on the CM02 core board is via the Envirohub Installer app. This can be completed without opening the enclosure of the CM02.

For instances where this is not possible, such as the CM02 does not have a 4G card or working SIM card, firmware can also be updated via SD card.

To update the bootloaders as well as the firmware, an Atmel-ICE is required.

1. [Firmware update via the app](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#firmware-update-via-the-app)
2. [Firmware update via the SD card](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#firmware-update-via-sd-card)
3. [Firmware update via the Atmel-ICE](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#firmware-update-via-atmel-ice)

### Firmware update via the app
>[!NOTE]
> This method requires an Android device with Bluetooth.
1. Download and install the `Envirohub Installer` app from the Google PlayStore.
2. Open the app. It will ask for location permissions which are necessary to obtain Bluetooth permissions.  Location data is not tracked or recorded.
3. Check the CM02 to be updated has a 4G card inserted and wait until the CM02 has been powered up for at least 1 minute before continuing.
4. Select `Search`.  A list of CM02 devices within range should appear, labelled as `EHCM02-XXX` where `XXX` is the serial number of the CM02 device.
5. Select `Connect` and wait for up to 15 seconds for all peripheral data to appear on the screen.
6. Select the arrow to the right of `Firmware Version` and wait approximately 10 seconds for the `Latest firmware version` to display.
7. If the latest firmware version is newer than the current firmware version, an `Update` button will appear. 
>[!IMPORTANT]
> Do not press the `Update` button immediately. Wait at least 10 seconds after the `Update` button appears before selecting it.
8. Select `Update`. The app will not show any feedback, but the CM02 screen will display `Updating`.
9. Once the new firmware download is complete (approx 1 minute), the CM02 screen will display `Restart`.  Disconnect power from the CM02.
10. Remove all cards from the CM02 apart from the power supply and 4G cards, then power the device back up.
11. Check that the new firmware version is displaying on the CM02 screen and then switch off the device once more to reinsert the cards.
12. Reinsert all cards and switch on the device.  The update is now complete.

[diagram app screens][diagram firmware screen]