Flow totaliser zeroing from the Senteos portal is a CM02 feature which was brought out with 4G cards purchased after 3rd October 2024, and firmware version 2.4 or greater on the core board.  The user input must first be setup, and then can be triggered as and when necessary.

## Logging In - Admin
1. Go to https://api.senteosengine.com/admin/login
2. Enter your username and password (same as for the user portal https://senteosengine.com)
3. Click the settings cog on the left, this will take you to another login page (for the admin side).
4. Enter the same username and password again, this should then display a page titled "XYZ Company Administration".

## Adding The "Action"
Once logged in, you can proceed to adding an "Action" which will trigger flow zeroing.
1. After logging in to the admin side, click "Actions" on the left.  This will give you a list of existing actions.
2. Select "Add Action" in the top right.
3. Select the EnviroHub number in the "Device" field, e.g. envirohub500
4. Type "Flow zero" or simmilar in the "Name" field.
5. In the "Parameter serial" field type "TRS" followed by the flow total parameter serial number (found in the app), e.g. "TRS123" for flow total with serial number 123 (00123).
6. For "Type" select "Digital".
7. For "Input type" select "Boolean".
8. Leave "Units" blank.
9. In "Authorised users" select the users who are permitted to zero the flow total.
10. Click "Save".

## Triggering The "Action"
Now when viewing the device on the portal, the "Actions" window at the top will display a switch labelled "Flow zero".  If you are an authorised user, this switch will not be greyed out.  Switching the switch to the on position then pressing "Set" will send a command to the device to zero the flow.  Next time the device is online (typically immediately) the device will carry out the requested action (zeroing the flow) then set the portal switch back to off.