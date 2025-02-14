> [!NOTE]
> This feature is only available with CM02 using 4G Module cards purchased after 03/01/2024 and core firmware version 2.4 or above.

The total flow recorded by a flowmeter can be reset to zero on the Senteos Portal. This is controlled via an action which must be created and configured before it can trigger a reset of the flow total.

## Creating the flow total reset action
1. Log into the Senteos Portal admin and select `Actions` on the left of the screen.  This displays a list of existing actions.
2. Select `Add Action` in the top right.
3. Select the EnviroHub number in the `Device` field e.g. `envirohub500`
4. Type `Flow zero` in the `Name` field or similar to reflect the purpose of the action.
5. In the `Parameter serial` field type, `TRS` followed by the flow total parameter serial identifier (found in the [EnviroHub Installer app](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App#device-homescreen)) For example `TRS123` for a flow total with serial identifier `123` (`00123`).
6. For `Type` select `Digital`.
7. For `Input type` select `Boolean`.
8. Leave `Units` blank.
9. In `Authorised users` select the users who are permitted to reset the flow total to zero.
10. Click `Save`.

<p align="center">
<img src="https://github.com/user-attachments/assets/fed77cf8-c644-4ec7-988d-4ec5608895ea" width=60%>
</p>

## Editing the dose rate action
To edit the dose rate action, select `Actions` on the Senteos portal admin homepage and select the dose rate to be edited. Update the settings required and select `Save`.

## Triggering the dose rate action
Once the dose rate action has been created, this action will be shown in the `Actions` window of the Senteos Portal admin. The action will have the name that was assigned in the setup.

To update the dose rate, enter a new required dose rate in the action and select `Set`. This will send a command to the device to update the rule that controls dosing. When the device is next online, the device will carry out the requested action and display the current set level next to the input.

For unauthorised users, the input will be greyed out.

## Triggering the zero flow action
Once the dose rate action has been created, this action will be shown in the `Actions` window of the Senteos Portal admin. The action will have the name that was assigned in the setup. This will send a command to the device to zero the flow. When the device is next online (typically immediately), the device will carry out the requested action and then return the portal switch to the `off` position.

[image action button]