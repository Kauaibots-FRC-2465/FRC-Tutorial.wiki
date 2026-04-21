# When Something Goes Wrong

This page is available from the start of the course. You do not need to read every section now. Come back to it when you run into an error you do not understand.

## The Four Most Common Error Situations

### 1. The build failed and you see red errors

When `Build Robot Code` produces errors, look at the PROBLEMS panel in VS Code. It is usually in the bottom panel area. Each entry shows a file name, a line number, and a short description of what is wrong.

Start with the first error only. Later errors often cascade from the first one, so fixing it may resolve several problems at once. Read the description carefully. It usually names the thing that was missing or wrong: an unrecognized symbol, a missing semicolon, the wrong type used somewhere.

If the error message mentions a file you did not change, check whether the build was already failing before your edits. Switch to the correct branch, then immediately run `Build Robot Code` before touching anything. If it fails before your edits, the problem is not yours.

### 2. Tests ran but some failed

A test failure is not a crash. It means the code ran, but an automatic check found that the actual result differed from what the test expected. The test output usually shows which test failed and what the difference was, such as `expected: 2.0 but was: 0.5`.

Read the test name. It usually describes what behavior was being checked. Then find that test method in the file and read the check. Ask yourself: what would need to be true for that check to pass? What is the code actually doing instead?

A failing test is information, not an emergency. Work calmly.

### 3. The simulator launched but nothing visible is happening

First check that the simulator is actually running. Look at the bottom panel in VS Code for the WPILib task output. In most setups, that output appears in a terminal tab. If you do not see a line saying the robot is running or that WPILib has started, the launch may have failed. Read the task output for an error message.

If the simulator launched but dashboard values are not moving, the robot may be in Disabled mode. Use the simulated DriverStation (or the WPILib sim dashboard) to enable it. See [Using WPILib Simulation](Using-WPILib-Simulation) for a walkthrough of the simulation controls.

If you see a dashboard but no values are populating, the code that publishes them may not be running. Check that the correct lesson branch is active and that the build succeeded before launch.

### 4. VS Code shows warnings or red underlines but the build still passes

VS Code's editor and the Gradle build system sometimes disagree slightly. The editor may show a red underline while the actual build succeeds. This can happen after switching branches, after adding new files, or when the editor index is out of date. If the build and tests pass, the editor warning is usually not a problem. Try reloading the VS Code window. Press Ctrl+Shift+P, then choose "Developer: Reload Window" to force the editor to reindex the project.

## When the Branch Looks Wrong

If the code you are reading does not match the lesson, check the active branch first. Look at the branch name in the VS Code status bar at the bottom of the screen, or open Git Graph to see which branch is highlighted. If you are on the wrong branch, switch to the correct one. See Lesson 00 and the [Git and Gradle Cheat Sheet](Git-and-Gradle-Cheat-Sheet) for how to check and switch branches safely.

## When You Are Stuck

Before asking for help, try to describe the problem out loud or in writing. Include: what you were trying to do, what you expected to happen, what actually happened, and which branch you are on. Writing that down usually surfaces what you actually need to know, and it helps anyone helping you give a faster and more accurate answer.
