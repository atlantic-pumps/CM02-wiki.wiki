# Setup process
> [!WARNING]
> Disconnect power whilst installing cards

Each input/output card is identified by the card name printed onto the circuit board.
1. Remove the cover of the CM02 enclosure.
2. Insert the cards required for the application into the main board. Refer to the information below on the position in which to install each card.

Note: Cards must installed in the correct orientation. The CM02 will not be damaged if a card is inserted incorrectly, but it will not function correctly until corrected.
3. Configure the system type via the installer app.

## Setup via the App
....

## Setup via USB
1. [Connect power?] Connect a USB cable between a laptop and the USB-C port on the main CM02 board, below the screen.
2. Open a serial terminal programme capable of serial communication with 8 bits, no parity, one stop bit (for example the Arduino IDE serial monitor).
3. In the serial monitor, type `help` and press `Enter`.  The available commands will be displayed, including the available configurator options such as `configure hl150`.
4. Type the required command (e.g. `configure hl150`) and press `Enter`.  If the CM02 cannot find the required inputs and outputs this will displayed. Otherwise will complete setup as necessary
[Success message?]

<p align="center">
<img src="https://github.com/user-attachments/assets/27b79ef7-222d-48e6-855c-1cf93971db53" width=50%>
</p>


# other info...
* Configurators explained
* Setting custom rules & custom system setup. Card order for custom system.