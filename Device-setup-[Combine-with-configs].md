There are two main methods of setting up (programming) a CM02, firstly via the Android app, and secondly by plugging a laptop into the USB C port on the CM02 Core board (the main circuit board) and communicating via a serial terminal.  The main method is via the app, but some debugging functions and new features may not be available in the app.

## USB
### Condition setpoint changes from an input
[Who would do this? Why is it a lone point?]
In cases where a condition setpoint must be changed from an input (for example a cycle timer length being changed from a touchscreen), this can be achieved by using input to condition setpoint mappings.  Care must be taken that a frequently changing input is not used, as changes more than once every few hours will prematurely wear out the CM02 memory.  For example, do not adjust a condition setpoint from a pH level, turbidity level, flow rate, or such, whereas this feature can be used for infrequently changing inputs such as user controls.
The serial commands available are as follows:
[Are these the serial commands?]
* Listing out existing mappings - print input to condition setpoint mappings
* Adding a new mapping - map input 123 to condition 456
* Deleting an existing mapping - delete mapping number 7