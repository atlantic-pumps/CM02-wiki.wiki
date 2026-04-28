> [!NOTE]
> State machine viewing & editing on Senteos requires both the CM02 core board and 4G Module to be updated to April 2026 or later.

A state machine is used to control any CM02 that updates system outputs based upon a system input. Systems that do not control outputs do not require a state machine.

A state machine has a number of states in which outputs and variables are set to certain values, and conditions that trigger the transition between states. In most cases, the [EnviroHub Installer App](https://github.com/atlantic-pumps/CM02-wiki/wiki/EnviroHub-Installer-App) should be used to configure a device to a preset state machine. State machines can be viewed, as well as manually created and edited, via the EnviroHub Install App and via the Senteos Portal.

> [!WARNING]
> Care must be taken when creating state machines, states, rules & conditions to ensure that the logic will function as intended. The state machine setup process will not verify for errors or conflicts in rules and conditions.


## View & edit via Senteos
> [!NOTE]
> To view or edit state machines, a user must have Admin permissions.

1. Go to the Device page
2. Select the `Settings (gear)` icon
3. Select `State machines`.
<img width="3500" height="2125" alt="SenteosStateMach1" s />

<p align="center">
<img src="https://github.com/user-attachments/assets/c56a964c-fd68-480b-9776-3fc3efff4b8a" width=50%>
</p>