The Envirohub CM02 is a fully modular PLC. It consists of a main board with core firmware into which removeable 'cards' are inserted. Each card contains the required control electronics for a specific input or output component such as a pH sensor, 4G connectivity or a pump. In general, cards are specific to the manufacturer and model of the input/output component so the correct card must be used.

[Rendered image of some cards being inserted into the main board]

A range of default system setups are provided which cover the majority of use cases. Each of these default systems uses a set list of cards.
The CM02 can also be setup with a customised list of cards and operating rules to adapt to other system requirements.
![Core board labelled](https://github.com/user-attachments/assets/c3933546-3844-4c1a-a905-e42c12b1c14b)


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

[Diagram of USB-C port location on main board]

## Setup via the App

# Standard setup configurations
These standard setups require the following cards to be inserted into the CM02 main board. They must be inserted in the order listed, moving anticlockwise around the board starting at the top left corner. Card slots can be left empty between cards as long as the order is maintained.

[Diagram of main board with numbered card slots & anticlockwise arrow]

## Envirohub HL150
1. Phathom-B (turbidity) 1
2. Phathom-B (turbidity) 2
3. Phathom-B (turbidity) 3
4. SwitchOR-A (relay output) Pump 1
5. SwitchOR-A (relay output) Pump 2
6. SwitchOR-A (relay output) Pump 3
7. SwitchOR-A (relay output) Solenoid valve
8. PanelPilot-A (Screen)
9. PSU24-C (power supply) 24V DC power supply card
10. 4G Module

## Envirohub TU02
1. PH1-A (pH)
2. FlowP-B (flow input)
3. Switch-A (machine on selector switch)
4. SwitchOR-A (pump output and floatswitch input)
5. SwitchOM-A (solenoid output)
6. Dose85MP5-A (dosing pumps)
7. SwitchOR-A (agitator output)
8. PSU24-C (power supply) 24V DC power supply card
9. 4G Module

## [Other standard setups]
...

# Mechanical installation
The CM02 enclosures are injection moulded plastic, with pre-drilled and tapped holes for cable glands etc.

[notes & warnings]

The enclosure is designed to be weather proof when mounted in an upright position, with the majority of the gland holes on the bottom of the box, and the 6.5mm hole at the top.  The enclosure should not be mounted on it's back, as rainwater will fill the screw holes and potentially seep into the enclosure.

[label screw holes & sizes too?]
![CM02 Enclosure holes](https://github.com/user-attachments/assets/729f6aca-706e-4f71-b7f9-ae372a4a382d)


# other info...
* Configurators explained
* Setting custom rules & custom system setup. Card order for custom system.