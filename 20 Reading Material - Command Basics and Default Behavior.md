# 20 Reading Material: Command Basics and Default Behavior

## Core Ideas

Commands are the action units of command-based FRC code. A subsystem represents a capability or resource. A command tells the robot to do something with that capability. This gives robot behavior names and boundaries instead of scattering action logic across the project.

Some commands do something short and finish. Others keep running until interrupted or until a condition changes. Commands are more than ordinary methods because they participate in the scheduler's ongoing control flow.

## Vocabulary

- command: a named robot action or behavior
- default command: the command that normally runs for a subsystem when nothing else is using it
- scheduler: the WPILib system that starts, runs, interrupts, and ends commands
- interruption: one command stopping because another command needs the same subsystem
- requirement: a claim that a command needs a particular subsystem while it runs

## Commands As Actions

A command gives an action a clear identity. Instead of hiding logic in many different places, the project can say "drive with joysticks," "run the intake until a sensor changes," or "spin up the shooter and wait until ready." Each of those behaviors can be represented as a command.

This is useful because many robot actions are not one-time events. Driving with joysticks is ongoing behavior. Running an intake until a sensor changes is ongoing behavior. Spinning up a shooter and then finishing when ready is ongoing behavior. Commands give those actions names and boundaries.

## Default Commands

A default command is the behavior a subsystem should normally perform when no other command is using it. This is especially useful in teleop. A drivetrain might normally respond to driver input. An arm might normally hold position. Those behaviors do not need to be restarted by hand every moment because the default command fills that role.

Default commands also work well with interruption. If another command temporarily needs the same subsystem, the default command pauses. When the other command ends, the default command can resume.

That pattern expresses an important question clearly: what should this subsystem usually be doing right now?

## Command Boundaries

Good commands usually have clear jobs. They should be understandable in terms of what they are trying to accomplish and which subsystems they need. If a command is doing many unrelated things, that is often a sign the design needs to be split into smaller pieces.

It is also useful to separate command logic from subsystem logic. A subsystem owns hardware and capability-specific state. A command tells the subsystem what action to perform. The boundary is not always perfectly sharp, but it is a strong design guide.

When this separation is clear, commands become easier to read, easier to test, and easier to combine into larger robot behaviors.
