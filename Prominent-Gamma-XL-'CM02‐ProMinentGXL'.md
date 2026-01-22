|||
| ---: | --- |
| **Component name** | ProMinent Gamma XL dosing pump |
| **Function** | Chemical dosing |
| **Component image** | <img src="https://github.com/user-attachments/assets/43d1ab93-198c-4a0d-9ed1-a4ce5abb2c01" width=35%>
| **CM02 card required** | `CM02-ProMinentGXL`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/6c790ea8-524c-4fea-90f5-98daa6bd3f54" width=45%> |

***
## Summary
This CM02 card will control a Prominent Gamma XL dosing pump. The dose rate of the pump is controlled by the card and transmitted as an analogue 4-20mA signal.\
A 0730 pump can deliver 30 litre/hour at 7 bar.

* [CM02 Wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#cm02-wiring-instructions)
* [Pump Installation & Operation](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#pump-installation--operation)
* [Pump Interface and Settings](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#pump-interface--settings)
* [Pump Troubleshooting](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#pump-troubleshooting)


## CM02 Wiring instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the pump cables through the appropriate glands in the CM02 enclosure.
2. Connect the wires from the sensor into the terminals on the `CM02-ProMinentGXL` card. The config IO port is the leftmost port on the pump. The external control port is the middle port on the pump.

| Port & Wire colour | `CM02-ProMinentGXL` Terminals |
| :---: | :---:|
| Config IO Brown | External Cont. Brn |
| Config IO White | External Cont. Wht |
| Config IO Blue| External Cont. Blu |
| Config IO Black | External Cont. Blk |
| Config IO Grey | External Cont. Gry |
| External Control Brown | Config Brn |
| External Control White | Config Wht |
| External Control Blue | Config Blu |
| External Control Black | Config Blk |

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
4. Insert the CM02 card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure. If the pump is part of a standard configuration such as EnviroHub TU02, the card must be inserted in the correct position. Refer to [System configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#system-configurations) for more information.
5. Switch on the CM02.\
The card will be automatically detected. To confirm this, the EnviroHub installer app will display `dose 0.0l/hr` on the home screen and the core board screen will add this parameter to the cycling display of status updates.

## Pump installation & Operation
### Cables
<p align="center">
<img src="https://github.com/user-attachments/assets/b3177b4b-2a4c-41a7-903a-02c63c20ad36" width=40%>
</p>

1. Connect the power cable and the universal control cable.
2. If required, connect the config I/O cable too.

Only one port is compatible with each cable but take care to not damage the fittings.

### Hoses
Connect two 12x9mm PTFE hoses to each pump: suction and discharge. A 6x4mm PTFE hose will need to be temporarily connected to the bleed port for priming.
<p align="center">
<img src="https://github.com/user-attachments/assets/112bd3a7-cd4d-4902-8490-4de7747775b3" width=40%>
</p>

1. Cut the hose end perpendicular and slide the fittings onto the hose in the order shown.
2. Push the hosetail fully into the hose.
3. Insert a gasket / O-ring and screw the hose fitting onto the pump. Check the gasket is seated properly.
> [!NOTE]
> Hand tighten only. Do not use tools to tighten hose fittings.

<p align="center">
<img src="https://github.com/user-attachments/assets/fb6535ec-dee9-433f-ba90-a18bdfe476e0" width=25%>
<img width=10%>
<img src="https://github.com/user-attachments/assets/6706b3f8-1020-4b99-b4aa-dadce477c86f" width=45%>
</p>

### Pump priming
1. Connect 12x9 PTFE hoses to the suction and discharge. Connect 6x4 hose to the bleed outlet.
2. Open the bleed valve two full turns.
3. Press and hold the priming button (`5`) on the pump. The pump will begin priming.
4. Continue holding the priming button until the hoses immediately above / below the pump head are filled with fluid. 
5. Close the bleed valve and continue holding the priming button for another 5 seconds.

The pump is now primed.
* If air bubbles are present in the hoses immediately upstream / downstream of the pump head, then repeat the priming process.
* Air bubbles in the rest of the hose are normal at low flowrates and will not impact operation.

> [!NOTE]
> If a multifunction valve is connected to the pump discharge, connect 12x9 to the multifunction bypass line instead of 6x4 to the bleed port. Use the red knob to open the bypass instead of the bleed valve.

<p align="center">
<img src="https://github.com/user-attachments/assets/2818712d-b771-4717-9074-8f4d88d0a1f1" width=15%>
</p>

### Pump operation
> [!WARNING]
> Pumps will usually be supplied with settings pre-configured and ready to run. Settings should not be changed.

Connect cables and power as instructed and the pump will be ready to prime & dose.\
ProMinent Gamma XL pumps are diaphragm pumps and typically make loud noises and clicks in normal operation as the actuating solenoid moves. They can also be dry-run for long periods without damage. 

#### Calibration
ProMinent pumps do not require calibration for fluids with viscosity similar to water.

#### Stop button
The stop button on the pump overrides the control signal input. If the stop button has been pressed, a stop and a hand icon are shown in the top left of the display.\
Press the stop button again to remove this override.
<p align="center">
<img src="https://github.com/user-attachments/assets/9287e11f-2f82-4fbb-bdc2-edccd881bf59" width=5%>
</p>

## Pump interface & Settings
If required, settings on the pump can be changed as below.

### Pump interface
<p align="center">
<img src="https://github.com/user-attachments/assets/a8507fec-74ac-45a4-8f4c-756a371dccbb" width=30%>
</p>

|Label | Function | Notes |
| :---: | --- | --- |
| A | Pump status: Running, Paused or Stopped; Mode; Discharge pressure | Play icon: pump running. Stop _and_ Pause icons: dose rate input signal is zero. Stop _and_ Hand icons: stop button (`4`) has been pressed
| B | Primary display: Pump dose rate; Time | Scroll `1` to switch between displays |
| C | Secondary display: Additional data such as total cycles, total pumped volume, etc | Long press `1` then scroll to select values to be displayed |
| 1 | Select / Edit | Press to select. Rotate to scroll menus / change values |
| 2 | Previous page | |
| 3 | Menu | Open Settings menu |
| 4 | Start/Stop | Stop overrides control input signal |
| 5 | Priming button | Press & hold to prime pump |

### Standard configuration
> [!WARNING]
> Do not change pump settings. This may cause unexpected dosing behaviour and complicate troubleshooting.

All ProMinent pumps should be setup in this standardised configuration to be compatible with a CM02.

1. Run a [factory reset](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#factory-reset)
2. Apply the settings listed below

||||||
| :---: | --- | --- | --- | --- |
| > Menu (`3`) | > `Settings`	| > `Mode`	| > `Analogue`	| `4-20mA` |
| | | > `Automatic`	| > `On`	|||
| | | > `Calibrate`	| > `Calibr. factor`	| `100%` ||
| | | > `System`	| > `Behaviour on start`	| `Always on` |
| | | > `Config I/Os`	| `1 not used. 2 not used. 3 not used`	|
| | > `Service`	| > `Display`	| > `Contrast`	| > `0%` |

### Factory reset
A factory reset will reset most parameters including the following:

| Parameter | Reset to |
| :---: | :---: |
| Mode | Manual |
| Automatic | On |
| Metering pressure | 7 bar. (or default for other pump sizes) |
| Volume and pressure units | Litres & Bar |
| Behaviour on start | Last state |
| Priming time | 1 second |

Some parameters are unaffected by a factory reset. These include:

| Parameter | Notes |
| :---: | :---: |
| Stop button | If stop button was pressed before the reset, it will remain stopped. |
| Calibration factor | Not reset |
| Config I/Os | Not reset |

To run a factory reset:
1. Press `3` to open the menu.
2. Select Service then select Factory Setting.
3. Enter the password. This is the last 4 digits of the serial number. This is found on a sticker on the side of the pump.
Set each digit then use `5` to progress to the next digit. Press `1` to enter the password. 
<p align="center">
<img src="https://github.com/user-attachments/assets/f4ed59b1-5577-454d-aeae-ab2b7f81229f" width=30%>
</p>

4. Press `1` to confirm factory reset.

## [Pump Troubleshooting](https://github.com/atlantic-pumps/CM02-wiki/wiki/Troubleshooting)

* Confirm the emergency stop is reset and the dosing selector switch is turned on.
* Confirm the HMI screen / EnviroHub Installer app shows a non-zero dose rate is expected.
* Has the stop button on the pump been pressed? This is indicated by a hand symbol in the top left of the display.
The stop button overrides all control inputs. Press the stop button again to remove the override.
* Reprime the pumps if air bubbles are present in the hoses immediately above / below the pump head.
* If pump settings have been changed, they may need to be reset to a [standard configuration](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#standard-configuration).
* Disconnect the left orange cable from the pump (the config I/O cable). This cable sends error outputs to the CM02 so if the pump now runs, the Config I/O errors may be set incorrectly. Set them all to unused.

 
