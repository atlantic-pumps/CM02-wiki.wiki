***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | 4G Module |
| **Function** | 4G Network connection |
| **Component image** | <img src="https://github.com/user-attachments/assets/362873f3-01e9-4537-882d-90c509e583a9" width=10%>
| **CM02 card required** | `CM02-4G-Module`|
| **CM02 card image** | <img src="https://github.com/user-attachments/assets/16edd02a-2861-406b-a998-ee2d5a0e459c" width=30%> <img src="https://github.com/user-attachments/assets/b5ced7b5-0615-43a8-94a5-bda0fb862030" width=35%> |

***
## Summary
This will provide a 4G network connection for the CM02 so that data can be transmitted to and received from the Senteos online portal.\
This requires a SIM card with a minimum monthly data limit of 500MB. The antennas can be upgraded for areas with poor signal.\


### Electrical specification
* EM radiation details please see FCC ID 2AJYU-8PYA007
* Antennas use IPEX connections.

## Wiring & setup instructions
> [!NOTE] 
> This card should be inserted in either **card slot 12 or 15** with the antennas towards the outside edge (top or right) of the enclosure.
> The 4G Module is paired with the core board it is supplied with and should not be swapped. SIM cards can be swapped between 4G modules.

The 4G card is supplied as a stack of two PCBs: the base card includes a SIM card slot and the upper card has two PCB antennas attached.
1. Stack the two PCBs if not already connected and connect the antennas. The orientation must be correct - edges of the PCB cards should align.

<p align="center">
<img src="https://github.com/user-attachments/assets/b03a9cf7-113b-4e3f-85e2-d166718706f6" width=30%>
</p>

2. Insert a SIM card into the `CM02-4G-Module` card.
3. Insert the card into slot 12 or 15 on the board with the USB port towards the bottom of the enclosure. This slot allocation & orientation is required to allow clearance for the double stacked PCB.
4. Cables within the enclosure in close proximity to the 4G antennas will cause interference. Reroute other cables through other glands if necessary to maintain distance between them and the 4G antennas. 
5. Switch on the CM02.  The card will be automatically detected and the device will attempt to establish a data connection to the Senteos portal. The signal strength will be shown as one of: `poor`, `fair`, `good` or `excellent`.

<p align="center">
<img src="https://github.com/user-attachments/assets/775c4c2b-ed76-4b8f-9338-45215fd8be1b" width=40%>
<img src="https://github.com/user-attachments/assets/128bff3b-62e0-4eb1-a181-68fc2c532d4f" width=40%>
</p>