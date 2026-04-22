# 25 Lesson Overview: AI-Assisted Feature Design

Branch: `lesson-25-ai-assisted-feature-design`
Reading Page: [25 Reading Material: AI-Assisted Feature Design](<25 Reading Material - AI-Assisted Feature Design>)
Run: use the VS Code WPILib command palette and choose `Test Robot Code` and `Simulate Robot Code`

## Vocabulary

- prompt: the instructions you give to an AI system
- code review: reading code carefully and checking whether it is correct, clear, and well designed
- testability: how easy it is to verify behavior with tests or simulation

## Topics

- Use AI for a small, reviewable feature instead of an unbounded code dump.
- Review generated design choices against the existing project structure.
- Keep ownership, naming, and testability intact while adding a feature.

## Read First

- `src/main/java/frc/robot/telemetry/RobotStatusPublisher.java`
- [AI Prompting and Code Review Checklist](AI-Prompting-and-Code-Review-Checklist)

## Questions to Answer

- Why is this feature small enough to review carefully?
- Which existing subsystems does it depend on?
- What would make this feature lower quality if it came from AI?
