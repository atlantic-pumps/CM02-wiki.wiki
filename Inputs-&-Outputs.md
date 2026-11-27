The EnviroHub CM02 is a fully modular PLC. It consists of a core board in an enclosure into which removeable _cards_ are inserted. Each card contains the required control electronics for a specific input or output component such as a pH sensor, 4G connectivity or a pump. A system can be quickly modified by adding additional cards to connect other components and custom system configurations can be created on the EnviroHub Installer app. There are 15 card slots on the CM02 core board for these removeable cards.

<p align="center">
<img src="https://github.com/user-attachments/assets/95aa68dd-9c76-4c7d-8a01-d84ff4c54595" width=50%>
</p>

> [!TIP]
> Use the [EnviroHub Installer app](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App) to configure systems, update firmware and calibrate probes.



***

# Available Inputs & Outputs
The input and output components that can be connected to the CM02 are listed below alongside the CM02 card required to connect that component. When a new card is installed, the CM02 will automatically identify the component and card that have been connected without any additional input from the user. If the component is a sensor, measured data is immediately available for upload to the cloud.

Parameters from input sensors and the status of outputs are displayed on a cycling display on the core board screen. These parameters are also shown on the EnviroHub Installer app in the device homepage.

> [!NOTE]
> A power supply card is required for all systems.\
A 4G module card is required for remote control or monitoring. Bluetooth connectivity for local communication with the EnviroHub Installer app is included within the core board. Local data storage on the core board SD card will be included in a future update.

> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**



## Actuation

| Function | Component | CM02 Card |
| :---: | :---: | :---: |
| Beacon | Werma Tricolour Beacon 24V DC | [`CM02-Beacon`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Beacon:-'CM02%E2%80%90Beacon') |
| Contactor on/off | [Generic actuator e.g. solenoid] | [`CM02-SwitchOM`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOM') |
| Contactor on/off | Generic actuator e.g. pump, agitator | [`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR') |
| Dosing on/off | Stenner 85MP5 or other fixed dose rate pump| [`CM02-Dose85MP5`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Dosing-on-off-:-'CM02%E2%80%90Dose85MP5') |
| Dosing ProMinent | ProMinent Gamma XL dosing pump control| [`CM02-ProMinentGXL`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL') |
| Valve open/close | Actuated valve 24VDC | [`CM02-Valve24DC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-open-close:-'CM02%E2%80%90Valve24DC') |

## Measurement

| Function | Component | CM02 Card | Measured value |
|:---:|:---:|:---:|:---:|
| Conductivity | ECS20 probe |  [`CM02-Conductivity`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Conductivity:-ECS20-'CM02%E2%80%90Conductivity') | microsiemens |
| Dissolved oxygen | In-Situ RDOBlue probe |  [`CM02-RDOBlue`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Dissolved-Oxygen-%E2%80%90-In%E2%80%90Situ-RDOBlue-probe:-'CM02%E2%80%90RDOBlue') | DO Concentration, DO saturation |
| Distance / Depth | Vega Vegapuls C21 radar level sensor | [`CM02-VegapulsC21`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Distance-%E2%80%90-Vega-Vegapuls-C21-radar-level-sensor:-'CM02%E2%80%90VegapulsC21') | mm | 
| Flow | Siemens MAG 5000 | [`FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP') | m<sup>3</sup>/hr, litre/sec |
| Flow | Siemens MAG 8000 | [`FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-8000:-'FlowP') | m<sup>3</sup>/hr, litre/sec |
| Flow | Siemens FMT020 | [`FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-FMT020:-'FlowP') | m<sup>3</sup>/hr, litre/sec |
| Flow | Any mechanical flowmeter | [`FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Any-mechanical-flowmeter) | m<sup>3</sup>/hr, litre/sec |
| pH | Broadley James pH sensor | [`CM02-PH1`](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1') | pH |
| Redox | Khrone ORP 1590 probe | [`CM02-ORP1590`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Redox-%E2%80%90-Khrone-ORP-1590-probe:-'CM02%E2%80%90ORP1590') | ORP, mV |
|Total Suspended Solids <sup>[1]</sup>| Phathom S40-SWW | [`CM02-Phathom`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Phathom-S40%E2%80%90SWW:-'CM02%E2%80%90Phathom') | milligram/litre |
| Turbidity | Aqualabo NTU sensor | [`CM02-Turbidity`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Aqualabo-Sensor:-'CM02%E2%80%90Turbidity') |  NTU |
| Turbidity | Phathom S40-SWW | [`CM02-Phathom`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Phathom-S40%E2%80%90SWW:-'CM02%E2%80%90Phathom') | NTU |

<sup>[1]</sup> Total Suspended Solids is measured via Turbidity. Lab analysis of a sample is required to correlate the NTU measurement to milligram/litre.

## Peripherals

| Function | Component | CM02 Card |
| :---: | :---: | :---: |
| Connectivity | 4G module | [`CM02-4G-Module`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G:-'CM02%E2%80%904G%E2%80%90Module') |
| Control touchscreen | PanelPilot touchscreen | [`CM02-PanelPilot`](https://github.com/atlantic-pumps/CM02-wiki/wiki/PanelPilot-Touchscreen-SGD70%E2%80%90A:-'CM02%E2%80%90PanelPilot') |
| Power supply 24V | 24V supply | [`CM02-PSU24`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V:-'CM02%E2%80%90PSU24') |
| Power supply 110V-230V | 110V-230V supply | [`CM02-PSUAC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-110V%E2%80%90230V:-'CM02%E2%80%90PSUAC') |
| Switch input (on/off) | Switch input | [`CM02-Switch`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Input-on-off:-'CM02%E2%80%90Switch') |

# Standard setups
There are 15 card slots on the CM02 core board for these removeable cards. By default, the CM02 is supplied as either a Base Unit or a Standard Unit.

### Base unit
The base unit includes only the core board and the enclosure. Bluetooth and the core board display screen are included within this but cannot function without a power supply card.
| | CM02 Base Unit contents |
| --- | --- |
| 1 | CM02 core board, enclosure, screws, lid seal, 1x M16 gland, 7x aperture plugs|

<p align="center">
<img src="https://github.com/user-attachments/assets/143e8d14-2939-41c4-817d-90e28d10c1ba" width=50%>
</p>

### Standard unit
The standard unit includes all the required cards to monitor flow, turbidity and pH remotely via the Senteos portal plus the core board and enclosure.
| | CM02 Standard Unit contents | Function |
| --- | --- | --- |
| 1 | CM02 core board, enclosure, screws, lid seal, 1x M16 gland, 7x aperture plugs | |
| 2 | [`CM02-PSU24`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V:-'CM02%E2%80%90PSU24') card | 24V DC power supply card |
| 3 | [`CM02-4G-Module`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G:-'CM02%E2%80%904G%E2%80%90Module') card | Sending data to online Senteos portal |
| 4 | [`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP') card |  Monitoring flow |
| 5 | [`CM02-Turbidity`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Aqualabo-Sensor:-'CM02%E2%80%90Turbidity') card | Monitoring turbidity |
| 6 | [`CM02-PH1`](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1') card | Monitoring pH |

<p align="center">
<img src="https://github.com/user-attachments/assets/37eb2f33-f555-48bc-933a-22fe0e9f7d46" width=50%>
</p>

# System configurations
Systems that _do not_ control outputs do not require a setup configuration. Once power is connected and a 4G connection is established, data is immediately available for upload to the cloud when a sensor is connected.\
Cards can be inserted in any card slot for these systems (except the 4G module).

Systems that _do_ control outputs require configuration via the [EnviroHub Installer app](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App). Standard system setups are provided which cover the majority of use cases.\
Cards must be inserted in a specific order for these systems.

For standard systems that do require a configuration, a set list of cards must be inserted into the CM02 core board in the order listed, moving anticlockwise around the board starting at the top left corner. The specific card slot used is not set and card slots can be left empty between cards as long as the order is maintained.

<p align="center">
<img src="https://github.com/user-attachments/assets/d6ed141e-4448-4548-bccd-eb60400b7958" width=50%>
</p>

> [!NOTE]
> The 4G module should be inserted in slot 12 or 15 whilst maintaining the order listed here. See the [4G module](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G:-'CM02%E2%80%904G%E2%80%90Module') page for more info.

## EnviroHub TU02
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|[`CM02-PH1`](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1')|pH|
|2|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')|Flowrate|
|3|[`CM02-Switch`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Input-on-off:-'CM02%E2%80%90Switch')|Selector switch input|
|4|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')|Pump output and floatswitch input|
|5|[`CM02-SwitchOM`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOM')|Solenoid output and CO2 floatswitch input|
|6|[`CM02-Dose85MP5`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Dosing-on-off-:-'CM02%E2%80%90Dose85MP5')|2x Dosing pumps|
|7|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')|Agitator output|
|8|[`CM02-PSU24`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V:-'CM02%E2%80%90PSU24')|24V DC power supply|
|9|[`CM02-4G Module`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G:-'CM02%E2%80%904G%E2%80%90Module')| 4G connectivity |

## EnviroHub TU02 with Turbidity-Proportional-Dosing
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|[`CM02-PH1`](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1')| pH |
|2|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')| Flowrate |
|3|[`CM02-Switch`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Input-on-off:-'CM02%E2%80%90Switch')| Selector switch input |
|4|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')| Pump output and floatswitch input |
|5|[`CM02-SwitchOM`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOM')| Solenoid output and CO2 floatswitch input |
|6|[`CM02-Dose85MP5`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Dosing-on-off-:-'CM02%E2%80%90Dose85MP5')|2x Dosing pumps |
|7|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')| Agitator output |
|8|[`CM02-PSU24`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V:-'CM02%E2%80%90PSU24')| 24V DC power supply |
|9|[`CM02-Turbidity`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Aqualabo-Sensor:-'CM02%E2%80%90Turbidity')| Turbidity |
|10|[`CM02-4G Module`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G:-'CM02%E2%80%904G%E2%80%90Module')| 4G connectivity |

## EnviroHub HD01 Hydrodem
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|[`CM02-PH`](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1')| pH probe |
|2|[`CM02-SwitchOM-B`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOM')|  Sparger |
|3|[`CM02-Beacon`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Beacon:-'CM02%E2%80%90Beacon')| Beacon |
|4|[`CM02-PSUAC 110V`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-110V%E2%80%90230V:-'CM02%E2%80%90PSUAC')|110V AC power supply |
|5|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')| 4G Connectivity |

## EnviroHub CT01
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|[`CM02-PSU24`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V:-'CM02%E2%80%90PSU24')|24V DC power supply |
|2|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')| Agitator |
|3|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')| Washout pump in CW01 |
|4|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')| Booster pump for spray hose |
|5|[`CM02-SwitchOM`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOM')| Solenoid output |
|6|[`CM02-SwitchOM`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOM')| pH corrected lamp|
|7|[`CM02-Switch`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Input-on-off:-'CM02%E2%80%90Switch')| Selector switch |
|8|[`CM02-PH1`](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410:-'CM02%E2%80%90PH1')| pH probe|
|9|[`CM02-4G Module`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G:-'CM02%E2%80%904G%E2%80%90Module')| 4G connectivity |

## EnviroHub Sludge Discharge - 1 valve
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')|Flow for Valve 1|
|2|[`CM02-Valve24DC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-open-close:-'CM02%E2%80%90Valve24DC')|Valve 1|
|3|[`CM02-PanelPilot`](https://github.com/atlantic-pumps/CM02-wiki/wiki/PanelPilot-Touchscreen-SGD70%E2%80%90A:-'CM02%E2%80%90PanelPilot')|Panelpilot screen|
|4|[`CM02-PSU24`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V:-'CM02%E2%80%90PSU24')|24V DC power supply|

## EnviroHub Sludge Discharge - 6 valves
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')|Flow for Valve 1|
|2|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')|Flow for Valve 2|
|3|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')|Flow for Valve 3|
|4|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')|Flow for Valve 4|
|5|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')|Flow for Valve 5|
|6|[`CM02-FlowP`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000:-'FlowP')|Flow for Valve 6|
|7|[`CM02-Valve24DC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-open-close:-'CM02%E2%80%90Valve24DC')|Valve 1|
|8|[`CM02-Valve24DC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-open-close:-'CM02%E2%80%90Valve24DC')|Valve 2|
|9|[`CM02-Valve24DC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-open-close:-'CM02%E2%80%90Valve24DC')|Valve 3|
|10|[`CM02-Valve24DC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-open-close:-'CM02%E2%80%90Valve24DC')|Valve 4|
|11|[`CM02-Valve24DC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-open-close:-'CM02%E2%80%90Valve24DC')|Valve 5|
|12|[`CM02-Valve24DC`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-open-close:-'CM02%E2%80%90Valve24DC')|Valve 6|
|13|[`CM02-PanelPilot`](https://github.com/atlantic-pumps/CM02-wiki/wiki/PanelPilot-Touchscreen-SGD70%E2%80%90A:-'CM02%E2%80%90PanelPilot')|Panelpilot screen|
|14|[`CM02-PSU24`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V:-'CM02%E2%80%90PSU24')|24V DC power supply|

## EnviroHub HL150
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|[`CM02-Phathom`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Phathom-S40%E2%80%90SWW:-'CM02%E2%80%90Phathom')|Turbidity 1|
|2|[`CM02-Phathom`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Phathom-S40%E2%80%90SWW:-'CM02%E2%80%90Phathom')|Turbidity 2|
|3|[`CM02-Phathom`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Phathom-S40%E2%80%90SWW:-'CM02%E2%80%90Phathom')|Turbidity 3|
|4|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')|Relay output pump 1|
|5|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')|Relay output pump 2|
|6|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')|Relay output pump 3|
|7|[`CM02-SwitchOR`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-on-off:-'CM02%E2%80%90SwitchOR')|Relay output solenoid valve|
|8|[`CM02-PanelPilot`](https://github.com/atlantic-pumps/CM02-wiki/wiki/PanelPilot-Touchscreen-SGD70%E2%80%90A:-'CM02%E2%80%90PanelPilot')|Touchscreen|
|9|[`CM02-PSU24`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V:-'CM02%E2%80%90PSU24')|24V DC power supply|
|10|[`CM02-4G Module`](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G:-'CM02%E2%80%904G%E2%80%90Module')| 4G connectivity |