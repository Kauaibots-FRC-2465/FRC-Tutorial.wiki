# 09 Lesson Overview: Interfaces, Access, and Composition

Branch: `lesson-09-interfaces-access-and-composition`
Reading Page: [09 Reading Material: Interfaces, Access, and Composition](<09 Reading Material - Interfaces, Access, and Composition>)
Run: use the VS Code WPILib command palette and choose `Test Robot Code`

## Vocabulary

- interface: a Java type that says what methods must exist, without storing the full implementation
- access modifier: a Java keyword such as `public` or `private` that controls who can use something
- composition: building a class by having it use another class
- inheritance: building a class by extending another class

## Topics

- Read an interface as a contract.
- Understand composition as "one class uses another" instead of inheritance by default.
- See why robot code often depends on abstractions instead of one concrete class.

## Read First

- `src/main/java/frc/tutorial/foundation/DriverInput.java`
- `src/main/java/frc/tutorial/foundation/FixedDriverInput.java`
- `src/main/java/frc/tutorial/foundation/DriveRequestCalculator.java`
- `src/test/java/frc/tutorial/foundation/InterfacesAccessAndCompositionTest.java`

## Questions to Answer

- Which class owns the calculation?
- Which class supplies the data?
- Why is the calculator easier to test because it depends on an interface?
