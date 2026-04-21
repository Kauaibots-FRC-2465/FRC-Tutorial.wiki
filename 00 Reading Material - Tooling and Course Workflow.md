# 00 Reading Material: Tooling and Course Workflow

## Big Picture

Before you can learn Java or robot programming, you need to know how to open the project, switch to the correct lesson, and run the code safely. That may sound simple, but it matters a lot. If you do not know whether you are looking at the right branch, whether the project built successfully, or whether the simulator is still using old code, then even good programming ideas become confusing. The first job of this course is to make the learning environment predictable.

This course uses one Git repository with many lesson branches. A repository is the full project and its saved history. A branch is one version of that project. In this course, a branch is usually a checkpoint for one lesson. When you switch branches, you are not opening a different folder. You are telling Git to replace the current project files with a different saved version. That is why branch switching is so important. If the wrong branch is open, you may be reading the wrong code and draw the wrong conclusion.

The main tool you will use is VS Code with the WPILib extension. VS Code is the editor. WPILib adds FRC-specific commands so you can build, test, simulate, and deploy robot projects. The Source Control view and Git Graph are the course tools for Git. You do not need to use command-line Git for normal class work. What you do need is a calm, repeatable routine for checking which branch is active, switching branches, and seeing whether you have changed any files.

## Key Terms

- repository: the whole project plus its saved history
- branch: one saved line of development in a repository
- clone: making a copy of a repository on your computer
- build: turning source code into a program and checking whether it compiles
- test: running automatic checks that compare actual behavior to expected behavior
- simulation: running robot code on a computer without a real robot

## The Course Workflow

Most lessons in this course follow the same sequence. First, switch to the correct lesson branch. Second, read the lesson guide and the longer reading page. Third, run the lesson in the way that page recommends. Sometimes that means building the code. Sometimes it means running tests. Later in the course, it may mean launching the simulator. Only after the starting point works should you begin making changes.

That order is important because it answers a basic question before you edit anything: "Did this project already work before I touched it?" If the answer is yes, then a new problem probably came from the new change. If the answer is no, then you have learned something valuable too: the branch may not be the right one, the project may not have loaded correctly, or the build may have failed before your own edits started. This is a simple habit, but it saves a lot of time.

You should also get used to making small changes instead of large ones. If one small edit breaks the build, the cause is usually easy to find. If ten edits happen at once, the cause becomes harder to track down. Good programmers are not people who never make mistakes. Good programmers are people who make mistakes in a way that is easy to investigate and correct.

## What the Main Tools Actually Do

The Source Control view shows whether files have changed. That matters because you may switch branches, edit a file, forget about the edit, and then be surprised later when Git says the working tree is not clean. Git Graph gives a picture of branches and commits. It helps you see that a branch is not magic. It is simply a named point in the project's history. The branch picker in VS Code is the fast way to move from one lesson snapshot to another.

The WPILib command palette is the safer way to run FRC project tasks in this course. Behind each command is a tool called Gradle. Gradle is the program that compiles your code, runs your tests, and packages the output into a deployable program. You do not run Gradle directly. Instead, the WPILib command palette runs it for you. `Build Robot Code` asks Gradle to compile. `Test Robot Code` asks it to compile and then run all the test files. `Simulate Robot Code` compiles and starts the robot program on your computer. You do not need to know how Gradle works internally yet — that is covered in Lesson 14. You only need to know what result each command is supposed to produce and how to tell whether it succeeded.

You should learn to watch for clear signals after running a command. A successful build usually ends without compile errors. A successful test run reports that tests passed. A successful simulation launches the robot program and keeps it running until you stop it. Looking for those outcomes trains you to connect an action with an expected result instead of clicking commands mechanically.

## Good Habits From Day One

One important habit is checking the active branch before reading or editing code. Another is reading the output after a build or test instead of immediately closing it. You should also learn to stop and reset your thinking when the environment behaves differently than expected. Sometimes the problem is not the code concept in the lesson. Sometimes the real issue is that the wrong branch is open, the simulator is still running old code, or a local file changed the project state.

Another good habit is asking simple process questions early. "Am I on the right branch?" "Did the build pass before I changed anything?" "Did I run the lesson the way the page told me to?" Those are strong questions, not weak ones. Programming often feels hard because several small misunderstandings stack on top of each other. Process habits help remove those misunderstandings before they grow.

## Before You Switch Branches

Switching lesson branches is one of the most common things you will do in this course. It is also one of the places where confusion can build up if you skip a small step.

When you switch branches, Git replaces the project files with the saved version of the other branch. If you have changed files since the last commit, Git will warn you that you have uncommitted changes. You have two options.

If you want to keep the changes you made, do not commit them directly on the lesson branch. First create your own branch from the current lesson branch in Git Graph or from the branch picker, switch to that new branch, and then commit your work there. That keeps the course lesson branches as clean checkpoints and gives you a safe place to save your own progress.

If you want to discard the changes and start fresh, right-click the changed files in the Source Control view and choose "Discard Changes," or use "Discard All Changes" from the three-dot menu. This throws away local edits and returns the files to their last committed state. Be careful: discarded changes cannot be recovered from the project history.

The [Git and Gradle Cheat Sheet](Git-and-Gradle-Cheat-Sheet) shows where to find these controls. Make it a habit to check the Source Control view before switching branches. The lesson takes two seconds. Recovering from an accidental discard does not.

## Why This Matters For FRC

FRC programming is not only about writing code. It is also about running, checking, testing, simulating, and revising code under time pressure. During build season, you will often have limited time with the robot. That means a lot of learning and debugging has to happen away from the machine. If you can open a branch, build a project, run tests, and launch simulation confidently, you can keep learning even when the robot is not available.

The same habits also help teamwork. If everyone on the team understands what a branch is, what it means for the code to build, and how to tell whether a lesson starts from a clean state, then conversations become clearer. You can explain not just what they changed, but where they were working and how they checked that it behaved correctly.

## Before You Move On

- You should know what a repository, branch, build, test, and simulation are.
- You should understand why each lesson starts by switching to the correct branch and running the project before editing it.
- You should be comfortable using VS Code Source Control, Git Graph, and the WPILib command palette as the main course tools.
