# 17 Lesson Overview: Robot Lifecycle and Telemetry

Branch: `lesson-17-robot-lifecycle-and-telemetry`
Reading Page: [17 Reading Material: Robot Lifecycle and Telemetry](<17 Reading Material - Robot Lifecycle and Telemetry>)
Run: use the VS Code WPILib command palette and choose `Simulate Robot Code`

Before running the simulator for the first time, read [Using WPILib Simulation](Using-WPILib-Simulation) to understand what opens and how to enable the robot.

## Vocabulary

- lifecycle: the repeating pattern of methods WPILib runs while the robot is on
- mode: one of the robot's operating states, such as disabled, autonomous, or teleop
- telemetry: data published so humans can see what the robot is doing
- dashboard: the screen that displays robot data

## Topics

- Understand the major robot modes.
- Watch values move through dashboard and console output.
- Connect lifecycle methods to what the robot is doing in each mode.

## Read First

- `src/main/java/frc/robot/Robot.java`
- `src/main/java/frc/robot/subsystems/DriveSubsystem.java`
- `src/main/java/frc/robot/subsystems/ArmSubsystem.java`
- `src/main/java/frc/robot/subsystems/IntakeSubsystem.java`

## Questions to Answer

- Which methods run in every mode?
- Which values are published so humans can watch the robot?
- How do console messages and dashboard values help each other?
