# ThreadSafeInfiniteIterator

`guru.nicks.commons.designpattern.iterator.ThreadSafeInfiniteIterator` — module `commons-design-patterns`.

Wrapper over an `Iterable` that cycles through its items forever: when the current iterator is exhausted, `Iterable.iterator()` is called again, restarting from the first item. Use it for round-robin distribution (endpoints, workers, colors) shared between threads — thread safety is guaranteed at the cost of a lock-related speed penalty.

## Overview

- `hasNext()` is always `true` — unless the source reported no items at construction time, in which case it is always `false`.
- `next()` takes an exclusive `StampedLock`, so several threads can share one iterator without tearing the state.
- On exhaustion the iterator is re-created from the same `Iterable` instance, so a changed underlying collection is picked up on the next cycle.
- Implements `java.util.Iterator`; `remove()` is not supported (default `Iterator` behavior throws `UnsupportedOperationException`).

## Quick Start

```java
import guru.nicks.commons.designpattern.iterator.ThreadSafeInfiniteIterator;

import java.util.List;

ThreadSafeInfiniteIterator<String> roundRobin = new ThreadSafeInfiniteIterator<>(List.of("a", "b"));

roundRobin.next(); // -> "a"
roundRobin.next(); // -> "b"
roundRobin.next(); // -> "a" again - the cycle restarts
```

## Examples

### Round-robin distribution

Draw as many items as you need — the iterator never runs out (for a non-empty source) and repeats the sequence from the start each cycle.

```java
import guru.nicks.commons.designpattern.iterator.ThreadSafeInfiniteIterator;

import java.util.List;
import java.util.stream.IntStream;

var endpoints = new ThreadSafeInfiniteIterator<>(List.of("api-1", "api-2"));

IntStream.rangeClosed(1, 4)
        .mapToObj(i -> endpoints.next())
        .toList(); // -> [api-1, api-2, api-1, api-2]
```

### Empty source

An empty source is detected at construction: `hasNext()` is permanently `false` and `next()` throws `NoSuchElementException` — an empty collection is not cycled "infinitely often with zero items".

```java
import guru.nicks.commons.designpattern.iterator.ThreadSafeInfiniteIterator;

import java.util.List;

var empty = new ThreadSafeInfiniteIterator<String>(List.of());
empty.hasNext(); // -> false (always)
empty.next();    // -> NoSuchElementException
```

## Notes

- **hasNext() never re-checks the source:** it returns a cached volatile flag set at construction (and on each cycle restart), making it lock-free but constant between restarts.
- **Fresh iterator per cycle:** exhaustion triggers a new `source.iterator()` call, so mutations of the underlying collection become visible from the next cycle on.
- **remove() throws:** `Iterator.remove()` is inherited unchanged and throws `UnsupportedOperationException`.
- **Source is null-checked:** passing `null` throws `NullPointerException` at construction.
- **Lock cost:** `next()` acquires an exclusive `StampedLock` on every call; `hasNext()` reads a volatile field without locking.

## See Also

- [ThreadSafeListOffsetIterator](ThreadSafeListOffsetIterator.md) — one full pass starting at an offset, then stop
- [Module README](../../../../../../README.md)
- Cucumber tests: [ThreadSafeInfiniteIterator.feature](../../../../../../src/test/resources/cucumber/ThreadSafeInfiniteIterator.feature)
