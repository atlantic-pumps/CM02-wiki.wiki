> [!NOTE]
> **Version 1 will soon be replaced to rectify reliability issues with internal mechanisms.**

The CM02 Card Updater is used to update any CM02 card to the latest firmware version.

To update the CM02 core board, the [EnviroHub Installer app](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#firmware-updates) should be used instead.

<p align="center">
<img src="https://github.com/user-attachments/assets/ef7982ec-9a0a-4b9c-9337-078c9c748338" width=31%>
<img width=10%>
<img src="https://github.com/user-attachments/assets/5b62238c-0e1b-4a57-bd69-490e8b45f8c6" width=45%>
</p>

## Setup
Requires:
* CM02 Card Updater
* Power supply - 65W 20V USB-C. (Power supply with lower power output or voltage is unsuitable.)
* Desktop companion app for PC.

## Usage
**Summary: Connect the app, open the drawer, insert a card & press update.**

1. Connect power to the USB port at the rear of the card updater. Open the app on your computer.
2. The app will connect via Bluetooth to the Card Updater. It will continue retrying until connected.
3. The app will prompt for WiFi details if the device has not previously been connected to the network.
4. Once connected, select `Open` to open the drawer.
5. Insert a CM02 card into the cutout in the drawer. Only gentle pressure should be needed without force. Check the card is seated flat.
6. Select `Update card`.
7. The drawer will close and the card update will begin. Status updates will display on screen.
8. An update should take about 30 seconds. The drawer will reopen once complete and the card can be removed. Details on power consumption and serial numbers will display on screen.
9. Insert a new card to update or select `Close and Finish` to close the drawer.


### Notes
* If a card has not been initially programmed, it cannot be updated until programmed. The app will highlight if an unprogrammed card is detected.
* If bluetooth connection is lost, the desktop app will attempt to reconnect.
* Check no other Bluetooth devices are connected to your PC.