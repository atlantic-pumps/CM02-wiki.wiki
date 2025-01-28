[Inside Senteos]

Chemical dose rates can be remotely changed from the online Senteos portal.  The CM02 doses chemical in proportion to other inputs (flow, turbidity, etc.), so the proportional factor is the number which must be changed.  The dose rate is a negative fluid proportion, so for example:
[data table]
* A proportional factor of -1 would dose as much chemical as the water to be dosed, i.e. a ratio of 1:1
* A proportional factor of -0.1 would dose 1/10th chemical compared to the water to be dosed, i.e. a ratio of 10:1
* A proportional factor of -0.00005 would dose 50 parts of chemical to every million parts of water to be dosed
[note]
The reason they are negative is that the dosing is controlled with a PID loop with a target of zero, so a positive flow of water to be dosed (positive error) would normally need negative correction to reach the target, but the dosing pump obviously needs a command > zero, so this inverts the control.

## [how to edit dose rate]
## Logging In - Admin
1. Go to https://api.senteosengine.com/admin/login
2. Enter your username and password (same as for the user portal https://senteosengine.com)
3. Click the settings cog on the left, this will take you to another login page (for the admin side).
4. Enter the same username and password again, this should then display a page titled "XYZ Company Administration".

## Adding The "Action"
Once logged in, you can proceed to adding an "Action" which will trigger dose rate change.
1. After logging in to the admin side, click "Actions" on the left.  This will give you a list of existing actions.
2. Select "Add Action" in the top right.
3. Select the EnviroHub number in the "Device" field, e.g. envirohub500
4. Type "Coag dose rate" or simmilar in the "Name" field.
5. In the "Parameter serial" field type "RPP" followed by the rule number (found in the app), e.g. "RPP8" for a cogulant dose rate change on a TU02 style setup, or "RPP9" for flocculant.
6. For "Type" select "Analogue".
7. For "Input type" select "Number".
8. Leave "Units" blank.
9. In "Authorised users" select the users who are permitted to change the dose rate.
10. In "Min value" put a suitable maximum dose rate (as it's negative), for example -0.00005 for limiting to 50ml / m3.
11. In "Max value" put a suitable minimum dose rate (as it's negative), for example 0.0 for allowing to turn dosing down to zero.
12. In "Step" put a suitable step size, e.g. 0.000001 (one volumetric part per million).
12. Click "Save".

## Triggering The "Action"
Now when viewing the device on the portal, the "Actions" window at the top will display an input labelled "Coag dose rate" or similar.  If you are an authorised user, this input will not be greyed out.  Entering a new required dose rate then pressing "Set" will send a command to the device to update the rule controlling dosing.  Next time the device is online (typically immediately) the device will carry out the requested action then display the current set level next to the input.