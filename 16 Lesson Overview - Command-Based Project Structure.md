# 16 Lesson Overview: Command-Based Project Structure

Branch: `lesson-16-reading-a-command-based-project`
Reading Page: [16 Reading Material: Command-Based Project Structure](<16 Reading Material - Command-Based Project Structure>)
Run: read the code, then use the VS Code WPILib command palette and choose `Build Robot Code`

## Vocabulary

- command-based: a common WPILib project style built around subsystems and commands
- architecture: the overall shape of the program and how its parts fit together
- binding: the connection between an input and a command

## Topics

- Recognize the standard shape of a command-based WPILib project.
- Connect subsystems, commands, bindings, and constants to one robot.
- Read the project as architecture, not just as isolated files.

## Read First

- `src/main/java/frc/robot/RobotContainer.java`
- `src/main/java/frc/robot/commands`
- `src/main/java/frc/robot/subsystems`
- `src/main/java/frc/robot/Constants.java`

## Questions to Answer

- Which classes own robot capabilities?
- Which classes describe actions?
- Where do controller bindings turn into scheduled commands?
