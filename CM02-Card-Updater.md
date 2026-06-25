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

## Usage
The device uses pogo pins on a latching slider to make contact with programming contact on the CM02 card.
The slider is latched and released by pushing it towards the CM02 card. 

[!WARNING]
>> The pogo pins are delicate and should be treated carefully. To protect them, the slider should be retracted into the housing at all times when not in use.


1. Connect power to the USB port at the side of the card updater. The display screen will start.
2. The device will prompt for WiFi details if it has not previously been connected to the network.
3. Retract the slider into the housing if the pins are extended out of the housing.
4. Insert a CM02 card. The terminals should face towards you so that the 7x programming pads on the card face the slider.
5. Push the slider to latch it into position. 
6. Select `Update card` on the screen.
7. The card update will begin. Status updates will display on screen and an update should take about 10 seconds.
9. Push the slider to release the latch.
10. Remove the CM02 card



### Notes
* If a card has not been initially programmed, it cannot be updated until programmed.
* An internet connection is required.