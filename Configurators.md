Configurators are automatic setup programmes for common CM02 applications.  They remove all current state machines, states, rules, conditions, and mappings, then set the new ones up as required, after scanning for the needed inputs and outputs.

### Configurator via USB
1. Plug a usb cable between a laptop and the USB C port on the main CM02 unit, below the screen.
2. Open a serial terminal programme capable of serial communication with 8 bits, no parity, one stop bit (for example the Arduino IDE serial monitor).
3. Type "help" and press enter.  The available commands will be shown, including the available configurator options such as "configure hl150".
4. Type the required command, e.g. "configure hl150" and press enter.  The CM02 will reply if it cannot find the required inputs and outputs, but otherwise will complete setup as necessary.

### Configurator via App