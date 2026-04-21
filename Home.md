# FRC Java Tutorial

This wiki supports a branch-based course for learning how to read, test, and modify FRC robot code in Java.

It is written for students who may be completely new to Java and new to robot code. Each lesson lives on its own Git branch. In this course, a branch is just a saved version of the project for one lesson. WPILib is the main software library used in FRC robot programs.

## How To Use The Course

Before starting, read the [Course Map](Course-Map) to understand the four phases of the course and where each lesson fits.

1. Clone the repository. Cloning means making your own copy of the project on your computer.
2. Open the VS Code Source Control view in the activity bar and use Git Graph or the branch picker to switch to the branch for the lesson you want. That branch is the saved version of the code for that lesson.
3. Read the matching wiki page.
4. Run the project with the steps listed on that page.
5. Make small changes and check the result before moving on.

If something fails or behaves unexpectedly, see [When Something Goes Wrong](When-Something-Goes-Wrong) for a guide to the most common error situations.

## Course Structure

- Tools and workflow come first, so students can actually open and run the lessons.
- Java reading foundations come next, so the syntax is less mysterious.
- Gradle and Git basics are taught before team work depends on them.
- Lessons `00` through `15` are the Java-first block of the course.
- The first intentionally FRC-specific framework lesson is `Lesson-16`.
- WPILib and command-based robot structure come after students can already read Java. Command-based is a common WPILib project style built around subsystems and commands.
- Fake IO and simulation come before any real robot is required.
- AI-assisted design comes near the end, after students can check code carefully and explain what it does.

## Core Tools

- Source Control view: the Git view in the VS Code activity bar.
- Git Graph: the branch and history viewer used in this course.
- Branch picker: the VS Code control that lets you switch to a different lesson branch.
- `Ctrl+Shift+P`: open the VS Code command palette.
- `WPILib: Open WPILib Command Palette`: open the list of WPILib actions in VS Code.
- `Build Robot Code`: check whether the code can be turned into a program successfully.
- `Test Robot Code`: run small automatic checks called tests.
- `Simulate Robot Code`: run the robot code on your computer without a real robot.

## Main Reference Pages

- [Course Map](Course-Map) — four-phase course structure; read this first
- [Glossary](Glossary-Java-and-FRC) — definitions for every key term used in the course
- [Git and Gradle Cheat Sheet](Git-and-Gradle-Cheat-Sheet) — quick reference for commands and tools
- [AI Prompting and Code Review Checklist](AI-Prompting-and-Code-Review-Checklist) — for Lessons 25–26
- [When Something Goes Wrong](When-Something-Goes-Wrong) — troubleshooting guide for build, test, and simulation errors
- [Using WPILib Simulation](Using-WPILib-Simulation) — how to start the simulator and interact with it (read before Lesson 17)

Each lesson has two pages in the wiki menu:
- `01 Lesson Overview: ...`: the short guide page for that lesson
- `01 Reading Material: ...`: the longer student reading page for that lesson

The number comes first so the two pages for one lesson stay together in the menu. The visible labels use a colon in the page heading and sidebar, while the underlying filenames use a Windows-safe dash.

## Lessons

- [00 Lesson Overview: Tooling and Course Workflow](<00 Lesson Overview - Tooling and Course Workflow>)
- [00 Reading Material: Tooling and Course Workflow](<00 Reading Material - Tooling and Course Workflow>)
- [01 Lesson Overview: Java Program Structure and Project Layout](<01 Lesson Overview - Java Program Structure and Project Layout>)
- [01 Reading Material: Java Program Structure and Project Layout](<01 Reading Material - Java Program Structure and Project Layout>)
- [02 Lesson Overview: Values, Variables, and Primitives](<02 Lesson Overview - Values, Variables, and Primitives>)
- [02 Reading Material: Values, Variables, and Primitives](<02 Reading Material - Values, Variables, and Primitives>)
- [03 Lesson Overview: Reference Types, Wrappers, and Strings](<03 Lesson Overview - Reference Types, Wrappers, and Strings>)
- [03 Reading Material: Reference Types, Wrappers, and Strings](<03 Reading Material - Reference Types, Wrappers, and Strings>)
- [04 Lesson Overview: Methods, Fields, and Constructors](<04 Lesson Overview - Methods, Fields, and Constructors>)
- [04 Reading Material: Methods, Fields, and Constructors](<04 Reading Material - Methods, Fields, and Constructors>)
- [05 Lesson Overview: Control Flow and Tracing](<05 Lesson Overview - Control Flow and Tracing>)
- [05 Reading Material: Control Flow and Tracing](<05 Reading Material - Control Flow and Tracing>)
- [06 Lesson Overview: Static, Final, Enums, and Constants](<06 Lesson Overview - Static, Final, Enums, and Constants>)
- [06 Reading Material: Static, Final, Enums, and Constants](<06 Reading Material - Static, Final, Enums, and Constants>)
- [07 Lesson Overview: Arrays, Lists, and Maps](<07 Lesson Overview - Arrays, Lists, and Maps>)
- [07 Reading Material: Arrays, Lists, and Maps](<07 Reading Material - Arrays, Lists, and Maps>)
- [08 Lesson Overview: Generics and Common Type Patterns](<08 Lesson Overview - Generics and Common Type Patterns>)
- [08 Reading Material: Generics and Common Type Patterns](<08 Reading Material - Generics and Common Type Patterns>)
- [09 Lesson Overview: Interfaces, Access, and Composition](<09 Lesson Overview - Interfaces, Access, and Composition>)
- [09 Reading Material: Interfaces, Access, and Composition](<09 Reading Material - Interfaces, Access, and Composition>)
- [10 Lesson Overview: Lambdas, Method References, and Providers](<10 Lesson Overview - Lambdas, Method References, and Providers>)
- [10 Reading Material: Lambdas, Method References, and Providers](<10 Reading Material - Lambdas, Method References, and Providers>)
- [11 Lesson Overview: Mutability, Immutability, and Object Lifetime](<11 Lesson Overview - Mutability, Immutability, and Object Lifetime>)
- [11 Reading Material: Mutability, Immutability, and Object Lifetime](<11 Reading Material - Mutability, Immutability, and Object Lifetime>)
- [12 Lesson Overview: Errors and Debugging Output](<12 Lesson Overview - Errors and Debugging Output>)
- [12 Reading Material: Errors and Debugging Output](<12 Reading Material - Errors and Debugging Output>)
- [13 Lesson Overview: Unit Tests and Test Doubles](<13 Lesson Overview - Unit Tests and Test Doubles>)
- [13 Reading Material: Unit Tests and Test Doubles](<13 Reading Material - Unit Tests and Test Doubles>)
- [14 Lesson Overview: Gradle and How Projects Run](<14 Lesson Overview - Gradle and How Projects Run>)
- [14 Reading Material: Gradle and How Projects Run](<14 Reading Material - Gradle and How Projects Run>)
- [15 Lesson Overview: Git for Working Programmers](<15 Lesson Overview - Git for Working Programmers>)
- [15 Reading Material: Git for Working Programmers](<15 Reading Material - Git for Working Programmers>)
- [16 Lesson Overview: Command-Based Project Structure](<16 Lesson Overview - Command-Based Project Structure>)
- [16 Reading Material: Command-Based Project Structure](<16 Reading Material - Command-Based Project Structure>)
- [17 Lesson Overview: Robot Lifecycle and Telemetry](<17 Lesson Overview - Robot Lifecycle and Telemetry>)
- [17 Reading Material: Robot Lifecycle and Telemetry](<17 Reading Material - Robot Lifecycle and Telemetry>)
- [18 Lesson Overview: Fake IO and Hardware Boundaries](<18 Lesson Overview - Fake IO and Hardware Boundaries>)
- [18 Reading Material: Fake IO and Hardware Boundaries](<18 Reading Material - Fake IO and Hardware Boundaries>)
- [19 Lesson Overview: Subsystems and State Ownership](<19 Lesson Overview - Subsystems and State Ownership>)
- [19 Reading Material: Subsystems and State Ownership](<19 Reading Material - Subsystems and State Ownership>)
- [20 Lesson Overview: Command Basics and Default Behavior](<20 Lesson Overview - Command Basics and Default Behavior>)
- [20 Reading Material: Command Basics and Default Behavior](<20 Reading Material - Command Basics and Default Behavior>)
- [21 Lesson Overview: Triggers, Scheduler, and Requirements](<21 Lesson Overview - Triggers, Scheduler, and Requirements>)
- [21 Reading Material: Triggers, Scheduler, and Requirements](<21 Reading Material - Triggers, Scheduler, and Requirements>)
- [22 Lesson Overview: Command Composition and Autonomous](<22 Lesson Overview - Command Composition and Autonomous>)
- [22 Reading Material: Command Composition and Autonomous](<22 Reading Material - Command Composition and Autonomous>)
- [23 Lesson Overview: Sensors, Units, and Data Flow](<23 Lesson Overview - Sensors, Units, and Data Flow>)
- [23 Reading Material: Sensors, Units, and Data Flow](<23 Reading Material - Sensors, Units, and Data Flow>)
- [24 Lesson Overview: WPILib Simulation](<24 Lesson Overview - WPILib Simulation>)
- [24 Reading Material: WPILib Simulation](<24 Reading Material - WPILib Simulation>)
- [25 Lesson Overview: AI-Assisted Feature Design](<25 Lesson Overview - AI-Assisted Feature Design>)
- [25 Reading Material: AI-Assisted Feature Design](<25 Reading Material - AI-Assisted Feature Design>)
- [26 Lesson Overview: Integrated Tutorial Robot](<26 Lesson Overview - Integrated Tutorial Robot>)
- [26 Reading Material: Integrated Tutorial Robot](<26 Reading Material - Integrated Tutorial Robot>)

