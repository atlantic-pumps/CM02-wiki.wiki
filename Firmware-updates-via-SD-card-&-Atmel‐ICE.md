> [!NOTE]
> The recommended method to update the CM02 core firmware is via the [EnviroHub Installer app](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#firmware-updates) or a [card updater rig](https://github.com/atlantic-pumps/CM02-wiki/wiki/CM02-Card-Updater).

1. [Firmware update via SD card](https://github.com/atlantic-pumps/CM02-wiki/wiki/Firmware-updates-via-SD-card-&-Atmel%E2%80%90ICE#firmware-update-via-sd-card)
2. [Firmware update via Atmel-ICE](https://github.com/atlantic-pumps/CM02-wiki/wiki/Firmware-updates-via-SD-card-&-Atmel%E2%80%90ICE#firmware-update-via-atmel-ice)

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

### Firmware update via Atmel-ICE
> [!WARNING]
> Update via Atmel has been removed as of 29/07/2026

This method will update the CM02 core board bootloaders as well as the firmware.
1. Remove all cards from the CM02 apart from the power supply card.
2. Connect the `SAM` port on the Atmel-ICE to the 10 pin header on the CM02 core board (to the right of the USB connector).
3. Connect the Atmel-ICE to your computer using a micro USB-B lead which is capable of transferring data (not a charging only lead).
4. Connect power to the CM02.
5. Download the firmware update tool [here](https://github.com/user-attachments/files/24737226/CM02-ProgPencil-3.9.zip). This download is always the latest stable version.  It is advisable to re-download this every time it is needed to ensure the latest version is used.
6. Unzip the downloaded file.
7. In the unzipped folder, open and run the file named `run-this.exe`. (Select `More info` and `Run anyway` if popup window appear.)
8. The CM02 will shutdown whilst the update is in progress then restart after approximately 10 seconds.
9. Check that the firmware version displayed on the CM02 screen or in the app is now as expected. Then switch off the device once more to reinsert the cards.
10. Disconnect power whilst reinserting all cards and switch on the device.  The update is now complete.

<p align="center">
<img src="https://github.com/user-attachments/assets/f95511e0-67a2-408d-b4b8-56058116cb05" width=50%>
</p>