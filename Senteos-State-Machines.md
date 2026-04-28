A state machine is used to control any CM02 that updates system outputs based upon a system input. Systems that do not control outputs do not require a state machine.

A state machine has a number of states in which outputs and variables are set to certain values, and conditions that trigger the transition between states.\
The standard configurators in the EnviroHub Installer app are a shortcut that avoids the need to create a state machine manually. If the system is not a standard setup, an existing state machine can be modified or a new state machine created. For advanced systems, multiple state machines can be created on a single device and will run in parrallel. Cases where this may be useful include if a single CM02 is controlling two systems simultaneously.

> [!WARNING]
> Care must be taken when creating state machines, states, rules & conditions to ensure that the logic will function as intended. The state machine setup process will not verify for errors or conflicts in rules and conditions.