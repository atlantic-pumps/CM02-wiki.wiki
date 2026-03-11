> [!NOTE]
> This feature is only available with CM02.

Chemical dose rates can be remotely changed via the Senteos portal. This is controlled via an _Action_ which needs to be creating and configured to trigger a dose rate change.

The CM02 chemical doserate is proportional to other measured inputs  such as flowrate or turbidity. The doserate is adjusted by changing the proportional scaling factor that is applied to these measured inputs. 
The dose rate is a negative fluid proportion, so for example:

| Proportional factor | Dose ratio | Note | Example |
| :---: | :---: | --- | --- |
| -1 | 1:1 | Volume of chemical dosed is equal to the volume of water | 1m<sup>3</sup> chemical per 1m<sup>3</sup> infeed |
| -0.1| 10:1 | Volume of chemical dosed is 1/10th of the volume of water | 0.1m<sup>3</sup> chemical per 1m<sup>3</sup> infeed |
| -0.00005 | 20000:1 | 50 parts of chemical is dosed per million parts of water | 50ml chemical per 1m<sup>3</sup> infeed |

<details>
<summary> Why is the factor negative? </summary>
The dosing scaling factors are negative due to the PID algorithm that controls the dosing. A positive error above the target value requires a negative correction to reach the target but the dosing pump cannot receive a negative command input, so this inverts the control signal.
</details>

## Creating the dose rate action
Once logged in, you can proceed to adding an action which will trigger dose rate change.
1. Log into the Senteos Portal admin and select `Actions` on the left of the screen.  This displays a list of existing actions.
2. Select `Add Action` in the top right.
3. Select the EnviroHub number in the `Device` field e.g. `envirohub500`
4. Type `Coag dose rate` in the `Name` field or similar to reflect the purpose of the dose rate.
5. In the `Parameter serial` field type `RPP` followed by the rule number (found in the app). For example, on a CM02 configured to a TU02 setup, `RPP8` would be for coagulant dose rate change or `RPP9` for flocculant.
6. For `Type` select `Analogue`.
7. For `Input type` select `Number`.
8. Leave `Units` blank.
9. In `Authorised users` select the users who are permitted to change the dose rate. Any users not added here will see the action button greyed out on the device page.
10. In `Min value` enter a suitable maximum dose rate factor (all factors are negative so the lowest value is the maximum dose rate). For example -0.00005 would be a limit of 50ml / m3.
11. In `Max value` enter a suitable minimum dose rate factor. For example 0.0 would allow the dose rate to be reduced to zero.
12. In `Step` enter a suitable step size. For example 0.000001 would allow dose rate to be adjusted by one volumetric part per million.
12. Click `Save`.

Once the dose rate action has been created, this action will be shown in the `Actions` window of the Senteos Portal admin. The action will have the name that was assigned in the setup. A button or input option will now be displayed at the top of device page for the assigned device.

<p align="center">
<img src="https://github.com/user-attachments/assets/fed77cf8-c644-4ec7-988d-4ec5608895ea" width=60%>
</p>

## Editing the dose rate action
To edit the dose rate action, select `Actions` on the Senteos portal admin homepage and select the dose rate to be edited. Update the settings required and select `Save`.

## Triggering the dose rate action
The button or input option to trigger the action is displayed at the top of device page for the assigned device. Enter a new required dose rate in the action and select `Set`. This will send a command to the device to update the rule that controls dosing. When the device is next online, the device will carry out the requested action and display the current set level next to the input.

For unauthorised users, the input will be greyed out.