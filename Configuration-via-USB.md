The [EnviroHub Installer app](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App) is the recommended method to configure a CM02. Where this option is not possible, configuration via USB-C is an alternative option.

> [!WARNING]
> Disconnect power whilst installing cards

All the required cards for a system type must be inserted into the CM02 before the device can be configured. Refer to information on the [CM02 card pages]() for instructions on the orientation and location of these cards.

Select Configurators.
A list of available system types will be displayed. Select Apply.
The CM02 will check that all the required cards are inserted. If all cards are confirmed present, all existing rules and states will be reset and the system configured to this new system type. A confirmation message will be displayed. If not all required cards are found, the configuration will cancel and return to the device homepage.

> [!Note]
> Cards can be installed in any card slot (apart from the [4G module]()) but must orientated correctly. The terminals on the card should be directed towards the nearest edge of the enclosure. The CM02 will not be damaged if a card is inserted incorrectly but the card will not function.

If the required cards are already installed in the CM02 core board:
1. Connect power to the CM02.
2. Connect a USB cable between a laptop and the USB-C port on the CM02 core board located below the screen.
3. Open a serial terminal programme such as the Arduino IDE serial monitor. Set the serial communication to 8 bits, no parity with one stop bit if not already set.
4. In the serial monitor, type `help` and press `Enter`.  The available commands will be displayed, including the available system types that can be configured such as `configure hl150`.
4. Type the required command (e.g. `configure hl150`) and press `Enter`.  The device will check that all required cards are installed. Once confirmed, all settings on the CM02 will be reset and the device will be configured to the new system type. A confirmation message will be displayed. If not all required cards are installed, an error message will be displayed.

<p align="center">
<img src="https://github.com/user-attachments/assets/27b79ef7-222d-48e6-855c-1cf93971db53" width=50%>
</p>