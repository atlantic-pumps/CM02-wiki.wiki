The Envirohub CM02 is a fully modular PLC. It consists of a main board with core firmware into which removeable 'cards' are inserted. Each card contains the required control electronics for a specific input or output component such as a pH sensor, 4G connectivity or a pump. In general, cards are specific to manufacturers and models so the correct card must be used.

A range of default system setups are provided which will cover the majority of use cases. The CM02 can also be setup with custom operating rules.
Each card is identified by its name printed onto the circuit board. Information on each card is provided in this wiki.
[Diagram of card in main board]

# Setup process
Insert the cards required for the application 
Cards can be seelcted
Insert cards either way round.
Insert the required cards into the CM02 and configured the system type via USB or the smartphone app. 

## Setup via USB
1. Plug a usb cable between a laptop and the USB C port on the main CM02 unit, below the screen.
2. Open a serial terminal programme capable of serial communication with 8 bits, no parity, one stop bit (for example the Arduino IDE serial monitor).
3. Type "help" and press enter.  The available commands will be shown, including the available configurator options such as "configure hl150".
4. Type the required command, e.g. "configure hl150" and press enter.  The CM02 will reply if it cannot find the required inputs and outputs, but otherwise will complete setup as necessary.

## Setup via App

## Standard setup configurations[Diagrams]
These standard setups require the following cards to be inserted into the CM02 main board. They must be inserted in the order listed, moving anticlockwise around the board starting at the top left corner. Empty card slots can be left between cards as long as the order is maintained.
[Diagram of card slots]

### Envirohub HL150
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

### Envirohub TU02
Cards must be inserted in the following order, working anti-clockwise around the CM02 (so starting in the top left corner working downwards, across the bottom and up the right side):
1. PH1-A (pH)
2. FlowP-B (flow input)
3. Switch-A (machine on selector switch)
4. SwitchOR-A (pump output and floatswitch input)
5. SwitchOM-A (solenoid output)
6. Dose85MP5-A (dosing pumps)
7. SwitchOR-A (agitator output)
8. PSU24-C (power supply) 24V DC power supply card
9. 4G Module

### [Other standard setups]
...

Configurators are automatic setup programmes for common CM02 applications.  They remove all current state machines, states, rules, conditions, and mappings, then set the new ones up as required, after scanning for the needed inputs and outputs.  Configurators have an expected card order, so it is important to keep the cards in the correct order but where gaps are doesn't matter.  The expected order is so that for example if there are two pH cards, the configurator can always use the first one for pH input and the second for pH output and set rules etc. accordingly.