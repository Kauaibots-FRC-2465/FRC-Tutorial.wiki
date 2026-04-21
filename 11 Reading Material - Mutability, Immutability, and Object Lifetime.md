# 11 Reading Material: Mutability, Immutability, and Object Lifetime

## Big Picture

Programs do not just store data. They also decide how that data is allowed to change. Some objects are mutable, which means their internal data can change after creation. Others are immutable, which means their meaningful contents stay fixed. This lesson explains why that distinction matters and how it connects to object lifetime and garbage collection.

You may first meet change only through variable reassignment. But object design adds a second layer: even if a reference stays the same, the object it refers to may or may not change internally. This is one reason `final` and immutability are not the same thing. A reference can remain fixed while the object behind it continues to change.

Understanding mutability is important because bugs often come from unexpected shared change. If two parts of the program are using the same mutable object, one part may change it in a way the other part did not expect. Immutability reduces that risk, but it is not always the right answer for every situation. You need a balanced, practical view.

## Key Terms

- mutable: able to change after creation
- immutable: not intended to change after creation
- aliasing: multiple references pointing to the same object
- object lifetime: how long an object continues to exist and be used
- garbage collection: Java's process for cleaning up objects that are no longer reachable
- allocation: creating a new object

## Mutable Objects

A mutable object can update its internal state over time. This is very common and often necessary. A stateful application object may need to track current readings. A data collector may need to store new samples. A long-running controller object may update progress information while it runs. Mutability is not bad. It is simply powerful, and power has to be managed carefully.

The danger of mutable objects appears when change is shared too widely. If many parts of the code can update the same object, it can become hard to tell where a surprising value came from. You should notice that mutability and access control are connected. If a mutable object exposes too much of itself, outside code may change it in ways the original class designer did not intend.

This is why clear ownership matters. Mutable state usually needs one main place responsible for maintaining it correctly. Without that boundary, the code becomes harder to reason about.

## Immutable Objects

An immutable object keeps its meaningful data fixed after creation. If the program needs a different value, it creates a different object rather than editing the old one. This style can make code easier to reason about because readers do not have to wonder whether some other line changed the object unexpectedly.

Strings are a common example you already know. Their text content does not change after creation. More generally, configuration-style objects and simple value objects are often good candidates for immutability. If the object's job is to represent a setting or a snapshot, immutability can make the design cleaner.

Immutability is helpful because it reduces surprise, but it is not free. Creating new objects instead of modifying old ones can be more verbose, and some parts of a real-time system naturally depend on mutable state. The goal is not to force immutability everywhere. The goal is to know when stable objects improve clarity.

## Aliasing and Shared Change

Aliasing happens when more than one reference points to the same object. This is not automatically a problem, but it becomes important when the object is mutable. If one reference changes the object, the other reference will observe that change too, because both names lead to the same underlying object.

A concrete example helps. Suppose two parts of your robot program both hold a reference to the same `MatchState` object. One part calls a method that updates the object's mode field to `"autonomous"`. The other part — which never called any update itself — now also sees `"autonomous"`, because both references point to the same underlying data. Neither part passed anything to the other. The state just changed without any explicit communication. This is not always wrong, but it should be intentional. When it is accidental, it is one of the harder categories of bugs to find because no single line of code looks incorrect in isolation.

Many beginner bugs come from forgetting this. You may think you made a copy of an object when you really copied only the reference. Or you may assume a helper method could not affect another part of the program, even though both parts share the same mutable object. Once you understand aliasing, these bugs become easier to predict.

The practical reading question is simple: is this object shared, and if so, who is allowed to change it?

## Object Lifetime and Garbage Collection

An object's lifetime is the span during which the program keeps using it. Some objects exist briefly and then disappear. Others live for most of the program. Java manages memory automatically through garbage collection, which means the programmer usually does not manually delete objects. When an object is no longer reachable from the live parts of the program, Java may reclaim its memory later.

You do not need a low-level memory-management course to use this well. The practical lesson is that object creation has a cost, object retention has a cost, and neither should be ignored. Most of the time, Java's automatic management is a benefit. But you should still be aware of when you are creating many short-lived objects and whether that is necessary.

In robot code, this matters because some code runs repeatedly. If a loop creates large amounts of unnecessary temporary data every cycle, that may create avoidable pressure on the runtime. The goal is not to become afraid of creating objects. The goal is to be intentional rather than careless.

There is a specific FRC concern here. In WPILib, periodic methods run approximately every 20 milliseconds — around 50 times per second. If those methods create new objects on every call without reusing them, Java has to collect and reclaim that memory repeatedly. That cleanup is not free, and in a real-time system it can interfere with timing. The practical habit is: objects that represent stable tools, configurations, or subsystem state belong in fields, created once and reused. Temporary objects created inside periodic methods should be avoided when the same result could come from a reusable field.

## Why This Matters For FRC

Robot code naturally mixes mutable and immutable ideas. Configuration values, preset objects, and measurement snapshots may be good candidates for immutability. Live measurements, updates from the environment, and progress information are often mutable. If you understand the difference, you can design cleaner boundaries and predict bugs more accurately.

This lesson also prepares you for later architecture topics. Fake IO, telemetry, and the later FRC framework lessons all depend on clear decisions about what should change, who should own that changing information, and how long particular objects should live.

## Before You Move On

- You should know the difference between mutable and immutable objects.
- You should understand that `final` and immutability are related but not identical ideas.
- You should know what aliasing is and why shared mutable objects can be risky.
- You should understand object lifetime and the basic role of garbage collection.
