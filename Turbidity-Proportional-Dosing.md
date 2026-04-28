Note Requires CM02 core board and 4G Module updated to April 2026 or later

## Setup
CM02 card requirement is same as standard TU02, with turbidity card being required not optional.
On the EnviroHub Installer App, run the ‘TU02 Turbidity’ configurator.

1	CM02-PH1	pH	Same as standard TU02
2	CM02-FlowP	Flowrate	
3	CM02-Switch	Selector switch input	
4	CM02-SwitchOR	Pump output and floatswitch input	
5	CM02-SwitchOM	Solenoid output	
6	CM02-Dose85MP5	2x Dosing pumps	
7	CM02-SwitchOR	Agitator output	
8	CM02-PSU24	24V DC power supply	
9	CM02-4G Module	4G connectivity	
10	CM02	Turbidity	Additional


## Dose rate
The dose rate of a standard TU02 is: 	m3 of chemical per m3 of water
The dose rate of a TPD TU02 is:	m3 of chemical per m3 of water per NTU

•	For a constant flowrate, dosing is proportional to turbidity.
•	If there is no flow, dosing will stop.

For chemicals with density similar to that of water, this is close to mg per litre per NTU.


Proportional factor	Dose ratio	Note	Example
-0.1	10:1	Volume of chemical dosed is 1/10th of the volume of water per NTU	0.1m3 chemical per 1m3 infeed per NTU
-0.00005	20000:1	50 parts of chemical is dosed per million parts of water per NTU	50ml chemical per 1m3 infeed per NTU



## Notes
•	The EnviroHub Installer App is awaiting an update to view and edit this new TPD rule-type. In the state machine, the dose rate rule will show as blank until this update.
Use Senteos to update the dose rate until advised otherwise.
