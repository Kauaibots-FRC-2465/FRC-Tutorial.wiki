# 24 Lesson Overview: WPILib Simulation

Branch: `lesson-24-wpilib-simulation`
Reading Page: [24 Reading Material: WPILib Simulation](<24 Reading Material - WPILib Simulation>)
Run: use the VS Code WPILib command palette and choose `Simulate Robot Code`

## Vocabulary

- physics model: code that estimates how a mechanism moves in response to inputs
- `simulationPeriodic()`: a method WPILib calls during simulation so the program can update simulated hardware
- approximation: something close to reality but not identical to it

## Topics

- Compare fake IO with physics-based simulation.
- Understand what `simulationPeriodic()` is doing in this project.
- Watch drivetrain and arm state move through WPILib sim classes.

## Read First

- `src/main/java/frc/robot/io/DriveIOSim.java`
- `src/main/java/frc/robot/io/ArmIOSim.java`
- `src/main/java/frc/robot/Robot.java`
- `src/main/java/frc/robot/RobotContainer.java`

## Questions to Answer

- Which values are motor-like inputs?
- Which values are sensor-like outputs?
- Why is simulation still an approximation and not a guarantee?
