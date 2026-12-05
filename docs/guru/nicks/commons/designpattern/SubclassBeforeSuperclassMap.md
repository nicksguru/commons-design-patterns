# SubclassBeforeSuperclassMap

`guru.nicks.commons.designpattern.SubclassBeforeSuperclassMap` — module `commons-design-patterns`.

A thread-safe `Map<Class<? extends K>, V>` (decorating `LinkedHashMap`) whose key order keeps child classes before their parent classes, plus a `findEntryForClosestSuperclass(Class)` lookup. Reach for it when you register handlers/values per class and then need to resolve "the handler for this object's closest registered ancestor" — the reflection-based visitors of this module use it internally for exactly that.

## Overview

- **Ordering invariant:** inserting a class key shifts all its currently stored superclasses to the right, so subclass keys always precede superclass keys (not necessarily adjacent).
- **Closest-ancestor lookup:** `findEntryForClosestSuperclass(Class<?>)` returns the exact match or, failing that, the first registered key assignable from the queried class.
- **Thread safety:** most methods are safe for concurrent use via `StampedLock` (optimistic read with retry when possible); `forEach()` iterates a consistent snapshot.
- **Map contract kept:** content-based `equals()`/`hashCode()` against any `Map`; `put`/`putAll`/`putIfAbsent`/`compute`/`merge`/`replaceAll`/`remove`/`clear` all maintain the ordering invariant where it applies.
- **Decoration, not inheritance:** wraps `LinkedHashMap` because `HashMap` does not route all mutations through `put()`, which must maintain the key order.

## Quick Start

```java
import guru.nicks.commons.designpattern.SubclassBeforeSuperclassMap;

import java.util.Map;

SubclassBeforeSuperclassMap<Number, String> handlers = new SubclassBeforeSuperclassMap<>();
handlers.put(Number.class, "fallback for any number");
handlers.put(Integer.class, "integers"); // shifts the 'Number' entry after this one
handlers.put(Double.class, "doubles");

handlers.keySet(); // -> [Integer, Double, Number]   (children before parents)

Map.Entry<Class<? extends Number>, String> entry =
        handlers.findEntryForClosestSuperclass(Integer.class).orElseThrow();
entry.getValue(); // -> "integers"   (exact match wins)
```

## Examples

### Closest-superclass resolution

An exact class match wins in O(1). Otherwise the first key in registration order that is assignable from the queried class is returned — specificity (class vs interface, hierarchy distance) is deliberately NOT ranked.

```java
import guru.nicks.commons.designpattern.SubclassBeforeSuperclassMap;

SubclassBeforeSuperclassMap<Number, String> handlers = new SubclassBeforeSuperclassMap<>();
handlers.put(Number.class, "fallback for any number");
handlers.put(Integer.class, "integers");

// no exact 'Double' key - the first registered assignable ancestor is 'Number'
handlers.findEntryForClosestSuperclass(Double.class).orElseThrow().getValue(); // -> "fallback for any number"

handlers.put(Comparable.class, "comparables"); // unrelated to Number

// Integer matches both 'Number' and 'Comparable' (unrelated keys) - the first-registered one wins
handlers.findEntryForClosestSuperclass(Integer.class).orElseThrow().getValue(); // -> "integers"

handlers.findEntryForClosestSuperclass(null); // -> Optional.empty()
```

### Concurrent mutations: which functions run where

Locks are not reentrant, and the Javadoc is explicit about where user code runs: `compute`/`merge`/`replaceAll` functions execute under the exclusive lock (must be short, must not call back into the map), while `computeIfAbsent` runs its mapping function outside the lock and may therefore compute the same value twice under contention (last write wins).

```java
import guru.nicks.commons.designpattern.SubclassBeforeSuperclassMap;

SubclassBeforeSuperclassMap<Number, String> handlers = new SubclassBeforeSuperclassMap<>();
handlers.put(Integer.class, "integers");

// runs under the exclusive lock - keep it short, never call handlers.put(...) from inside
handlers.compute(Integer.class, (clazz, oldValue) -> oldValue + " v2");

// mapping function runs OUTSIDE the lock - safe to call back into the map, but may run twice concurrently
handlers.computeIfAbsent(Float.class, clazz -> "floats");
```

### Snapshot iteration

`forEach()` copies the entries under the lock before iterating, so the action never sees a half-mutated map and may safely call back into it.

```java
import guru.nicks.commons.designpattern.SubclassBeforeSuperclassMap;

SubclassBeforeSuperclassMap<Number, String> handlers = new SubclassBeforeSuperclassMap<>();
handlers.put(Integer.class, "integers");
handlers.put(Double.class, "doubles");

handlers.forEach((clazz, handler) -> {
    // consistent snapshot: safe even if another thread puts new entries concurrently
    handlers.containsKey(clazz); // no deadlock
});
```

## Notes

- **Insertion is a destructive reorder:** superclass entries are removed, the new key inserted, then the old entries restored — child and parent keys are guaranteed ordered, not adjacent.
- **Live views:** `keySet()`, `values()` and `entrySet()` return live views, not copies — iterating them while another thread puts entries leads to unpredictable results; prefer `forEach()`.
- **Nulls tolerated:** `put()` accepts null keys/values; `findEntryForClosestSuperclass(null)` returns `Optional.empty()`; an exact-hit entry with a stored null value is returned as-is.
- **Generic parameter:** `K` is the type whose subclasses are stored — do not declare `SubclassBeforeSuperclassMap<Class<Foo>, V>`, that would store `Class<Class<Foo>>` keys.
- **Locking internals:** reads use optimistic `StampedLock` mode with retry; the ordering-preserving writes run under the exclusive lock. The locking is provided by `guru.nicks.commons.utils.LockUtils` (module `commons-utils`).

## See Also

- [ReflectionVisitor](visitor/ReflectionVisitor.md) — uses this map to resolve visitor methods by visitable class
- [StatefulReflectionVisitor](visitor/StatefulReflectionVisitor.md) — stateful variant with the same resolution mechanics
- [Module README](../../../../../README.md)
- Cucumber tests: [SubclassBeforeSuperclassMap.feature](../../../../../src/test/resources/cucumber/SubclassBeforeSuperclassMap.feature)
