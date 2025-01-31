>[!NOTE]
> The Updates Log can be found [here](https://github.com/user-attachments/assets/16edd02a-2861-406b-a998-ee2d5a0e459c)



## Updating firmware on the core board
There are three methods of updating the firmware on CM02 main (Core) boards:
1. [Via the app](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#via-the-app) - this is the standard method.
2. [Via SD card](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#via-sd-card) - for instance if the CM02 does not have a 4G card, or does not have a working SIM card.
3. [Using an Atmel-ICE](https://github.com/atlantic-pumps/CM02-wiki/wiki/Updating-firmware#atmel-ice) - in addition to a normal update, this also updates both bootloaders used by the CM02.

### Via the app
>[!NOTE]
> This method can only be carried out using an Android device with Bluetooth.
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
### Via SD card
1. Request firmware file from Atlantic Pumps - design@atlantic-pumps.com
2. Turn the CM02 off, slide the metal SD card cover to the right, and remove the SD card.
3. Put the SD card into a computer, and move the firmware file onto it.  Ensure that the firmware file is named "CORE.bin".
4. Eject the SD card from the computer and put it into the CM02.  Slide the metal cover to the left to lock it in place.
5. Remove all cards apart from the power supply card, then power up the CM0w.  As it starts up it will load the new programme.
6. Ensure that the version displayed on the CM02 screen (or on the app) is the correct version, then turn the device off once more to reinsert the cards.
7. Reinsert all cards and power the device back up.  The update is now complete.
### Atmel-ICE
1. Remove all cards from the CM02 apart from the power supply card.
2. Connect the "SAM" port on the Atmel-ICE to the 10 pin header on the CM02 core board (to the right of the USB connector).
3. Connect the Atmel-ICE to your computer using a micro USB-B lead which is capable of transferring data (not a charging only lead).
4. Download the firmware update tool [here](https://github.com/user-attachments/files/18332311/CM02-ProgPencil-3.3.zip) this download is always the latest stable version.  It is advisable to re-download just before using to ensure you have the latest version.
5. Unzip the downloaded file.
6. In the unzipped folder find the file called "run-this.exe" and double click it.
7. You may have to select "More info" and "Run anyway", depending on your computer settings.
8. The CM02 will shutdown whilst the update is in progress, then after approximately 10 seconds will restart.
9. Ensure that the firmware version is now as expected (displayed on the CM02 screen or in the app), then turn off the device once more to reinsert the cards.
10. Reinsert all cards and power the device back up.  The update is now complete.