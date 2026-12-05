# ThreadSafeListOffsetIterator

`guru.nicks.commons.designpattern.iterator.ThreadSafeListOffsetIterator` — module `commons-design-patterns`.

Iterates a `List` starting at a given offset, runs to the list end, then wraps around from index 0 and stops after visiting `startIndex - 1` — every element exactly once per pass (`startIndex -> listSize-1 -> 0 -> startIndex-1`). With `startIndex = 0` this is an ordinary front-to-back iteration. Thread safety is guaranteed at the cost of a lock-related speed penalty.

## Overview

- `new ThreadSafeListOffsetIterator<>(List<? extends T> items, int startIndex)`; a `startIndex` outside the list boundaries is reset to 0 (also re-checked on every step, in case the list changed mid-iteration).
- Observable state machine via `getState()`: `NOT_STARTED -> AT_START_INDEX -> MOVED_FORWARD -> ... -> ROLLED_OVER_LIST_END -> ... -> FINISHED` (the `ROLLED_OVER_LIST_END` state occurs only when `startIndex != 0`).
- `getCurrentIndex()` reports the index returned by the last successful `next()`; `FINISHED_INDEX` (= `ArrayUtils.INDEX_NOT_FOUND`, `-1`) marks "not started yet".
- Defensive against shrinking lists: a too-large index never leaks `IndexOutOfBoundsException` — `NoSuchElementException("List shrank during iteration")` is thrown instead.

## Quick Start

```java
import guru.nicks.commons.designpattern.iterator.ThreadSafeListOffsetIterator;

import java.util.List;

var iterator = new ThreadSafeListOffsetIterator<>(List.of("a", "b", "c"), 1);

iterator.next();    // -> "b"  (starts at offset 1)
iterator.next();    // -> "c"  (to the end of the list)
iterator.next();    // -> "a"  (rolls over to index 0)
iterator.hasNext(); // -> false (startIndex - 1 reached, one full pass completed)
```

## Examples

### One full pass with state observation

`getState()` and `getCurrentIndex()` let callers track progress; each element is reported together with its real list index.

```java
import guru.nicks.commons.designpattern.iterator.ThreadSafeListOffsetIterator;

import java.util.ArrayList;
import java.util.List;

var iterator = new ThreadSafeListOffsetIterator<>(List.of("a", "b", "c"), 2);
var visited = new ArrayList<String>();

while (iterator.hasNext()) {
    visited.add(iterator.next() + "@" + iterator.getCurrentIndex());
}
// -> [c@2, a@0, b@1]

iterator.getState(); // -> ThreadSafeListOffsetIterator.State.FINISHED
```

The `State` enum values in transition order: `NOT_STARTED`, `AT_START_INDEX`, `MOVED_FORWARD`, `ROLLED_OVER_LIST_END`, `FINISHED` (empty list goes straight from `NOT_STARTED` to `FINISHED`).

### Offset 0 and out-of-range offsets

With `startIndex = 0` the iterator behaves like a plain list iteration and finishes after the last element. An out-of-range `startIndex` (negative or `>= size`) is clamped to 0.

```java
import guru.nicks.commons.designpattern.iterator.ThreadSafeListOffsetIterator;

import java.util.List;

var plain = new ThreadSafeListOffsetIterator<>(List.of("a", "b"), 0);
plain.next();    // -> "a"
plain.next();    // -> "b"
plain.hasNext(); // -> false  (no rollover: everything has been visited)

var clamped = new ThreadSafeListOffsetIterator<>(List.of("a", "b"), 99);
clamped.next();  // -> "a"  (99 out of range -> startIndex 0)
```

## Notes

- **One pass, then stop:** unlike `ThreadSafeInfiniteIterator`, this iterator is finite — after `FINISHED` it throws `NoSuchElementException` on further `next()` calls.
- **Lock usage:** `hasNext()`/`next()` take an exclusive `StampedLock`; `getState()`/`getCurrentIndex()` read under optimistic mode. The lock guards iterator state only — it does not make the external list thread-safe.
- **Shrinking lists:** the list may shrink between the size check and the element read; the iterator converts that race into `NoSuchElementException("List shrank during iteration")` instead of an `IndexOutOfBoundsException`.
- **Constructor validation:** only the list argument is null-checked (`checkNotNull`); the elements themselves are never inspected.

## See Also

- [ThreadSafeInfiniteIterator](ThreadSafeInfiniteIterator.md) — endless cycling over any `Iterable`
- [Module README](../../../../../../README.md)
- Cucumber tests: [ThreadSafeListOffsetIterator.feature](../../../../../../src/test/resources/cucumber/ThreadSafeListOffsetIterator.feature)
