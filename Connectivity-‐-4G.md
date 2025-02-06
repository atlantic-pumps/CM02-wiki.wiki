***
|||
| ---: | --- |
| **Component name** | 4G Module |
| **Function** | 4G Network connection |
| **Component image** | <img src="https://github.com/user-attachments/assets/362873f3-01e9-4537-882d-90c509e583a9" width=10%>
| **CM02 card required** | `CM02-4G-Module`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/16edd02a-2861-406b-a998-ee2d5a0e459c" width=30%> [Both cards & Antenna image] |

***
## Summary
This will provide a 4G network connection for the CM02 so that data can be transmitted to and received from the Senteos online portal.\
This requires a SIM card with a minimum monthly data limit of 500MB. The antennas can be upgraded for areas with poor signal.

### Electrical specification
* EM radiation details please see FCC ID 2AJYU-8PYA007
* The antennas use IPEX connections.

## Wiring & setup instructions
> [!WARNING] 
> Disconnect power from the CM02 before inserting cards. \
> This card must be inserted in **card slot 12** with the USB port towards the bottom of the enclosure. 

The 4G card is supplied as a stack of two PCBs: the base card includes a SIM card slot and the upper card has two PCB antennas attached.
1. Stack the two PCBs if not already connected and connect the antennas. The orientation must be correct - edges of the PCB cards should align.
2. Insert a SIM card into the `CM02-4G-Module` card.
3. Insert the card into slot 12 on the board. This slot allocation is required to allow clearance for the double stacked PCB.
4. Reroute other cables through other glands if necessary to maintain distance between them and the 4G antenna to prevent interference. 
5. Switch on the CM02.  The card will be automatically detected and the device will attempt to establish a data connection to the Senteos portal.

[Diagram sim card location on 4G module]
[Diagram showing slot 12 & orientation]
[Image showing -- readings on screen & app]