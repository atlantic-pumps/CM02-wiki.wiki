> [!NOTE]
> Requires both CM02 core board and 4G Module to be updated to April 2026 or later.

## Setup
CM02 card requirement is same as standard TU02, with turbidity card being required not optional.

1. Insert all cards listed and in the order shown (refer to [System Configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#system-configurations) for more information on card order).
2. On the EnviroHub Installer App, run the `TU02 Turbidity` configurator.

| Order | CM02 Card | Function | |
|:---:|:---:|:---:|:---:|
| 1	| `CM02-PH1`	| pH	| Same as standard TU02
| 2	| `CM02-FlowP`	| Flowrate	| Same as standard TU02
| 3	| `CM02-Switch`	| Selector switch input	| Same as standard TU02
| 4	| `CM02-SwitchOR`	| Pump output and floatswitch input	| Same as standard TU02
| 5	| `CM02-SwitchOM`	| Solenoid output	| Same as standard TU02
| 6	| `CM02-Dose85MP5`	| 2x Dosing pumps	| Same as standard TU02
| 7	| `CM02-SwitchOR`	| Agitator output	| Same as standard TU02
| 8	| `CM02-PSU24`	| 24V DC power supply	| Same as standard TU02
| 9	| `CM02-4G Module`	| 4G connectivity	| Same as standard TU02
| 10	| `CM02-Turbidity` | Turbidity	| Additional


## Dose rate
The dose rate of a standard TU02 is: 	m3 of chemical per m3 of water

**The dose rate of a TPD TU02 is:	m3 of chemical per m3 of water per NTU**

* For a constant flowrate, dosing is proportional to turbidity.
* If there is no flow, dosing will stop.

For chemicals with density similar to that of water, this is close to **mg per litre per NTU**.

| Proportional factor | Dose ratio | Note | Example |
| :---: | :---: | --- | --- |
| -0.1| 10:1 | Volume of chemical dosed is 1/10th of the volume of water per NTU | 0.1m<sup>3</sup> chemical per 1m<sup>3</sup> infeed per NTU |
| -0.00005 | 20000:1 | 50 parts of chemical is dosed per million parts of water per NTU| 50ml chemical per 1m<sup>3</sup> infeed per NTU |

## Notes
•	The EnviroHub Installer App is awaiting an update to view and edit this new TPD rule-type. In the state machine, the dose rate rule will show as blank until this update.
Use Senteos to update the dose rate until advised otherwise.
