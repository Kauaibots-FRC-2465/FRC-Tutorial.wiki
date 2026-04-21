# 26 Reading Material: Integrated Tutorial Robot

## Big Picture

This final reading is about integration. By now you have studied many topics separately: Java values, objects, collections, providers, tests, subsystems, commands, simulation, and more. The integrated tutorial robot exists to show how those ideas cooperate in one coherent project.

Integration matters because real robot programming is not done one topic at a time. A single feature may involve object design, command scheduling, telemetry, fake IO, state ownership, and Git history all at once. You should therefore use this final lesson to practice seeing the whole system, not just isolated parts.

This is also the point where you should begin to notice that reading skill and writing skill are connected. You who can read the whole project clearly is much more prepared to change it safely.

## Key Terms

- integration: combining multiple ideas or components into one working system
- system boundary: the line between one major responsibility area and another
- modification strategy: a plan for changing code safely
- regression: a working behavior that accidentally breaks after a change
- verification path: the set of checks used to confirm a change worked
- architecture review: stepping back to judge whether the whole design still makes sense

## Seeing the Whole Project

You should now be able to read a robot project at several levels. At the top level, you can identify the major classes and their roles. At the middle level, you can trace how subsystems, commands, providers, and telemetry connect. At the detailed level, you can read methods, fields, constructors, and data flow. Integration means moving between those levels without getting lost.

This is one of the most important growth markers in programming. Beginners often see only isolated statements. As you develop, you begin to see systems: what depends on what, where information lives, what actions are coordinated by the scheduler, and how one design choice affects many files.

## How To Modify a Project Safely

A good modification strategy starts by identifying where the change belongs. Is this a subsystem responsibility change, a command behavior change, a provider wiring change, or a telemetry change? Once that is clear, you can make a smaller and more focused edit.

A useful first modification to try: pick one subsystem in the project and add a telemetry value that is not currently being published. Find one piece of internal state — a target position, an accumulated count, a calculated value — that would be useful to observe. Add one dashboard publish call in that subsystem's `periodic` method. Build the project, run the tests to confirm nothing regressed, then launch simulation and verify the value appears on the dashboard. The whole change should touch one method and one line. That scope is intentional: a one-line addition is something you can explain fully, and a regression from it is easy to find and reverse.

After the edit, you should follow a verification path. Build the project. Run the tests that matter. Use simulation or fake IO if appropriate. Check visible telemetry or console output. The point is to confirm not only that the code compiles, but that the intended behavior and surrounding behavior still make sense.

This process helps prevent regressions. A regression is when previously working behavior breaks because of a new change. Strong you are not the ones who never create regressions. They are the ones who notice and correct regressions systematically.

## How the Course Topics Fit Together

Values and types help you read the data. Objects, fields, methods, and constructors help you understand class structure. Collections, generics, interfaces, and providers help you understand reusable patterns and boundaries. Mutability and state ownership help you reason about changing information. Commands, subsystems, triggers, and the scheduler explain robot behavior over time. Tests, fake IO, telemetry, and simulation explain how to verify that behavior. Git and Gradle explain how the project is organized and maintained.

In other words, the course is not a pile of unrelated lessons. It is one connected model of how to understand and work on robot software. This final lesson should make that connection visible.

## What You Should Be Able To Do Now

You should be able to open the correct branch, find the important files, read the structure of a basic command-based project, and explain what several major classes are responsible for. They should be able to trace a behavior path from input to command to subsystem effect. They should also be able to make modest changes safely and verify those changes using the tools from the course.

That does not mean you are now a fully independent lead programmer. It means you have the foundation needed to contribute meaningfully, keep learning, and ask good questions. That is a strong and realistic goal for an honors-level introductory course.

## Why This Matters For FRC

During build season, you will be most useful when you can understand a codebase quickly, make safe changes, and explain your reasoning to teammates. The integrated tutorial robot is a practice environment for exactly those skills. It is not only a final example. It is a model of how the pieces of robot software fit together under real team conditions.

If you can read and reason at this level, you are much more likely to become an effective contributor on a robot programming team, even before you feel expert.

## Before You Move On

- You should be able to describe how the course topics connect inside one project.
- You should know how to plan a focused code change and verify it systematically.
- You should understand what a regression is and how to guard against it.
- You should be able to explain why being able to read a full robot project is a major programming skill.
