# 19 Lesson Overview: Subsystems and State Ownership

Branch: `lesson-19-subsystems-and-state-ownership`
Reading Page: [19 Reading Material: Subsystems and State Ownership](<19 Reading Material - Subsystems and State Ownership>)
Run: use the VS Code WPILib command palette and choose `Simulate Robot Code`

## Vocabulary

- state: the data an object or program is currently holding
- source of truth: the one place that should be trusted for a piece of information
- derived question: a question answered from other data, such as "is the arm at target?"

## Topics

- Treat subsystems as the source of truth for robot-facing state.
- Move derived questions such as "is at target" into the subsystem that owns the data.
- Reduce duplicated logic in commands and container code.

## Read First

- `src/main/java/frc/robot/subsystems/ArmSubsystem.java`
- `src/main/java/frc/robot/subsystems/DriveSubsystem.java`
- `src/main/java/frc/robot/subsystems/IntakeSubsystem.java`

## Questions to Answer

- Which class should decide whether the arm is at target?
- Which class should decide whether the intake is loaded?
- What becomes simpler when ownership is clear?
