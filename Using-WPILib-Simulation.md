# Using WPILib Simulation

This page explains how to start the simulator, what opens when you do, and how to interact with it. Read this before Lesson 17. It covers the tools, not the robot code concepts. Those are in the lesson itself.

## Starting the Simulator

In VS Code, open the WPILib command palette with `Ctrl+Shift+P` and choose `WPILib: Open WPILib Command Palette`. Then choose `Simulate Robot Code`. Gradle will build the project first. If the build succeeds, the robot program launches on your computer.

Several windows may open automatically. If they do not appear, check the bottom panel in VS Code for the WPILib task output. In most setups, that output appears in a terminal tab. A successful launch usually prints a line confirming the robot is running.

## What Opens

**Glass** is the WPILib simulation dashboard. It shows NetworkTables data, widget panels, and other robot state. It opens automatically in most WPILib simulation setups. If it does not appear, look for it in the Windows taskbar.

**The simulated DriverStation panel** controls the robot's mode. It appears inside Glass or as part of the simulation interface depending on your WPILib version. You will use it to enable and disable the robot and switch between modes.

**The VS Code terminal tab** continues to show robot log output. Console messages from the robot code appear there.

## Enabling the Robot

When the simulation first starts, the robot is in Disabled mode. Most interesting behavior requires the robot to be enabled.

In the Glass window, find the Robot State section. It shows buttons or a dropdown for Disabled, Teleop, Autonomous, and Test modes. Select Teleop (or the mode the lesson describes) and then click Enable. The robot will start running its teleop periodic methods.

If you do not see the Robot State controls in Glass, check that Glass is fully loaded and not still initializing.

## Reading Dashboard Values

Telemetry values published by the robot code appear in the NetworkTables section of Glass. You can expand the table entries to see individual key-value pairs. If a lesson tells you to watch a particular value — for example, the arm angle or the intake state — find it in the NetworkTables tree.

Some lessons may also direct you to watch console output in the VS Code terminal tab alongside dashboard values.

## Stopping the Simulator

You can stop the simulation by closing the Glass window, or by going back to VS Code and stopping the task in the terminal panel. The robot program stops immediately.

## If the Simulation Crashes or Freezes

If the robot program crashes immediately after launch, check the WPILib task output in the bottom panel for an exception or error message. A common cause is a constructor calling hardware setup before the simulation environment is ready. That error will have a stack trace pointing to a specific file and line.

If Glass opens but the robot code never seems to run, confirm the build succeeded before launch and that you are on the correct lesson branch.

For general error help, see [When Something Goes Wrong](When-Something-Goes-Wrong).
