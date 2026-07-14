> [!NOTE]
> Requires both CM02 core board and 4G Module to be updated to July 2026 or later.

> [!NOTE]
> When viewed in the EnviroHub Installer App, dose rate rules will currently display as blank for turbidity proportional dosing. This will be corrected in a future update. The dose rate can be checked, confirmed & edited via Senteos in the State Machine viewer. If the dose rate rule is shown in the Senteos `Reported Config`, then this confirms the rule is present and running, regardless of it not being displayed in the App.

By default, chemical dosing on an EnviroHub TU02 is proportional to flow. This can now be changed to include dosing proportional to turbidity also.

| Application | Dosing | Units |
| :---: | :---: | --- |
|EnviroHub TU02 (standard)|Proportional to flow|m3 of chemical per m3 of water|
|EnviroHub TU02 (TPD) |Proportional to flow and turbidity|m3 of chemical per m3 of water per NTU|

Therefore TPD will give the following behaviour:
* For a constant flowrate, dosing is proportional to turbidity.
* If there is no flow, dosing will stop.

For chemicals with density similar to that of water, this is close to **mg per litre per NTU**.

The dose rate proportional factor should be inputted as a negative value.
| Proportional factor | Dose ratio | Note | Example |
| :---: | :---: | --- | --- |
| -1 | 1:1 | Volume of chemical dosed is equal to the volume of water per NTU| 1m<sup>3</sup> chemical per 1m<sup>3</sup> infeed per NTU|
| -0.1| 10:1 | Volume of chemical dosed is 1/10th of the volume of water per NTU| 0.1m<sup>3</sup> chemical per 1m<sup>3</sup> infeed per NTU|
| -0.00005 | 20000:1 | 50 parts of chemical is dosed per million parts of water per NTU| 50ml chemical per 1m<sup>3</sup> infeed per NTU|

## Setup
The CM02 card requirement is the same as for a standard EnviroHub TU02, with a turbidity card being required not optional.

1. Insert all cards listed and in the order shown (refer to [System Configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#system-configurations) for more information on card order).
2. On the EnviroHub Installer App, run the `TU02 Turbidity` configurator.
<img src="https://github.com/user-attachments/assets/61af5b8d-b1e7-4613-8322-b16fb9a7014e" width=25%>

3. The system will now operate as per a standard TU02, apart from this modification to dosing.

### Cards required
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
| 9	| `CM02-Turbidity` | Turbidity	| Additional
| 10	| `CM02-4G Module`	| 4G connectivity	| Same as standard TU02
