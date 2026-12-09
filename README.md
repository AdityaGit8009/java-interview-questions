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


## Interview follow-ups

### Which collection keeps unique tags in insertion order?

Use a LinkedHashSet. Adding an existing tag again leaves its original position intact.

### When would you choose a TreeMap for timestamps?

Its sorted keys support range queries and nearest-key lookups. Use a HashMap for exact-key lookups when order is irrelevant.

### Why can inserting into a LinkedList still take linear time?

Splicing at a known iterator position is cheap. Finding that position by index can require walking through the list.

### Does a hash collision overwrite another key?

Two unequal keys can share a hash. A map checks key equality to decide whether to replace a mapping.

### What distinguishes map from flatMap in a stream?

Use map to turn each order into its item list. Use flatMap with each list's stream to produce one stream of individual items.

### When does a stream filter run?

Intermediate operations are lazy. A terminal operation such as findFirst drives traversal and can stop after the first match.

### Can a stream serve two independent reports?

Create a fresh stream from the collection for each report or collect the intermediate result. A terminal operation consumes the stream.

### How would you count repeated words?

Use a map from word to frequency. For each word, call counts.merge(word, 1, Integer::sum). Decide first whether case differences should count.

## Further reading

[Java collections](https://dev.java/learn/api/collections-framework/) · [Java streams](https://dev.java/learn/api/streams/) · [Community interview discussion](https://www.reddit.com/r/interviewpreparations/comments/1rzpngh/citi_bank_karat_interview_for_java_role/)
