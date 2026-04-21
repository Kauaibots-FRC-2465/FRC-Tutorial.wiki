# 20 Lesson Overview: Command Basics and Default Behavior

Branch: `lesson-20-commands-basics-and-default-behavior`
Reading Page: [20 Reading Material: Command Basics and Default Behavior](<20 Reading Material - Command Basics and Default Behavior>)
Run: use the VS Code WPILib command palette and choose `Simulate Robot Code`

## Vocabulary

- default command: the command a subsystem runs when no other command is using it
- deadband: a small input range treated as zero so tiny controller noise does not move the robot
- idle behavior: what the robot should do when no active input is asking for something else

## Topics

- Understand what a default command does.
- See how command code translates input into subsystem behavior.
- Recognize why deadbands and safe defaults matter.

## Read First

- `src/main/java/frc/robot/commands/DriveWithJoysticksCommand.java`
- `src/main/java/frc/robot/commands/IdleIntakeCommand.java`
- `src/main/java/frc/robot/RobotContainer.java`

## Questions to Answer

- Which command owns a subsystem when nothing else is happening?
- Why does the intake need an explicit idle behavior?
- What input cleanup happens before the drive subsystem sees a command?
