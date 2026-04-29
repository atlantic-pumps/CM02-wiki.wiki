> [!CAUTION]
> **DO NOT USE SENTEOS STATE MACHINES FEATURE UNTIL ADVISED OTHERWISE. 29/04/2026**

> [!NOTE]
> State machine viewing & editing on Senteos requires both the CM02 core board and 4G Module to be updated to April 2026 or later.

> [!NOTE]
> To view or edit state machines, a user must have Admin permissions.

The CM02 uses state machines to define its control logic. A state machine has a number of states in which outputs and variables are set to certain values, and conditions that trigger the transition between states. (Systems that do not control outputs i.e. monitoring-only do not require a state machine.)

In most cases, the [EnviroHub Installer App](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App) should be used to configure a device to a preset state machine. State machines can now also be viewed, as well as manually created and edited, via the Senteos Portal.

* [Update dose rate on a standard TU02](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-State-Machines#update-dose-rate-on-a-standard-tu02)
* [Update pH setpoint on a standard TU02](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-State-Machines#update-ph-setpoint-on-a-standard-tu02)

## View a state machine via Senteos
> [!CAUTION]
> **DO NOT USE SENTEOS STATE MACHINES FEATURE UNTIL ADVISED OTHERWISE. 29/04/2026**

On Senteos, the state machine will display blank until either:
* On the EnviroHub Installer App, any change is made to the state machine, e.g. a configurator is run, and then no further changes for 1 minute. The CM02 then sends this data to Senteos.
* On Senteos, any state machine edits are made and saved to the blank state machine.


1. Go to the Device page
2. Select the `Settings (gear)` icon
3. Select `State machines`.

<p align="center">
<img src="https://github.com/user-attachments/assets/c56a964c-fd68-480b-9776-3fc3efff4b8a" width=50%>
</p>

4. The state machine is shown.
<p align="center">
<img src="https://github.com/user-attachments/assets/b9bb2dcf-37b4-4746-8551-0dfc49ac5953" width=50%>
</p>

## Edit a state machine via Senteos
> [!CAUTION]
> **DO NOT USE SENTEOS STATE MACHINES FEATURE UNTIL ADVISED OTHERWISE. 29/04/2026**

> [!WARNING]
> Care must be taken when editing state machines, particularly on live devices. The state machine setup process will not verify for errors or conflicts in rules and conditions so unexpected behaviour may occur.

All values in the state machine can be edited:
* States and state machines can be renamed.
* Rules and conditions can be edited, including setpoints and parameters 
* New state machines can be created.

1. Open the state machine.
2. Select `Edit`, make the change then select `Save Configuration`.

<p align="center">
<img src="https://github.com/user-attachments/assets/b674cace-e4da-48ea-9bfa-88a9d48b175d" width=47%>
<img width=5%>
<img src="https://github.com/user-attachments/assets/b0206647-9b7e-4b55-9921-5b744920bced" width=39%>
</p>

### Device syncing
When any change is saved to the state machine on the Senteos Portal, the updated state machine is sent to the CM02. Once the CM02 is online and has applied the update successfully, it will send a confirmation back to the Senteos Portal.

The portal will show this as `Desired Config` and `Reported Config`:
* `Reported Config` is the last state machine confirmed to be running on the CM02.
* `Desired Config` is the last state machine instruction that was sent. The CM02 has not yet updated with this change if this is still showing.

The `Desired Config` will only show if it is different to the `Reported Config`.

<p align="center">
<img src="https://github.com/user-attachments/assets/73fa49df-9a61-4566-a936-8561550e2109" width=30%>
</p>

### Update dose rate on a standard TU02
The dose rates are set in the `Dosing` state machine as proportional constants in a PID rule.
1. Open the state machine.
2. Select `Edit`.
3. Expand `Dosing` then expand the `On` state.

<p align="center">
<img src="https://github.com/user-attachments/assets/b674cace-e4da-48ea-9bfa-88a9d48b175d" width=46%>
<img width=5%>
<img src="https://github.com/user-attachments/assets/a485371e-a571-4fdc-a2ae-48ba5766175b" width=41%>
</p>

4. `Rule 8` is the coagulant dose rate. `Rule 9` is the flocculant dose rate. To change the dose rate, update the `P-value`. **Do not change any other values.** (The `Peripheral serial` will differ from the values shown in the images.) Refer to this [dose rates page](https://github.com/atlantic-pumps/CM02-wiki/wiki/Senteos-Portal-Admin-%E2%80%90-Dose-Rate-Changes) for more info on units of the dose rate.

<p align="center">
<img src="https://github.com/user-attachments/assets/6739fe2a-cde8-4263-adcf-1add0bf5caee" width=30%>
<img width=5%>
<img src="https://github.com/user-attachments/assets/68b060ae-6e19-4217-b71c-ee5c8e7530de" width=30%>
</p>

5. Save the changes. The change will show as `Desired Config` until the CM02 confirms the change has been applied.

### Update pH setpoint on a standard TU02
The pH limits are set in the `Sparger` state machine.

* The pH level condition in the `On` state determines when sparging turns off. This pH value is the desired pH.
* The pH level condition in the `Off` state determines when sparging turns on. This is typically set pH0.5 higher than the desired pH value to prevent sparging rapidly switching on/off.

1. Open the state machine.
2. Select `Edit`.
3. Expand `Sparger` then expand the `On` state.
4. `Condition 10` is the desired pH level. Update the `Setpoint` to the desired value. **Do not change any other values.** (The `Peripheral serial` will differ from the value shown in the images.)

<p align="center">
<img src="https://github.com/user-attachments/assets/6c4632eb-49e3-48a5-99b0-8d1901799f70" width=45%>
<img width=5%>
<img src="https://github.com/user-attachments/assets/0603a675-b109-4aed-ad8b-e9e383e8981f" width=35%>
</p>

5. Expand `Sparger` then expand the `Off` state.
6. `Condition 7` is the pH at which sparging starts. The `Setpoint` should be set pH0.5 higher than the pH setpoint updated in the previous step. **Do not change any other values.** (The `Peripheral serial` will differ from the value shown in the images.)

<p align="center">
<img src="https://github.com/user-attachments/assets/f46d9957-f4f3-42b0-bdde-5109475aefc7" width=45%>
<img width=5%>
<img src="https://github.com/user-attachments/assets/cfb23994-6ca3-4f02-9271-56ee0433d454" width=35%>
</p>

7. Save the changes. The change will show as `Desired Config` until the CM02 confirms the change has been applied.