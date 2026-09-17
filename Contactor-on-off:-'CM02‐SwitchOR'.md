***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | Generic actuator e.g. agitator, pump|
| **Function** | Actuator on/off |
| **Component image** | NA
| **CM02 card required** | `CM02-SwitchOR`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/c51ca2c5-29db-4cc3-97c2-d354513a6c50" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/ecfdb770-7c4b-4e74-8a49-72d6a30e62f0" width=45%> |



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
| Actuator positive | NO |
| 24V supply | COM |
| Switch output | Return |
| Switch input | Source|

| Connections | `CM02-SwitchOR-B` Terminals |
| :---: | :---:|
| NC Actuator positive | NC |
| 24V supply | COM |
| NO Actuator positive | NO |
| Switch output | Return |
| Switch input | Source|

Connect NO or NC.

2. Terminate unused wires to prevent shorting.
> [!NOTE]
> Actuator cards including the `CM02-SwitchOR` must be inserted in the correct position on the core board. This is for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.