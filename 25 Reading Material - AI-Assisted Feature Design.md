# 25 Reading Material: AI-Assisted Feature Design

## Big Picture

AI can help you generate ideas, draft code, explain unfamiliar patterns, and compare design options. It can also create confusion if you treat confident output as proof that the code is good. This lesson is about using AI as a design assistant rather than as a substitute for understanding.

The most important rule is that generated code still has to be read, checked, and verified by humans. A program does not become trustworthy just because an AI wrote it smoothly. You should therefore approach AI the same way they would approach code from any outside source: with curiosity, but also with responsibility.

This lesson fits late in the course on purpose. By now you have enough background to ask stronger questions about architecture, state ownership, hardware boundaries, commands, testing, and simulation. That means AI can be used more productively.

## Key Terms

- prompt: the instruction given to the AI
- constraint: a rule or design requirement the generated code should follow
- review: reading code carefully to check whether it makes sense and is likely to work
- verification: checking behavior through build, tests, simulation, or observation
- architecture: the larger organization of the code and its responsibilities
- hallucination: output that sounds plausible but is incorrect or unsupported

## Prompting for Better Design

An AI prompt is more useful when it asks for structure, not just output. Instead of saying only "make a robot feature," you should learn to specify the boundaries you want. Which subsystem should own the state? Should the code use providers? Should fake IO be supported? Should the command be testable? These questions push the output toward better architecture.

This matters because vague prompts often produce vague code. Better prompts do not guarantee perfect code, but they do improve the starting point. Prompting is therefore partly a technical skill and partly a thinking skill. It forces you to say what good design should look like before the code appears.

## Review Before Trust

One dangerous habit is replacing understanding with trust. In plain language, that means believing code is good just because it sounds confident, looks organized, or compiles. You should fight that habit directly. Compiling is good. Clear naming is good. But neither one guarantees the logic or architecture is correct.

Review means reading the generated code carefully and asking concrete questions. Which class is responsible for this information? Are hardware boundaries clear? Is a value a snapshot or a live provider? Does the command require the right subsystem? Is the state duplicated in more than one place? These are design questions, not just syntax questions.

The goal of review is not to catch the AI "cheating." The goal is to make sure the team actually understands the code they are about to rely on.

## Verification After Review

Even code that seems reasonable on inspection should be verified. That may mean building it, running tests, checking telemetry, or launching simulation. Verification answers the question, "Does the code behave the way we think it does?" You should treat verification as required, not optional.

This is one of the clearest places where the whole course comes together. AI-assisted work still depends on reading skills, testing, simulation, and architecture judgment. In other words, AI changes the pace of writing, but it does not remove the need for engineering discipline.

## Why This Matters For FRC

FRC teams often work under time pressure. AI can help teams move faster, but speed without understanding is risky. Robots interact with hardware, safety boundaries, and changing match conditions. A team that accepts generated code without serious review may end up debugging more, not less.

Used well, however, AI can support you whether you already feel strong in programming or are still new to it. It can generate alternatives, explain patterns, and accelerate drafting while the humans stay responsible for quality and correctness. That is the course's intended use.

## A Worked Example

Here is a concrete starting point for this lesson. The tutorial robot does not track how many times the intake has been activated since the robot was enabled. Design and add that feature.

Before writing or prompting anything, think through the design yourself first. Which subsystem owns the intake state? Where does the count belong — in the subsystem, in a telemetry class, or somewhere else? Should the count be a field that gets incremented on each activation, or can it be derived from something already tracked? What fake IO behavior would let you write a test that confirms the count increments correctly without any hardware?

Write your answers down. Then prompt an AI tool with those constraints included: name the subsystem that should own the count, specify that fake IO must support the test, and ask for the change to be small enough that you can review every line.

After you receive the output, work through the review checklist. Does the generated code put the count in the right class? Is there any state that lives in the wrong place? Does the code build? Does the test you expected now exist and pass? Does the simulated dashboard show the count changing when you enable the robot and activate the intake?

This process — design first, prompt with constraints, review the output, verify with build and test — is the intended workflow for this lesson and for AI-assisted feature work in general.

## Before You Move On

- You should know that good prompts usually include design constraints, not just feature requests.
- You should understand that review means reading generated code carefully before trusting it.
- You should know that verification still matters even if the code looks good.
- You should understand that AI is a helper, not the authority on whether the code is correct.
