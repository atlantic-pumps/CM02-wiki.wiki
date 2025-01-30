> This feature is only available on CM02 with 4G Module cards purchased after 03/01/2024 and core firmware version 2.4 or above

The flow total for a flowmeter can be reset to zero on the Senteos Portal.

The feature must be created as an _action_ that the user triggers when required.

## Adding the flow total reset action
1. in to the admin side, click "Actions" on the left.  This will give you a list of existing actions.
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