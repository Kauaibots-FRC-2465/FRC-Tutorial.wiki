# 26 Lesson Overview: Integrated Tutorial Robot

Branch: `lesson-26-integrated-tutorial-robot`
Reading Page: [26 Reading Material: Integrated Tutorial Robot](<26 Reading Material - Integrated Tutorial Robot>)
Run: use the VS Code WPILib command palette and choose `Test Robot Code` and `Simulate Robot Code`

## Vocabulary

- integration: making many project parts work together
- pure logic: code that makes decisions without talking directly to hardware
- safe modification: a change small enough that you can explain it and verify it

## Topics

- Read the whole tutorial project as one coherent system.
- Verify that the code still supports tests, fake IO, telemetry, commands, and simulation.
- Finish with a project shape you could realistically modify on a team.

## Read First

- [Course Map](Course-Map)
- `src/main/java/frc/robot`
- `src/test/java/frc/robot/telemetry/RobotStatusPublisherTest.java`

## Questions to Answer

- Which parts of the project are pure logic?
- Which parts talk to IO or simulation?
- Which pieces would you extend first for a new robot feature?

## Suggested Modification

If you want a concrete starting point for your "one safe change," try this: add a telemetry value to one subsystem that is not already published. Pick a subsystem you understand, identify one piece of internal state that is not currently visible on the dashboard, add a `SmartDashboard.putNumber` or equivalent call in that subsystem's `periodic` method, and verify it in simulation. Build and run the tests before and after to confirm nothing regressed.
