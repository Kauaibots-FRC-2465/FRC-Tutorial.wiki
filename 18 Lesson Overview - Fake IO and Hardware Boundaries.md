# 18 Lesson Overview: Fake IO and Hardware Boundaries

Branch: `lesson-18-fake-io-and-hardware-boundaries`
Reading Page: [18 Reading Material: Fake IO and Hardware Boundaries](<18 Reading Material - Fake IO and Hardware Boundaries>)
Run: use the VS Code WPILib command palette and choose `Simulate Robot Code`

## Vocabulary

- IO: short for input and output, meaning the code that talks to hardware
- hardware boundary: the line between robot logic and hardware-specific code
- fake IO: a non-hardware version of an IO class used for testing or simulation

## Topics

- Separate robot logic from hardware-like behavior.
- Understand why IO interfaces make laptop development possible.
- Use dashboard controls to drive the robot without a real controller.

## Read First

- `src/main/java/frc/robot/io`
- `src/main/java/frc/robot/controls`
- `src/main/java/frc/robot/RobotContainer.java`

## Questions to Answer

- Which classes define the boundary between logic and hardware?
- Which classes fake that boundary?
- Why is this easier to test and teach than direct hardware calls everywhere?
