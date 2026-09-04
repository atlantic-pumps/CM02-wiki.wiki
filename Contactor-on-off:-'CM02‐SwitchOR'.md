***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | Generic actuator e.g. agitator, pump|
| **Function** | Actuator on/off |
| **Component image** | NA
| **CM02 card required** | `CM02-SwitchOR`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/ecf22f78-3d94-4e29-87e7-aa5bbba57baa" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/e615401e-19bd-4b96-8c64-b06c6ae0dd7f" width=45%> |


***
## Summary
This will provide a 0V contact relay output for items such as generators, AC contactors etc.. and an input for feedback, e.g. overload trip, with a low current 24V output if required.

`CM02-SwitchOR` and `CM02-SwitchOM` are both contactor on/off cards - `CM02-SwitchOR` uses a **relay** and `CM02-SwitchOM` uses a **MOSFET**.
* Use `CM02-SwitchOR` by default because the power supply of the switched component is separate to the CM02 supply.\
* Use `CM02-SwitchOM` for frequently switching applications such as solenoids.

### Electrical specification
* Switched output: 2.0A 250V AC / 30V DC
* Input: 3 – 30V DC +/- 5%
* Input sink current: up to 3mA
* Low current 24V output
* Clamp diodes on both input terminals to prevent damage from incorrect connections.

## Wiring & setup instructions
1. Connect the actuator into the terminals on the `CM02-SwitchOR` card.

| Connections | `CM02-SwitchOR-A` Terminals |
| :---: | :---:|
| Positive | NO |
| Negative | COM |
| Return input | Return |
| 24V Source | Source|

| Connections | `CM02-SwitchOR-B` Terminals |
| :---: | :---:|
| NC Positive | NC |
| Negative | COM |
| NO Positive | NO |
| Return input | Return |
| 24V Source | Source|

2. Terminate unused wires to prevent shorting.
> [!NOTE]
> Actuator cards including the `CM02-SwitchOR` must be inserted in the correct position on the core board. This is for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.