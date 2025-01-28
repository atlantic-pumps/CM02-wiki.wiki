[Why configs are good - simplicity]
[Details on using configs]
Configurators are automatic setup programmes for common CM02 applications.  They remove all current state machines, states, rules, conditions, and mappings, then set the new ones up as required, after scanning for the needed inputs and outputs.  Configurators have an expected card order, so it is important to keep the cards in the correct order but where gaps are doesn't matter.  The expected order is so that for example if there are two pH cards, the configurator can always use the first one for pH input and the second for pH output and set rules etc. accordingly.

### Configurator via USB
1. Plug a usb cable between a laptop and the USB C port on the main CM02 unit, below the screen.
2. Open a serial terminal programme capable of serial communication with 8 bits, no parity, one stop bit (for example the Arduino IDE serial monitor).
3. Type "help" and press enter.  The available commands will be shown, including the available configurator options such as "configure hl150".
4. Type the required command, e.g. "configure hl150" and press enter.  The CM02 will reply if it cannot find the required inputs and outputs, but otherwise will complete setup as necessary.

### [Configs via App]

## Configurator options [Diagrams]

### HL150
Cards must be inserted in the following order, working anti-clockwise around the CM02 (so starting in the top left corner working downwards, across the bottom and up the right side):
* Phathom-B (turbidity) 1
* Phathom-B (turbidity) 2
* Phathom-B (turbidity) 3
* SwitchOR-A (relay output) Pump 1
* SwitchOR-A (relay output) Pump 2
* SwitchOR-A (relay output) Pump 3
* SwitchOR-A (relay output) Solenoid valve
* PanelPilot-A (Screen)
* PSU24-C (power supply) 24V DC power supply card
* 4G Module

### TU02
Cards must be inserted in the following order, working anti-clockwise around the CM02 (so starting in the top left corner working downwards, across the bottom and up the right side):
* PH1-A (pH)
* FlowP-B (flow input)
* Switch-A (machine on selector switch)
* SwitchOR-A (pump output and floatswitch input)
* SwitchOM-A (solenoid output)
* Dose85MP5-A (dosing pumps)
* SwitchOR-A (agitator output)
* PSU24-C (power supply) 24V DC power supply card
* 4G Module

### [More options?]