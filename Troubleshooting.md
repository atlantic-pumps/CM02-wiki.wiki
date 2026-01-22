A list of common queries is provided below. If you are unable to find your issue in the list, please contact the provider of your EnviroHub equipment.

1. [CM02 & Hardware troubleshooting](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#cm02--hardware-troubleshooting)
2. [Senteos Portal troubleshooting](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#senteos)

***

# CM02 & Hardware Troubleshooting
> Updating firmware to the latest version on the core board and individual cards is recommended for troubleshooting.

|||
| :---: | --- |
|C1.|[CM02 will not switch on](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c1-cm02-will-not-switch-on)|
|C2.|[Cannot detect inputs / outputs](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c2-cannot-detect-inputs--outputs)|
|C3.|[Poor / no network connection](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c3-poor--no-network-connection)|
|C4.|[App cannot connect](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c4-app-cannot-connect)|
|C5.|[USB cannot connect](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c5-usb-cannot-connect-for-firmware-update)|
|C6.|[Core board screen](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c6-core-board-screen-doesnt-work)|
|C7.|[Sensor calibration](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c7-sensor-is-not-calibrated)|
|C8.|[Conductivity](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c8-conductivity-troubleshooting)|
|C9.|[Dissolved oxygen / Redox](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c9-dissolved-oxygen--redox-troubleshooting)|
|C10.|[Depth / Distance](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c10-depth--distance-troubleshooting)|
|C11.|[Flow](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c11-flow-troubleshooting)|
|C12.|[pH](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c12-ph-troubleshooting)|
|C13.|[ProMinent Pump](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c13-prominent-pump-troubleshooting)|
|C14.|[Total suspended solids (TSS)](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c14-total-suspended-solids-tss-troubleshooting)|
|C15.|[Turbidity](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#c15-turbidity-troubleshooting)|




### C1. CM02 will not switch on
* Is the power supply switched on?
* Is the power supply card installed correctly? The card should be orientated with the terminals directed towards the nearest edge of the enclosure. Refer to the [power supply card](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#available-inputs--outputs) page for the wiring instructions. 

### C2. Cannot detect inputs / outputs
* Is the CM02 switched on?
* Is the input / output wired correctly? Refer to the relevant [CM02 card pages](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#available-inputs--outputs) for wiring instructions.
* Is the card installed correctly? The card must be installed in the correct orientation with the terminals directed towards the nearest edge of the enclosure. Some cards must also be installed in specific card slots - refer to the relevant [CM02 card pages](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#available-inputs--outputs) for instructions.

### C3. Poor / no network connection 
* Is a 4G module card installed? This is required for a 4G connection.
* Is the 4G module card installed correctly? Check the installation instructions on the [4G module card page](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G:-'CM02%E2%80%904G%E2%80%90Module'). The card should be installed in card slot 12 or 15 on the core board with the USB port directed towards the nearest edge of the enclosure. Cables should not be routed across / near the antennas to avoid signal interference.\
On newer versions, the antennas may be glued to the top internal face of the enclosure instead of the 4G module.
* Is a SIM card installed in the 4G module card?
* Is the signal strength listed as `poor` in the EnviroHub Installer app? Connect the EnviroHub Installer app to the device. Signal strength is shown on the device homepage under parameters once the app is connected to a device. The antennas on the 4G module can be upgraded with compatible replacements for enhanced network connection.
* Is the network coverage poor? The CM02 can still upload data when the connection strength is listed as `poor` but the SIM card in the 4G module card can be exchanged for a different provider. The Access Point Name (APN) may need updating. This name is provided by the SIM card provider and can be inputted into the CM02 via the EnviroHub Installer app. To update the APN after installing a new SIM card, connect to the device, go the device homepage and under `LTE APN` enter the new APN.

### C4. App cannot connect
* Is bluetooth enabled on the mobile device?
* Is the CM02 switched on? See [CM02 will not switch on](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c1-cm02-will-not-switch-on)
* Are all cards and wires installed correctly in the CM02 core board? Remove the enclosure lid and check for causes of electrical shorts. A short may cause the CM02 to continually restart in an attempt to clear the fault and prevent a bluetooth connection from being established.

### C5. USB cannot connect for firmware update
* Is the CM02 switched on?
* Is the serial monitor set to the correct COM output? To identify the correct COM port on a Windows PC, open `Device Manager`. Under `View` select `Show hidden devices` and expand the `Ports (COM & LPT)` dropdown. Disconnect the USB cable from your PC then reconnect and identify the COM port that was disconnected.

### C6. Core board screen doesn't work
* Is the CM02 switched on? See [CM02 will not switch on](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c1-cm02-will-not-switch-on)
* Is the lid sensor obstructed? The core board includes a lid sensor that will switch off the screen when the enclosure lid is closed to save power. This is located between card slots 11 & 12. Check that no wires are obstructing this sensor and causing the screen to remain switched off when the lid is removed.

### C7. Sensor is not calibrated
* Can the sensor be calibrated? pH probes will require periodic recalibration - refer to the instructions on [pH sensor calibration](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1'#ph-calibration).\
The VEGA Puls C21 sensor for distance measurement require [setup when unboxed](https://github.com/atlantic-pumps/CM02-wiki/wiki/Distance-%E2%80%90-Vega-Vegapuls-C21-radar-level-sensor:-'CM02%E2%80%90VegapulsC21'#calibration) but not calibration after this. 
The Phathom S40-SWW turbidity sensor can be recalibrated by your EnviroHub provider. No other sensor type can be recalibrated by the user during their product life.
* Is the CM02 card faulty? Incorrect readings may be caused by a CM02 card fault. Replace the CM02 card.

### C8. Conductivity troubleshooting
* Is the sensor wired to the CM02 correctly? Check the [wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Conductivity:-ECS20-'CM02%E2%80%90Conductivity')
* Is the sensor aperture blocked? The hole in the end of the probe must be clear of obstructions for conductivity measurements.
* Is the sensor inserted far enough into the pipe? The circular aperture must be clear of the pipe wall. This will also reduce the frequency of aperture blockages.
* Is the sensor aperture aligned with the flow? The sensor should be rotated so that the aperture is aligned for flow to pass through it along the pipe.

### C9. Dissolved oxygen / Redox troubleshooting
* Is the sensor wired to the CM02 correctly? Check the [wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Dissolved-Oxygen-%E2%80%90-In%E2%80%90Situ-RDOBlue-probe:-'CM02%E2%80%90RDOBlue')
* Is the probe tip installed correctly? The sensor should be fully submerged and the tip should protrude into the pipe cross-section to prevent air bubbles collecting.

### C10. Depth / Distance troubleshooting
* Is the sensor wired to the CM02 correctly? Check the [wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Distance-%E2%80%90-Vega-Vegapuls-C21-radar-level-sensor:-'CM02%E2%80%90VegapulsC21')
* When did the reading change? The CM02 updates the reading once per minute.
* Is the sensor free from obstructions? The sensor face must not be submerged in water and the detection region of the sensor must be clear of surfaces that may reflect ultrasound and cause interference. The plastic of an IBC will not cause interference as long as the sensor is located towards the centre away from the edges of the container.
* Is the sensor scaling correct? When the sensor was unboxed, was the scaling checked? Follow the [instructions here](https://github.com/atlantic-pumps/CM02-wiki/wiki/Distance-%E2%80%90-Vega-Vegapuls-C21-radar-level-sensor:-'CM02%E2%80%90VegapulsC21'#calibration) if not.
* For depth measurement, is the Senteos portal setup correctly? A basic distance measurement is converted to a depth measurement with an offset and a multiplier. This value is set by the Senteos portal admin of your company or of your CM02 provider. Refer to the instructions on [parameter setup](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities#setup--remove-parameters).


### C11. Flow troubleshooting
* Is the sensor wired to the CM02 correctly? Check the [wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')
* Is the pulse per volume on the flowmeter set correctly? This must match the expected pulse per volume on the CM02. The default value on the CM02 is 100 litres (0.1 m<sup>3</sup>) per pulse.
* Is the flowmeter full of water? The flowmeter will read incorrectly in a partially filled pipeline. `Empty pipe mode` should be switched on in the flowmeter settings. The flowmeter should be installed in a location where continual, full submersion is guaranteed.
* Is the flowmeter installed correctly? Typically flowmeters require straight pipe length upstream equal to five pipe diameters and downstream of <sup>3</sup> pipe diameters. Siemens MAG flowmeters may operate correctly with less.

### C12. pH troubleshooting
* Is there a reason for the pH to be high / low? The reading may be correct. Check if there is a reason for the pH to be this value such as recent water pollution.
* Is the sensor wired to the CM02 correctly? Check the [wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1')
* Is the sensor installed correctly? The sensor tip must be fully submerged and if installed in a pipe, the tip should protrude into the pipe cross-section to prevent air bubbles collecting. The optimum installation angle is 5 degrees from horizontal to prolong the life of the sensor but it will function at any angle steeper than this.
* Has the sensor dried out? This will likely be indicated by a pH reading that does not change. The sensor tip of a pH probe must be kept wet because a sensor will stop functioning if it dries out. A dry sensor might be revived by soaking the pH sensor in clean water for 1 hour. If not, the sensor must be replaced.
* Is the probe calibrated? Refer to the [pH sensor calibration instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1'#ph-calibration).

### C13. ProMinent Pump troubleshooting
* Is the sensor wired to the CM02 correctly? Check the [wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL')
* Is the control panel emergency stop reset and the dosing selector switch is turned on?
* Does the HMI screen / EnviroHub Installer app show a non-zero dose rate is expected? Dose rate signal to pump must be non-zero.
* Has the stop button on the pump been pressed? This is indicated by a hand symbol in the top left of the display.
The stop button overrides all control inputs. [Press the stop button](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#stop-button) again to remove the override.
* Is the pump primed? The pump head must be full of fluid. [Reprime the pump](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#pump-priming) if air bubbles are present in the hoses immediately above / below the pump head. (Air bubbles in the hose further from the pump can remain without affecting dosing.)
* Have pump settings been changed? They may need to be reset to a [standard configuration](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#standard-configuration).
* Are the error outputs set incorrectly? This may stop the pump unexpectedly. Disconnect the left, orange cable from the pump (the config I/O cable). This cable sends error outputs to the CM02 so if the pump now runs, the Config I/O errors may be set incorrectly. Reset the pump to a [standard configuration](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#standard-configuration).

### C14. Total suspended solids (TSS) troubleshooting
* Is the sensor wired to the CM02 correctly? Check the [wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Phathom-S40%E2%80%90SWW:-'CM02%E2%80%90Phathom')
* Has the water sample been analysed in a lab? TSS is measured via turbidity. A lab analysis is required to determine the multiplier that maps NTU measured onto milligrams per litre.
* Is the multiplier set correctly on the Senteos portal? This value is set by the Senteos portal admin of your company or of your CM02 provider. Refer to the instructions on [parameter setup](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-%E2%80%90-Setup-&-remove-entities#setup--remove-parameters).\
Refer to the [turbidity troubleshooting](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c8-turbidity-not-measuring-correctly) for further advice.

### C15. Turbidity troubleshooting
* Is the water dirty? If the sensor is measuring high turbidity, check the water clarity to confirm this is an incorrect reading before troubleshooting.
* Is the sensor wired to the CM02 correctly? Check the [wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Aqualabo-Sensor:-'CM02%E2%80%90Turbidity')
* Is the sensor dirty? Remove the sensor from the installation and clean the sensor window.
* Is the sensor installed correctly? The sensor tip must be fully submerged and if installed in a pipe, the tip should protrude into the pipe cross-section to prevent air bubbles collecting.
* Is the sensor faulty? Remove the sensor from the installation, clean the sensor window and submerge in clean water. The sensor reading should drop to below 100 NTU.
* Is the CM02 card faulty? Install a replacement card. 

***

# Senteos
For unresolved issues with the Senteos Portal, please contact the Senteos Portal admin user at your company or the provider of your EnviroHub equipment.

|||
| :---: | --- |
|S1.|[Cannot login](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s1-cannot-login)|
|S2.|[Portal shows device offline](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s2-portal-shows-device-is-offline)|
|S3.|[Data not uploading / incorrect](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s3-data-not-uploading--incorrect)|
|S4.|[User dashboard is blank](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s4-user-dashboard-is-blank)|
|S5.|[Settings for a company, site, user, device, parameter or action are incorrect](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s5-settings-for-a-company-site-user-device-parameter-or-action-are-incorrect)|
|S6.|[Cannot add a user to a site](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s6-cannot-add-a-user-to-a-site)|
|S7.|[Device missing from the portal](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s7-device-missing-from-the-portal)|
|S8.|[Device location incorrect](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s8-device-location-incorrect)|
|S9.|[Action button is greyed out](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting/#s9-action-button-is-greyed-out)|

### S1. Cannot login
Contact the Senteos Portal admin user at your company or the provider of your EnviroHub equipment.

### S2. Portal shows device is offline
* Is the CM02 switched on?
* Does the CM02 have a good 4G connection? A poor network connection will prevent data uploading to the Senteos portal and the device will be shown as offline. See [CM02 has poor / no network connection](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#c3-poor--no-network-connection) for further advice.
* Is there an electrical short in the enclosure? Terminate any exposed wires.

### S3. Data not uploading / incorrect
* Is the device online? See [Portal shows device is offline](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting#s2-portal-shows-device-is-offline) for more advice.
* Is the sensor wired correctly to the CM02 card? Refer to the [CM02 card pages](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#available-inputs--outputs).
* Is the CM02 card installed correctly? Refer to the [CM02 card pages](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#available-inputs--outputs).
### S4. User dashboard is blank
* Is this the first time the user has logged in? When a user logs in for the first time, their dashboard view will be blank until they are assigned to a site.
> A user cannot be assigned to a site before they have logged in.
* Is the user assigned to the correct sites? The portal will only show data that the user has been assigned to.

### S5. Settings for a company, site, user, device, parameter or action are incorrect 
* All entities - companies, sites, users, devices, parameters & actions - can be edited in the admin portal by the admin user.

### S6. Cannot add a user to a site
* Has the user logged in before? A user cannot be added to a site until they have logged into the Senteos portal for the first time.

### S7. Device missing from the portal
* Is the device assigned to the correct site? If the device is assigned to the incorrect site then it will not display on the dashboard. This setting can be changed by the admin user at your company or the provider of your EnviroHub equipment.
* Is the user account assigned to the correct site? If the user account is not assigned to the same site as the device then it will not display on the user dashboard. This setting can be changed by the admin user at your company or the provider of your EnviroHub equipment.

### S8. Device location incorrect
* Is the device location set correctly in the Senteos Portal device settings? The CM02 does not have GPS. The option for `GPS Automatic Updates` must be unticked and the location manually inputted with what3words or longitude and latitude.

### S9. Action button is greyed out
* Actions buttons are shown at the top of a device page (if any have been configured for that device). Only users assigned to the action in the admin portal are able to trigger the action. Action buttons will appear greyed out for unauthorised users.