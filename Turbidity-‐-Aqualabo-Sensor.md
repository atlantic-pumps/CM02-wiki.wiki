***
|||
| ---: | --- |
| **Component name** | Aqualabo turbidity sensor |
| **Function** | Turbidity measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/3256b76f-9658-4cf8-9663-d84df8c293a9" width=30%>
| **CM02 card required** | `CM02-Turbidity`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/c764b66d-f923-4343-b9e6-fddc4b00fea7" width=30%> |

***
## Summary
This will connect an Aqualabo turbidity sensor to the CM02 and give a reading in NTU.

## Wiring & setup instructions
> Disconnect power from the CM02 before inserting cards.

> Card must be inserted in correct orientation and location. See [____].
1. Feed the turbidity sensor cable through the appropriate gland in the CM02 enclosure.
2. Select a turbidity card (labelled `Turbidity-A`)
3. Connect the wires from the turbidity sensor into the terminals on the card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Wire colour | Terminal label|
| :---: | :---:|
| Red | Red |
| Green | Green |
| White | White |
| Black | Black |

4. Insulate or remove any exposed length of the metal stranded sheath to prevent shorting.
5. Insert the turbidity card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.  The Aqualabo turbidity sensor will be automatically detected and will start reading both turbidity and temperature. This will be displayed on the CM02 core board screen and in the app.

[Diagram showing card label]
[Diagram showing wiring]
[Image showing turbidity readings on screen & app]
![CM02 Turbidity card wiring](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/turbidity-aqualabo/card.png)