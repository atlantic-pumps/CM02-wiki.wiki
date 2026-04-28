> [!NOTE]
> State machine viewing & editing on Senteos requires both the CM02 core board and 4G Module to be updated to April 2026 or later.

A state machine is used to control any CM02 that updates system outputs based upon a system input. Systems that do not control outputs do not require a state machine.

A state machine has a number of states in which outputs and variables are set to certain values, and conditions that trigger the transition between states. In most cases, the [EnviroHub Installer App](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App) should be used to configure a device to a preset state machine. State machines can be viewed, as well as manually created and edited, via the EnviroHub Install App and via the Senteos Portal.

## View a state machine via Senteos
> [!NOTE]
> To view or edit state machines, a user must have Admin permissions.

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
> [!WARNING]
> Care must be taken when editing state machines, particularly on live devices. The state machine setup process will not verify for errors or conflicts in rules and conditions so unexpected behaviour may occur.

All values in the state machine can be edited:
* States and state machines can be renamed.
* Rules and conditions can be edited, including setpoints and parameters 
* New state machines can be recreated.

<p align="center">
<img src="https://github.com/user-attachments/assets/ad7f03db-f493-4d34-a5e4-facb4c03ee54" width=30%>
<img width=10%>
<img src="https://github.com/user-attachments/assets/74f9ae80-184a-4f5e-911b-d3ba0dd9e606" width=38%>
</p>

<p align="center">
<img src="https://github.com/user-attachments/assets/23e7bc72-a89d-4dd2-809d-3bfb4fe4b7fc" width=40%>
<img width=10%>
<img src="https://github.com/user-attachments/assets/982e81b4-5e50-4cd5-9171-e5fc4de79597" width=40%>
</p>

### Change a dose rate
### 