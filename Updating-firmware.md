## Updating firmware on the main (Core) board
There are three methods of updating the firmware on CM02 main (Core) boards:
1. Via the app - this is the standard method.
2. Via SD card - for instance if the CM02 does not have a 4G card, or does not have a working SIM card.
3. Using an Atmel-ICE - in addition to a normal update, this also updates both bootloaders used by the CM02.
### Via the app
This method can only be carried out using an Android device with Bluetooth.
1. Search for "envirohub installer" on PlayStore, then download & install.
2. Open the app, it will ask for location permissions, which is necessary to obtain Bluetooth permissions.  We do not collect or track location data.
3. Ensure the CM02 you wish to update has a 4G card in, and that the CM02 has been powered up for at least 1 minute.
4. Press "Search" - a list of CM02 devices within range should appear, labelled as "EHCM02-XXX" where XXX is the serial number of the CM02 device.
5. Press "Connect" and wait for up to 15 seconds for all peripheral data to appear on the app.
6. Select the arrow to the right of "Firmware Version", then wait approximately 10 seconds for the "Latest firmware version" to show.
7. If the latest firmware version is greater than the current firmware version, an update button will appear - do not press this immediately.
8. At least 10 seconds after the "update" button has appeared this can be selected.  The app will not show any feedback, but the CM02 screen will display "updating".
9. Once the new firmware download is complete (approx 1 minute), the CM02 screen will say "restart".  The device can now be powered down.
10. Remove all cards from the CM02 apart from the power supply and 4G cards, then power the device back up.
11. Ensure that the new firmware version is displaying on the CM02 screen, then turn the device off once more to reinsert the cards.
12. Reinsert all cards and power the device back up.  The update is now complete.
#### EnviroHub serial numbers 501 - 520 inclusive
1. Do this
2. Do that
3. Do the other
### EnviroHub serial numbers up to and including 500, and 521 onwards
1. Do something
2. Do something else
3. Do something else again