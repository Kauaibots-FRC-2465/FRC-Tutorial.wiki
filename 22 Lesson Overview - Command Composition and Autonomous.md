# 22 Lesson Overview: Command Composition and Autonomous

Branch: `lesson-22-command-composition-and-autonomous`
Reading Page: [22 Reading Material: Command Composition and Autonomous](<22 Reading Material - Command Composition and Autonomous>)
Run: use the VS Code WPILib command palette and choose `Simulate Robot Code`

## Vocabulary

- autonomous: the robot mode where the robot follows pre-planned actions without driver input
- sequence: commands that run one after another
- parallel: commands that run at the same time
- chooser: a dashboard tool that lets humans pick between options

## Topics

- Read composed autonomous routines.
- Understand sequence, deadline, timeout, and chooser-based selection.
- Connect small commands into a structured autonomous plan.

## Read First

- `src/main/java/frc/robot/commands/Autos.java`
- `src/main/java/frc/robot/RobotContainer.java`

## Questions to Answer

- What order does each autonomous routine follow?
- Which commands run together, and which wait for others?
- How does the chooser connect dashboard selection to the robot?
