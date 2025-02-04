Regular updates are released to the hardware and firmware of the CM02 and the software of the Senteos portal.

The process to update firmware on the CM02 must be initiated by the user and is found below. Please contact Atlantic Pumps with enquiries regarding hardware upgrades. The Senteos portal will update automatically for all users.
>[!NOTE]
> The Updates Log can be found [here](https://github.com/user-attachments/assets/16edd02a-2861-406b-a998-ee2d5a0e459c)

## Firmware updates
The recommended method to update the firmware on the CM02 core board is via the Envirohub Installer app. This can be completed without opening the enclosure of the CM02.

For instances where this is not possible, such as the CM02 does not have a 4G card or working SIM card, firmware can also be updated via SD card.

To update the bootloaders as well as the firmware, an Atmel-ICE is required.

1. [Firmware update via the app](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#firmware-update-via-the-app)
2. [Firmware update via the SD card](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#firmware-update-via-sd-card)
3. [Firmware update via the Atmel-ICE](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#firmware-update-via-atmel-ice)

### Firmware update via the app
>[!NOTE]
> This method requires an Android device with Bluetooth.
1. Download and install the `Envirohub Installer` app from the Google PlayStore.
2. Open the app. It will ask for location permissions which are necessary to obtain Bluetooth permissions.  Location data is not tracked or recorded.
3. Check the CM02 to be updated has a 4G card inserted and wait until the CM02 has been powered up for at least 1 minute before continuing.
4. Select `Search`.  A list of CM02 devices within range should appear, labelled as `EHCM02-XXX` where `XXX` is the serial number of the CM02 device.
5. Select `Connect` and wait for up to 15 seconds for all peripheral data to appear on the screen.
6. Select the arrow to the right of `Firmware Version` and wait approximately 10 seconds for the `Latest firmware version` to display.
7. If the latest firmware version is newer than the current firmware version, an `Update` button will appear. 
>[!IMPORTANT]
> Do not press the `Update` button immediately. Wait at least 10 seconds after the `Update` button appears before selecting it.
8. Select `Update`. The app will not show any feedback, but the CM02 screen will display `Updating`.
9. Once the new firmware download is complete (approx 1 minute), the CM02 screen will display `Restart`.  Disconnect power from the CM02.
10. Remove all cards from the CM02 apart from the power supply and 4G cards, then power the device back up.
11. Check that the new firmware version is displaying on the CM02 screen and then switch off the device once more to reinsert the cards.
12. Reinsert all cards and switch on the device.  The update is now complete.

[diagram app screens][diagram firmware screen]

### Firmware update via SD card

1. Request the firmware file from Atlantic Pumps. Email design@atlantic-pumps.com
2. Switch off the CM02, slide the metal SD card cover to the right and remove the SD card.
3. Insert the SD card into a computer and move the firmware file onto it.  The firmware file must be named `CORE.bin`.
4. Eject the SD card from the computer and insert it into the CM02.  Slide the metal cover to the left to lock it in place.
5. Remove all cards apart from the power supply card, then power up the CM02. The CM02 will load the new programme as it starts.
6. Check that the version displayed on the CM02 screen (or on the app) is the correct version and then switch off the device once more to reinsert the cards.
7. Reinsert all cards and power the device back up.  The update is now complete.

<p align="center">
<img src="https://github.com/user-attachments/assets/21f6c9fb-a36d-4426-9a8b-b95963f8118f" width=50%>
</p>

[diagram firmware screen]

### Firmware update via Atmel-ICE
1. Remove all cards from the CM02 apart from the power supply card.
2. Connect the `SAM` port on the Atmel-ICE to the 10 pin header on the CM02 core board (to the right of the USB connector).
3. Connect the Atmel-ICE to your computer using a micro USB-B lead which is capable of transferring data (not a charging only lead).
4. Download the firmware update tool [here](https://github.com/user-attachments/files/18332311/CM02-ProgPencil-3.3.zip). This download is always the latest stable version.  It is advisable to re-download this every time it is needed to ensure the latest version is used.
5. Unzip the downloaded file.
6. In the unzipped folder, open and run the file named `run-this.exe`. (Select `More info` and `Run anyway` if popup window appear.)
8. The CM02 will shutdown whilst the update is in progress then restart after approximately 10 seconds.
9. Check that the firmware version displayed on the CM02 screen or in the app is now as expected. Then switch off the device once more to reinsert the cards.
10. Reinsert all cards and switch on the device.  The update is now complete.

<p align="center">
<img src="https://github.com/user-attachments/assets/f95511e0-67a2-408d-b4b8-56058116cb05" width=50%>
</p>

[diagram firmware screen]