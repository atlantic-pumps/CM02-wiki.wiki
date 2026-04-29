<p align="center">
<img src="https://github.com/user-attachments/assets/bfa6941a-28b3-4db6-a76e-8b85f2aabb61" width=40%>
</p>

The EnviroHub Installer app allows a mobile device to connect to a CM02 via Bluetooth. This is intended for use by installers and maintenance technicians as the primary method to configure systems, update firmware and calibrate probes. It is not intended as a means for end users to view monitored parameters. This should be done via the [Senteos online portal](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Online-Portal).

The app can be found on the [Google Play Store](https://play.google.com/store/apps/details?id=com.atlanticpumps.envirohubinstaller&hl=en) or [iOS App Store](https://apps.apple.com/gb/app/envirohub-installer/id6749448630) by searching for `EnviroHub Installer`. 

1. [Connect to a device](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#connect-to-a-device)
2. [Device homescreen](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#device-homescreen)
3. [State machines](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#state-machines)
4. [Configurators](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#configurators)
5. [Card parameters](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#card-parameters)
6. [Firmware updates](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#firmware-updates)
7. [Update pH setpoint](Confirm the new condition matches the previous pH setpoint condition. Then delete the previous condition.)

## Connect to a device
The CM02 must be switched on.
1. Connect power to the CM02. Open the EnviroHub CM02 Installer app and switch on bluetooth.\
Location permissions may be requested which are necessary to obtain Bluetooth permissions.  Location data is not tracked or recorded.
2. Select `Search`. A list of nearby CM02 devices will be displayed, labelled as `EHCM02-XXX` where `XXX` is the serial number of the CM02 device.
3. Select `Connect` and wait for up to 15 seconds for all peripheral data to appear on the screen.

<br>
<p align="center">
<img src="https://github.com/user-attachments/assets/99b74d64-230a-401e-9fcd-93b4ec587659" width=60%>
</p>

Restart the app to connect to a new device.

## Device homescreen
The device homescreen is displayed once the app is connected to a specific CM02 device.

<p align="center">
<img src="https://github.com/user-attachments/assets/16afa437-6793-48ee-9086-5c03d8a0f312" width=30%>
</p>

|Label|Field|Description|
|:---:|:---:|---|
|1.|`Device name`||
|2.|`Firmware Version`|The current firmware version installed on the CM02 is shown. Select this to search for available updates.|
|3.|`State machines`|Setup up custom control rules.|
|4.|`Configurators`|Configure the CM02 to a standard setup.|
|5.|`LTE APN`|Update the device Access Point Name (APN) if the SIM card is changed.|
|6.|Card parameters|Any parameter inputs & outputs from cards inserted into the CM02 are listed here. The 5 digit prefix number is the serial identifier required to create custom state machines.|

## State machines
A state machine is used to control any CM02 that updates system outputs based upon a system input. Systems that do not control outputs do not require a state machine.

A state machine has a number of states in which outputs and variables are set to certain values, and conditions that trigger the transition between states.\
The standard configurators in the EnviroHub Installer app are a shortcut that avoids the need to create a state machine manually. If the system is not a standard setup, an existing state machine can be modified or a new state machine created. For advanced systems, multiple state machines can be created on a single device and will run in parrallel. Cases where this may be useful include if a single CM02 is controlling two systems simultaneously.

> [!WARNING]
> Care must be taken when creating state machines, states, rules & conditions to ensure that the logic will function as intended. The state machine setup process will not verify for errors or conflicts in rules and conditions.

To modify or create a new state machine:
1. Select `State Machines`. This displays a list of all state machines currently running on the device. These state machines can be renamed using the pencil icon.
2. Select an existing state machine or select `Add state machine`. This displays a list of all states within that state machine. These state can be renamed using the pencil icon.
3. A state machine requires a minimum of two states. Select an existing state to modify it or select `Add state`. This displays a summary of the state name and and state machine name, and options for `Rules` and `Conditions`. A rule sets an output whilst in that state and a condition triggers a transition to a different state when the condition is met.

<p align="center">
<img src="https://github.com/user-attachments/assets/e161069a-5012-4fed-a460-1686b3f58ec9" width=80%>
</p>

4. To create a rule, select `Rules` then select `Add rule`.
   - Under `Output peripheral serial`, enter the 5 digit reference number for the output to be set. This can be found on the device homepage as the prefix to each parameter e.g. 00263.
   - Rule type can be set to `Set`, `Map`, `PID` and `Limit`
      - `Set` will set the output to a value.
      - `Map` will apply linear interpolation from an input to an output within specified ranges.
      - `PID` will apply PID control to the output based upon an input and a target value.
      - `Limit` will limit the output to a minimum or maximum value.
   - Select `Submit` to create the rule.

<p align="center">
<img src="https://github.com/user-attachments/assets/0d85ea3d-b262-44bb-8d03-a1cdb14436ab" width=90%>
</p>

5. To create a condition, select `Conditions` then select `Add condition`.
   - Under `Peripheral serial`, enter the 5 digit reference number for the input to be compared against the condition. This can be found on the device homepage as the prefix to each parameter e.g. 00263. If the input is to be time elapsed, enter 0.
   - Set the `Operator` and `Setpoint`.
   - Set the state to transition to if the condition is `True`.
   - If the condition is to be an AND or OR statement, select this option.
   - Select `Submit`.

<p align="center">
<img src="https://github.com/user-attachments/assets/2f56c091-a04c-4188-8fc9-42b6ac693fe3" width=50%>
</p>

6. If the condition is to be an AND or OR statement, create another condition. The AND / OR previously selected will apply to this subsequent condition.
7. Add further rules and conditions as required. The state machine is now complete and active.


## Configurators
Configurators are used to configure the CM02 device to a preset system type such as an EnviroHub HL150 or TU02.
This will create state machine setup.

> [!NOTE]
> Standard configurations can also be applied via USB where configuration via the app is not possible. See the instructions on [configuration via USB](https://github.com/atlantic-pumps/CM02-wiki/wiki/Configuration-via-USB).

All the required cards for a system type must be inserted into the CM02 before the device can be configured.
1. Select `Configurators`.
2. A list of available system types will be displayed. Select `Apply`.

The CM02 will check that all the required cards are inserted. If all cards are confirmed present, all existing rules and states will be reset and the system configured to this new system type. A confirmation message will be displayed. If not all required cards are found, the configuration will cancel and return to the device homepage.

<p align="center">
<img src="https://github.com/user-attachments/assets/3af39221-2e79-41e1-9a66-390625f4779e" width=50%>
</p>

## Card parameters
All parameter inputs & outputs from cards inserted into the CM02 are on the device homepage. This replicates the information displayed on the core board screen. The displayed name for the parameters can be edited via the pencil icon.

If a pH sensor is connected, the calibration process can be started by selecting `Calibrate`. Refer to the [calibration instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1'#ph-calibration) for more information.

## Firmware updates
Regular updates are released to the firmware of the CM02. The current firmware version can be found on the device homepage of the EnviroHub Installer app or on the screen of the CM02 core board. The recommended method to update the firmware on a CM02 core board is via the EnviroHub Installer app. This can be completed without opening the enclosure of the CM02.

For instances where this is not possible, such as the CM02 does not have a 4G card or working SIM card, firmware can also be updated via SD card, or via an Atmel-ICE to update the bootloaders as well as the firmware. Instructions can be found on this page on [alternative firmware update methods](https://github.com/atlantic-pumps/CM02-wiki/wiki/Firmware-updates-via-SD-card-&-Atmel%E2%80%90ICE).

### Update via the app
>[!NOTE]
> This method requires an Android device with Bluetooth and a 4G module installed in the CM02.
1. Connect power to the CM02 and wait at least 1 minute before continuing.
2. Select `Search`.  A list of CM02 devices within range should appear, labelled as `EHCM02-XXX` where `XXX` is the serial number of the CM02 device.
3. Select `Connect` and wait for up to 15 seconds for all peripheral data to appear on the screen.
4. Select `Firmware Version`.
6. Select the arrow to the right of `Firmware Version` and wait up to 10 seconds for the `Latest firmware version` to display.
7. If the latest firmware version is newer than the current firmware version, an `Update` button will appear. 
>[!IMPORTANT]
> Do not press the `Update` button immediately. Wait at least 10 seconds after the `Update` button appears before selecting it.
8. Select `Update`. The app will not show any feedback, but the CM02 core board screen will display `Updating`.
9. The download should be complete after approximately 1 minute. The CM02 screen will restart.
The update is now complete.

<p align="center">
<img src="https://github.com/user-attachments/assets/1d0a87dc-1dcf-4909-99b1-206ccb226a95" width=30%>
</p>

### Update pH setpoint
These instructions assume a standard TU02 configuration has been applied.

The pH limits are set in the `Sparger` state machine.

* The pH level condition in the `On` state determines when sparging turns off. This pH value is the desired pH.
* The pH level condition in the `Off` state determines when sparging turns on. This is typically set pH0.5 higher than the desired pH value to prevent sparging rapidly switching on/off.

1. Connect to the CM02 via the app.
2. Go to `State Machines` > `Sparger` > `On` > `Conditions`
3. `Condition 000010` is the desired pH setpoint. Note the values for `Peripheral Serial`, `Setpoint` and `go to State __`. (The `Peripheral serial` will differ from the value shown in the images.)
4. Select `Add Condition`.
5. Input the desired pH level `setpoint`.
6. Input the `Peripheral Serial` and `go to State` values as noted previously and select `Submit`.
7. Confirm the new condition matches the previous pH setpoint condition, with the setpoint value changed. Then delete the previous condition.

<p align="center">
<img src="" width=45%>
<img width=5%>
<img src="" width=35%>
</p>

8. Next, go to `State Machines` > `Sparger` > `Off` > `Conditions`
9. `Condition 000007` is pH at which sparging starts. Follow the same method as before by creating a new condition with values for `Peripheral Serial`, and `go to State` to match the existing `Condition 00007`. The `Setpoint` value should be set pH0.5 higher than the pH setpoint updated in the previous step.
10. 7. Confirm the new condition matches the previous pH setpoint condition, with the setpoint value changed. Then delete the previous condition.

The pH setpoint is now updated.