# 23 Lesson Overview: Sensors, Units, and Data Flow

Branch: `lesson-23-sensors-units-and-data-flow`
Reading Page: [23 Reading Material: Sensors, Units, and Data Flow](<23 Reading Material - Sensors, Units, and Data Flow>)
Run: use the VS Code WPILib command palette and choose `Test Robot Code` and `Simulate Robot Code`

## Vocabulary

- sensor: hardware that measures something about the robot or its environment
- unit: the measurement label attached to a value, such as meters, degrees, or seconds
- data flow: the path information takes through the program
- conversion: changing a value from one unit or representation into another

## Topics

- Replace raw doubles with typed distances and angles where that improves clarity.
- Follow data from IO to subsystem to dashboard.
- Understand why unit-aware code prevents easy mistakes.

## Read First

- `src/main/java/frc/robot/Constants.java`
- `src/main/java/frc/robot/io/ArmIO.java`
- `src/main/java/frc/robot/io/DriveIO.java`
- `src/main/java/frc/robot/subsystems/ArmSubsystem.java`
- `src/main/java/frc/robot/subsystems/DriveSubsystem.java`

## Questions to Answer

- Which values are now typed as distance or angle?
- Where are units converted for display?
- Why is unit information useful in autonomous code?
