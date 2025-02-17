The [EnviroHub Installer app](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App) is the recommended method to configure a CM02. Where this option is not possible, configuration via USB-C is an alternative option.

> [!WARNING]
> Disconnect power whilst installing cards

All the required cards for a system type must be inserted into the CM02 before the device can be configured. Refer to information on the [CM02 card pages](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#available-inputs--outputs) for instructions on the orientation and location of these cards.

1. Connect power to the CM02.
2. Connect a USB cable between a laptop and the USB-C port on the CM02 core board located below the screen.
3. Open a serial terminal programme such as the Arduino IDE serial monitor. Set the serial communication to 8 bits, no parity with one stop bit if not already set.
4. In the serial monitor, type `help` and press `Enter`.  The available commands will be displayed, including the available system types that can be configured such as `configure hl150`.
4. Type the required command (e.g. `configure hl150`) and press `Enter`.  The device will check that all required cards are installed. Once confirmed, all settings on the CM02 will be reset and the device will be configured to the new system type. A confirmation message will be displayed. If not all required cards are installed, an error message will be displayed.

<p align="center">
<img src="https://github.com/user-attachments/assets/27b79ef7-222d-48e6-855c-1cf93971db53" width=50%>
</p>