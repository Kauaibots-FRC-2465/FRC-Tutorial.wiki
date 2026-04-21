# 21 Lesson Overview: Triggers, Scheduler, and Requirements

Branch: `lesson-21-triggers-scheduler-and-requirements`
Reading Page: [21 Reading Material: Triggers, Scheduler, and Requirements](<21 Reading Material - Triggers, Scheduler, and Requirements>)
Run: use the VS Code WPILib command palette and choose `Simulate Robot Code`

## Vocabulary

- trigger: a condition that starts or stops commands when it changes
- scheduler: the WPILib system that starts commands, runs them, and prevents conflicts
- requirement: a rule saying which subsystem a command needs to control
- interrupt: stopping a running command because another command needs the same subsystem or the trigger changed

## Topics

- See how triggers schedule and interrupt commands.
- Understand subsystem requirements as a conflict-resolution rule.
- Observe command lifecycle messages in the console.

## Read First

- `src/main/java/frc/robot/Robot.java`
- `src/main/java/frc/robot/RobotContainer.java`
- `src/main/java/frc/robot/commands/NudgeArmCommand.java`

## Questions to Answer

- Which commands require the arm subsystem?
- What happens when two arm commands compete?
- What do the initialize, interrupt, and finish messages tell you?
