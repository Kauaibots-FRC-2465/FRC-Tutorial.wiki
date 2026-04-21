# 24 Reading Material: WPILib Simulation

## Core Ideas

Simulation lets you run robot code on a computer without a real robot. That is extremely valuable for learning, testing, and demonstrating behavior. But simulation is not one single magic feature. It is a structured environment where the robot program, simulated devices, and sometimes simple physics models interact.

Connect simulation to the earlier fake-IO discussion. Fake IO and simulation solve related problems, but they are not identical. Fake IO is a deliberately simplified replacement. Simulation aims to model behavior more like a running robot environment. Both are useful, and each has strengths.

The main goal is to make simulation feel understandable. You should know what it is doing, what kinds of results to expect, and what its limits are.

## Vocabulary

- simulation: running robot code in a computer-based stand-in for the robot environment
- sim model: code that approximates how a mechanism or device behaves
- `simulationPeriodic()`: a method used to update simulation-specific behavior
- fake IO: a simplified replacement, often used for teaching or testing
- fidelity: how closely a model matches real-world behavior
- dashboard feedback: visible information published while the simulation runs

## What Simulation Is Doing

In simulation, the robot code still runs as code. Commands schedule, subsystems update, telemetry publishes, and control logic executes. The difference is that the program is interacting with simulated inputs and outputs instead of the real robot hardware. That gives you a chance to observe behavior without deploying to a robot.

Some simulation setups are very simple. Others use mechanism or drivetrain simulation helpers to estimate how a system would move based on commands. Full physics expertise is not required here. You only need to understand that the program is receiving and producing values inside a modeled environment rather than a physical one.

## Simulation Versus Fake IO

Fake IO is usually designed for simple, controlled behavior. It often answers questions like "What output did the code request?" or "How does this logic react if the sensor suddenly changes?" Simulation often goes a step further by connecting outputs to modeled changes over time. For example, motor commands may affect a simulated position or velocity, which then affects the next sensor reading.

You should not view one as better than the other in every situation. Fake IO is great for teaching and focused logic checks. Simulation is great for observing a more connected running system. The course uses both because they solve slightly different problems.

## What You Should Look For

When simulation runs, you should look for clear evidence that the project is behaving as expected. Does the simulation start cleanly? Do dashboard values update? Do fake or simulated sensor values change in the expected direction? Does the command flow appear to match the lesson?

The point is not merely that a window opened. The point is whether the running system produces meaningful visible behavior. You should treat simulation as an observation tool, not just a launch step.

## Limits of Simulation

Simulation is useful, but it is still a model. A model can leave things out. It may not reproduce mechanical friction accurately, electrical brownouts, noisy sensors, or wiring mistakes. You should not assume that simulation success guarantees perfect hardware success. It provides evidence, not certainty.

At the same time, these limits do not make simulation weak. Simulation is valuable because it makes many design and logic questions testable much earlier and much more safely than waiting for hardware alone.
