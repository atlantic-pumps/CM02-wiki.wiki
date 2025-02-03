Each input and output connected to the CM02 requires an input/output card. In general, these are specific to the manufacturer and model of the component to minimise additional setup by the operator.

There are 15 card slots for these cards on the core board. By default, the CM02 is supplied as either a Base Unit or a Standard Unit. The status screen & bluetooth connectivity are included within the core board.

[core board functions]

| | CM02 Base Unit contents |
| --- | --- |
| 1 | CM02 core board, enclosure, screws, lid seal, 1x M16 gland, 7x aperture plugs|

No input/output cards are included within this.

[Diagram base unit contents]

| | CM02 Standard Unit contents | Function |
| --- | --- | --- |
| 1 | CM02 core board, enclosure, screws, lid seal, 1x M16 gland, 7x aperture plugs | |
| 2 | `CM02-PSU24` card | 24V DC power supply card |
| 3 | `CM02-4G-Module` card | Sending data to online Senteos portal |
| 4 | `CM02-FlowP` card |  Monitoring flow |
| 5 | `CM02-Turbidity` card | Monitoring turbidity |
| 6 | `CM02-PH1` card | Monitoring pH |

[diagram standard unit contents]

***

# List of Inputs / Outputs available
Follow the links in the list below for more information on the setup and card requirements for the input / output you would like to control.
> [!NOTE]
> A power supply card is required.\
A 4G module card is required for remote control or monitoring. Bluetooth connectivity for local communication with the app is included within the core board.

## Actuation

| Function | Component |
| :---: | :---: |
| Dosing on/off | [Stenner 85MP5 or other fixed dose rate pump](https://github.com/atlantic-pumps/CM02-wiki/wiki/Dosing-%E2%80%90-On-Off)|
| Contactor on/off | [Generic actuator control e.g. pump](https://github.com/atlantic-pumps/CM02-wiki/wiki/Contactor-%E2%80%90-on-off) |
| Valve open/close | [24VDC actuated valve](https://github.com/atlantic-pumps/CM02-wiki/wiki/Valve-%E2%80%90-Open-&-Close) |

## Measurement

| Function | Component | Measured value |
|:---:|:---:|:---:|
| Flow | [Siemens Magflow 5000](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-5000) | m3/h, l/s |
| Flow | [Siemens Magflow 8000](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Siemens-MAG-8000) | m3/h, l/s |
| Flow | [Any mechanical flowmeter](https://github.com/atlantic-pumps/CM02-wiki/wiki/Flow-%E2%80%90-Any-mechanical-flowmeter) | m3/h, l/s |
| Turbidity | [Aqualabo](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Aqualabo-Sensor) |  NTU|
| Turbidity | [Phathom S40-SWW](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Phathom-S40%E2%80%90SWW) | NTU |
|Total Suspended Solids | [Phathom S40-SWW](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Phathom-S40%E2%80%90SWW) | mg/l |
| pH | [Broadley James](https://github.com/atlantic-pumps/CM02-wiki/wiki/pH-%E2%80%90-Broadley-James-S410) | pH |
| Dissolved oxygen | [In-Situ RDOBlue probe](https://github.com/atlantic-pumps/CM02-wiki/wiki/Dissolved-Oxygen-%E2%80%90-In%E2%80%90Situ-RDOBlue-probe) | DO Concentration, DO saturation |
| Redox | [Khrone ORP 1590 probe](https://github.com/atlantic-pumps/CM02-wiki/wiki/Redox-%E2%80%90-Khrone-ORP-1590-probe) | ORP, mV |
| Distance / Depth | [Vega Vegapuls C21 radar level sensor](https://github.com/atlantic-pumps/CM02-wiki/wiki/Distance-%E2%80%90-Vega-Vegapuls-C21-radar-level-sensor) | mm | 

Note: Total Suspended Solids is measured via Turbidity. Lab analysis of a sample is required to correlate the NTU measurement to milligram/litre.

## Peripherals

| Function | Component |
| :---: | :---: |
| Power supply | [24V supply](https://github.com/atlantic-pumps/CM02-wiki/wiki/Power-supply-%E2%80%90-24V) |
| Connectivity | [4G module](https://github.com/atlantic-pumps/CM02-wiki/wiki/Connectivity-%E2%80%90-4G) |
| Control touchscreen | [PanelPilot touchscreen](https://github.com/atlantic-pumps/CM02-wiki/wiki/PanelPilot-Touchscreen-SGD70%E2%80%90A) |

> [!NOTE]
> 24V power supply card may function with 12V in most cases. Please contact Atlantic Pumps to confirm for your specific application.


### Not found the card / component you require?
Please contact Atlantic Pumps.