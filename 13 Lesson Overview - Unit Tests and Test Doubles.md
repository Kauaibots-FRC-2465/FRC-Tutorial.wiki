# 13 Lesson Overview: Unit Tests and Test Doubles

Branch: `lesson-13-unit-tests-and-test-doubles`
Reading Page: [13 Reading Material: Unit Tests and Test Doubles](<13 Reading Material - Unit Tests and Test Doubles>)
Run: use the VS Code WPILib command palette and choose `Test Robot Code`

## Vocabulary

- unit test: a small automatic check of one behavior
- test double: a fake replacement for something real
- dependency: something one class needs in order to do its job

## Topics

- Treat tests as executable explanations of behavior.
- See how fake inputs remove the need for real hardware.
- Connect interface-based design to testability.

## Read First

- `src/test/java/frc/tutorial/foundation/FakeDriverInput.java`
- `src/test/java/frc/tutorial/foundation/UnitTestsAndTestDoublesTest.java`

## Questions to Answer

- What is the real dependency?
- What does the fake replace?
- Why is this test still useful even though it never touches a controller?
