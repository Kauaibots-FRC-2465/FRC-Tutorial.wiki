# 11 Lesson Overview: Mutability, Immutability, and Object Lifetime

Branch: `lesson-11-mutability-immutability-and-object-lifetime`
Reading Page: [11 Reading Material: Mutability, Immutability, and Object Lifetime](<11 Reading Material - Mutability, Immutability, and Object Lifetime>)
Run: use the VS Code WPILib command palette and choose `Test Robot Code`

## Vocabulary

- mutable: able to change after the object is created
- immutable: not able to change after the object is created
- aliasing: two variables pointing at the same mutable object
- object lifetime: how long an object exists before it can be discarded

## Topics

- See how shared mutable state creates surprises.
- Understand why immutable request objects are easier to reason about.
- Connect object lifetime to garbage collection at a practical level.

## Read First

- `src/main/java/frc/tutorial/foundation/MutableMatchState.java`
- `src/main/java/frc/tutorial/foundation/DriveCommandRequest.java`
- `src/test/java/frc/tutorial/foundation/MutabilityImmutabilityAndObjectLifetimeTest.java`

## Questions to Answer

- Which object changes after construction?
- Which object never changes?
- Why does aliasing matter when two variables point at the same mutable object?
