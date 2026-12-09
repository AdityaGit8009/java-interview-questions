# Java Interview Questions

## How do == and equals differ?

For object references, == checks whether both references point to the same object. equals can compare logical values when the class overrides it. For primitives, == compares values.

## Why override hashCode along with equals?

Equal objects must have the same hash code. Otherwise a HashMap lookup with an equivalent key can search the wrong bucket.

## What is the difference between overloading and overriding?

Overload selection uses the declared argument types at compile time. An overridden instance method is dispatched using the actual receiver at runtime.

## What does final mean for a reference?

The reference cannot be reassigned after initialization. The referenced object can still be mutable.

## When would you use try-with-resources?

Use it for AutoCloseable resources such as file streams. Java closes initialized resources in reverse declaration order when the block exits.

## Practice

Design an immutable key for a HashMap of students. Explain which fields determine equality and why changing one after insertion would break lookup.

