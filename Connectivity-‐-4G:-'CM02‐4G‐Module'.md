***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | 4G Module |
| **Function** | 4G Network connection |
| **Component image** | <img src="https://github.com/user-attachments/assets/362873f3-01e9-4537-882d-90c509e583a9" width=10%>
| **CM02 card required** | `CM02-4G-Module`|
| **CM02 card image** | <img src="https://github.com/user-attachments/assets/8afd3877-fc66-41f2-b471-1fc45b8135d81" width=30%>


***
## Summary
This will provide a 4G network connection for the CM02 so that data can be transmitted to and received from the Senteos online portal.\
A SIM card with a minimum monthly data limit of 500MB is required. The antennae can be upgraded for areas with poor signal.
> [!NOTE] 
> The 4G Module is paired with the core board it is supplied with and should not be swapped. Contact the supplier of your EnviroHub equipment if this is required. SIM cards can be swapped between 4G modules.

### Electrical specification
* EM radiation details please see FCC ID 2AJYU-8PYA007
* Antennas use IPEX connections.

## Wiring & setup instructions
> [!NOTE] 
> This card should be inserted in either **card slot 12 or 15** with the antennas towards the outside edge (top or right) of the enclosure.


The 4G card is supplied as a stack of two PCBs: the base card includes a SIM card slot and the upper card has two PCB antennas attached.
1. Stack the two PCBs if not already connected and connect the antennae to Main & Aux. The orientation must be correct - edges of the PCB cards should align.
2. Insert a SIM card.
3. Insert the card into slot 12 or 15 on the board with the _USB port towards the outer edge of the enclosure_.
4. Cables within the enclosure in close proximity to the 4G antennas will cause interference. Reroute other cables through other glands if necessary to maintain distance between them and the 4G antennae. 
5. Switch on the CM02.  The card will be automatically detected and the device will attempt to establish a data connection to the Senteos portal. The core screen will show `LTE running` when 4G is connected.

<p align="center">
<img src="https://github.com/user-attachments/assets/775c4c2b-ed76-4b8f-9338-45215fd8be1b" width=40%>
<img src="https://github.com/user-attachments/assets/128bff3b-62e0-4eb1-a181-68fc2c532d4f" width=40%>
</p>

### Tips
* Core board screen shows 'running' when 4G has connected
* Typical rssi value is -70. Anything below -80 is a weaker signal.