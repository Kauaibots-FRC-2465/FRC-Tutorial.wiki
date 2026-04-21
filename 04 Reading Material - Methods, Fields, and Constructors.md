# 04 Reading Material: Methods, Fields, and Constructors

## Core Ideas

Classes become useful when you understand three different roles inside them. Fields store information. Methods do work with that information. Constructors create new objects so those fields and methods can actually be used. These ideas sound basic, but they form the backbone of object-oriented Java.

A class is a blueprint. An object is one actual instance made from that blueprint. If a class describes a shooter preset, then one object might represent a close-shot preset and another object might represent a far-shot preset. The class defines what all presets have in common. Each object stores its own data.

## Vocabulary

- field: a variable that belongs to an object or class
- local variable: a variable that exists only inside one method or constructor
- method: a named block of code that does work or returns information
- parameter: an input value given to a method or constructor
- constructor: the code that runs when a new object is created
- initialization: putting an object into a usable starting state

## Fields: What the Object Knows

Fields represent the information that belongs to an object. If a class models a preset, its fields may store angle, speed, or label information. If a class models a sensor wrapper, its fields may store the latest reading or the hardware object it communicates with.

A field is different from a local variable. A local variable lives only inside a method or constructor. A field stays with the object and can be used again later. If a value still matters after the current method finishes, it probably belongs in a field rather than a local variable.

Fields are one of the main ways objects keep state over time. When you read a class, the fields tell you what that object remembers.

## Methods: What the Object Can Do

Methods describe behavior. A method may calculate a value, update a field, answer a question, or ask another object to perform work. Good methods have clear jobs.

Parameters let a method receive outside information. A method can combine its parameters with the object's fields to produce a result. This is what makes objects flexible. One object can respond to changing situations without forgetting what it already knows.

When you read a class, fields tell you what the object knows and methods tell you what the object can do. That separation makes larger programs much easier to understand.

## Constructors: How an Object Starts Life

A constructor runs when a new object is created. Its job is to give the object a valid starting state. That usually means storing required inputs in fields, setting defaults, and making sure the object is ready for normal use.

A constructor is not a general-purpose dumping ground for every kind of setup. Its first responsibility is narrow: create one valid object. If a constructor tries to do too many unrelated jobs, the class becomes harder to understand and harder to trust.

## Constructor Best Practices

The safest beginner rule is to keep constructors simple. A constructor should usually store required information, set local defaults, and stop. That keeps the beginning of the object's life easy to reason about.

Be careful about reaching outside the object while it is still being constructed. If a constructor starts calling deeply into other objects, registering itself with systems that are not fully ready, or depending on startup order that has not been guaranteed, the program can become fragile.

In robot code, this matters at startup. `Robot.java` creates a `RobotContainer`. `RobotContainer` creates subsystem objects. Subsystems may create IO or hardware objects. If one constructor tries to use another object before that object is fully ready, startup failures become hard to trace.

A strong beginner rule is this: inside a constructor, store what you are given as fields. Avoid complicated work with outside objects unless you are certain the order of construction is safe.

## When To Use Later Initialization

Sometimes a class really does need setup that depends on several objects already existing. In that case, a later `initialize()`, `configure()`, or similarly named setup step is often cleaner than doing everything inside the constructor.

This pattern separates "create the object" from "connect it to the rest of the system." That separation makes startup order easier to manage and makes constructor behavior easier to explain.

Constructors can absolutely receive other objects as parameters. That is normal. The key question is whether the constructor is merely storing those dependencies or trying to perform complicated work with them immediately. Storing is often fine. Reaching deeply into other objects during construction is where the risk usually begins.
