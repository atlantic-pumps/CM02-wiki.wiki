The CM02 Card Updater can be used to update any CM02 core or card to the latest firmware version.

Updating the CM02 core board can also be done via the [EnviroHub Installer app](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#firmware-updates).

<p align="center">
<img src="https://github.com/user-attachments/assets/9eb4f317-95fa-4323-9d1f-5f74af2c9f5d" width=25%>
</p>

## Setup
Requires:
* CM02 Card Updater
* Power supply - 65W 20V USB-C. (Power supply with lower power output or voltage is unsuitable.)

## Usage
The device uses a CM02 card socket and a latching slider to make contact with programming contacts on the CM02 card. The slider is latched and released by pushing it towards the CM02 card.

A power card & header cable are integrated to connect to CM02 core boards.

> [!WARNING]
> Do NOT disconnect / connect CM02 core or cards when the connecting sockets/cables are powered.

### Update a CM02 card
1. Connect power to the USB port at the side of the card updater. The display screen will start.
2. Retract the slider into the housing if the pins are extended out of the housing.
3. Insert a CM02 card into the socket on the top of the device. The card terminals should face towards you so that the 7x programming pads on the card face to the left.
4. Push the slider to latch it into position. 
5. Select `CM02 Card` then `Update card` on the screen.
6. The card update will begin. Status updates will display on screen and an update should take up to 60 seconds.
7. Push the slider to release the latch.
8. Remove the CM02 card

### Update a CM02 core
1. Connect power to the USB port at the side of the card updater. The display screen will start.
2. Connect the power card and header cable to the CM02 core. Similar to installing cards into the CM02, the cable of the power card should be towards the nearest edge of the core/enclosure.
3. On screen, select `CM02 Core` then `Start`. Status updates will display on screen and an update should take up to 60 seconds.
4. Once the update is complete, disconnect the CM02 core.
<p align="center">
<img src="https://github.com/user-attachments/assets/5b45da1e-3cd9-4a81-86d9-d7a5fd0b36ed" width=25%>
</p>

### Notes
* An internet connection is required. The device will prompt for WiFi details if it has not previously been connected to the network.
* Do not remove/insert cards during programming.
* If a card has not been initially programmed, it cannot be updated until programmed.