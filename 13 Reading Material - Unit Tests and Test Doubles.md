# 13 Reading Material: Unit Tests and Test Doubles

## Core Ideas

Testing is a way of checking whether code behaves as expected. A unit test focuses on one small piece of behavior at a time. Tests are especially useful in robot programming because logic should be learnable and verifiable even when real hardware is unavailable.

Testing is not a separate advanced skill that comes after programming. It is part of thinking clearly about behavior. A good test asks a simple question: if these inputs and conditions are true, what result should happen?

Test doubles help when the real dependency is inconvenient, slow, or unavailable. A fake provider or fake IO object can stand in for real hardware so the test can focus on logic.

## Vocabulary

- unit test: an automated test of one small piece of behavior
- assertion: a check that compares actual results to expected results
- test double: a replacement used in a test instead of a real dependency
- fake: a working test replacement with simplified behavior
- deterministic: producing predictable results for the same inputs
- isolation: keeping a test focused on the specific behavior it is meant to check

## What a Unit Test Is For

A unit test does not prove that the entire robot project is perfect. It checks one small piece of behavior clearly and automatically. That small scope is what makes the test useful. If the test fails, the programmer has a narrower area to investigate. If it passes, the programmer has evidence that one known behavior still works as expected.

A test is an executable expectation. It does not just say, "I hope this works." It states a condition, runs the code, and checks the result. That makes assumptions visible and easier to discuss.

Unit tests are strongest when they are deterministic. If the same inputs always lead to the same results, then a failed test means something real changed or broke. Random or unstable tests are much less helpful because they damage trust in the testing process.

## Assertions and Behavior

Assertions are the heart of a test. They compare what the code actually did with what the programmer believes it should do. A good assertion is specific. It does not just check that "something happened." It checks the outcome that matters for the behavior under test.

Writing good assertions requires you to clarify the important result. Is the code returning the correct value? Choosing the correct mode? Publishing the correct state? Rejecting an invalid input? The better you can answer that question, the better the test will be.

Tests improve design thinking because they force the programmer to state what success looks like in a concrete way.

## Test Doubles

Many classes depend on things that are hard or unnecessary to use in a unit test. Real hardware is the obvious example in robotics. A test double replaces that dependency so the logic can still be exercised. A fake object may provide simplified but useful behavior. A stub may return fixed answers. The exact vocabulary matters less than the practical idea: the test uses a controlled replacement instead of the real thing.

This helps because the real dependency may be noisy, unavailable, or constantly changing. A fake dependency makes the inputs predictable. That lets the test focus on what the code under test is supposed to do with those inputs.

Code that depends on interfaces and providers is easier to test because the test can supply its own versions.

## What Tests Can and Cannot Do

Tests are powerful, but they are not magic. A passing unit test does not guarantee the entire program is correct. It guarantees only that the tested behavior matched the expectation in that test. Tests are evidence, not proof of perfection.

At the same time, that evidence is valuable. Tests catch regressions, document behavior, and support refactoring. If you change code and a previously passing test fails, that is a strong signal that something important changed.

Good engineering avoids two extremes: believing tests are unnecessary, and believing tests solve every problem.
