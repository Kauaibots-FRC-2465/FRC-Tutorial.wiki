# 10 Lesson Overview: Lambdas, Method References, and Providers

Branch: `lesson-10-lambdas-method-references-and-providers`
Reading Page: [10 Reading Material: Lambdas, Method References, and Providers](<10 Reading Material - Lambdas, Method References, and Providers>)
Run: use the VS Code WPILib command palette and choose `Test Robot Code`

## Vocabulary

- lambda: a short way to write a small piece of behavior inline
- method reference: a short way to point at an existing method
- provider: code that gives you the current value when you ask for it

## Topics

- Read lambdas and method references without freezing on the syntax.
- Understand a provider as "ask for the current value when needed."
- Connect providers to controller input, chooser values, and state queries.

## Read First

- `src/main/java/frc/tutorial/foundation/ProviderDrivenShooter.java`
- `src/main/java/frc/tutorial/foundation/ReadyState.java`
- `src/test/java/frc/tutorial/foundation/LambdasMethodReferencesAndProvidersTest.java`

## Questions to Answer

- Which values are stored directly?
- Which values are looked up later through a provider?
- Why does delayed lookup matter in robot code?
