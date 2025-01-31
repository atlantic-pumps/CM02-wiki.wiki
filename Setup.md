The Envirohub CM02 is a fully modular PLC. It consists of a main board with core firmware into which removeable 'cards' are inserted. Each card contains the required control electronics for a specific input or output component such as a pH sensor, 4G connectivity or a pump. In general, cards are specific to the manufacturer and model of the input/output component so the correct card must be used.

<p align="center">
<img src="https://github.com/user-attachments/assets/95aa68dd-9c76-4c7d-8a01-d84ff4c54595" width=50%>
</p>

A range of default system setups are provided which cover the majority of use cases. Each of these default systems uses a set list of cards.
The CM02 can also be setup with a customised list of cards and operating rules to adapt to other system requirements.

Please refer to the Inputs / Outputs section for information on individual cards and system components.

# Setup process
> [!WARNING]
> Disconnect power whilst installing cards

Each input/output card is identified by the card name printed onto the circuit board.
1. Remove the cover of the CM02 enclosure.
2. Insert the cards required for the application into the main board. Refer to the information below on the position in which to install each card.

Note: Cards must installed in the correct orientation. The CM02 will not be damaged if a card is inserted incorrectly, but it will not function correctly until corrected.
3. Configure the system type via USB or the smartphone app. 

## Setup via USB
1. [Connect power?] Connect a USB cable between a laptop and the USB-C port on the main CM02 board, below the screen.
2. Open a serial terminal programme capable of serial communication with 8 bits, no parity, one stop bit (for example the Arduino IDE serial monitor).
3. In the serial monitor, type `help` and press `Enter`.  The available commands will be displayed, including the available configurator options such as `configure hl150`.
4. Type the required command (e.g. `configure hl150`) and press `Enter`.  If the CM02 cannot find the required inputs and outputs this will displayed. Otherwise will complete setup as necessary
[Success message?]

<p align="center">
<img src="https://github.com/user-attachments/assets/27b79ef7-222d-48e6-855c-1cf93971db53" width=50%>
</p>

## Setup via the App
....

# Standard setup configurations
These standard setups require the following cards to be inserted into the CM02 main board. They must be inserted in the order listed, moving anticlockwise around the board starting at the top left corner. Card slots can be left empty between cards as long as the order is maintained.

<p align="center">
<img src="https://github.com/user-attachments/assets/d6ed141e-4448-4548-bccd-eb60400b7958" width=50%>
</p>

## Envirohub HL150
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|`Phathom-B`|Turbidity 1|
|2|`Phathom-B`|Turbidity 2|
|3|`Phathom-B`|Turbidity 3|
|4|`SwitchOR-A`|Relay output pump 1|
|5|`SwitchOR-A`|Relay output pump 2|
|6|`SwitchOR-A`|Relay output pump 3|
|7|`SwitchOR-A`|Relay output solenoid valve|
|8|`PanelPilot-A`|Touchscreen|
|9|`PSU24-C`|24V DC power supply|
|10|`4G Module`| 4G connectivity |

## Envirohub TU02
| Order | CM02 Card | Function |
| :---: | :---: | :---: |
|1|`PH1-A`|pH|
|2|`FlowP-B`|Flowrate|
|3|`Switch-A`|Selector switch input|
|4|`SwitchOR-A`|Pump output and floatswitch input|
|5|`SwitchOR-A`|Solenoid output|
|6|`Dose85MP5-A`|2x Dosing pumps|
|7|`SwitchOR-A`|Agitator output|
|8|`PSU24-C`|24V DC power supply|
|9|`4G Module`| 4G connectivity |

## [Other standard setups]
...\
...

# Mechanical installation
The CM02 enclosure is injection moulded with pre-drilled and tapped holes for cable glands and mounting installation.
The enclosure should be installed on a vertical surface with the glands on the side and bottom faces.

> [!WARNING]
> There is a risk of water ingress if the enclosure is mounted in a horizontal position. Only the mount the enclosure in a vertical position.

The lid of the enclosure can be removed by unscrewing the screws in each corner. Each gland aperture can be blanked or glanded. The enclosure is mounted to a surface with 4 screws fitted into the rear of the casing.

| | Location | Fixture | Image | Quantity |
| :---: | :---: | :---: | :---: | :---: |
| 1 | Enclosure lid |  |  | 4 |
| 2 | Core board |  |  | 3 |
| 3 | M20 gland aperture | M20x1.5 gland or M20x1.5 plug |  | 1 |
| 4 | M16 gland aperture | M16x1.5 gland or M16x1.5 plug |  | 4 |
| 5 | M12 gland aperture | M12x1.5 gland or M12x1.5 plug |  | 3 |

[label screw holes & sizes too?]
![CM02 Enclosure holes](https://github.com/user-attachments/assets/729f6aca-706e-4f71-b7f9-ae372a4a382d)




# other info...
* Configurators explained
* Setting custom rules & custom system setup. Card order for custom system.

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.