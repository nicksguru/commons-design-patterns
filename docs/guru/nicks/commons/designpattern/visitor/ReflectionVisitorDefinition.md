# ReflectionVisitorDefinition

`guru.nicks.commons.designpattern.visitor.ReflectionVisitorDefinition` — module `commons-design-patterns`.

Definition of a single visitor method: it validates the `visit(...)` signature, remembers the visitable class (the method's first argument type) and wraps the method into a `MethodHandle` for fast dispatch. This is the internal plumbing shared by `ReflectionVisitor` and `StatefulReflectionVisitor` — the one piece intended for direct use is the static `collectVisitorMethodsOrThrow(Class, int)` scan.

## Overview

- `VISITOR_METHOD_NAME` — public constant, `"visit"`: the only legal name for visitor methods.
- `collectVisitorMethodsOrThrow(Class<?> source, int numberOfMethodArguments)` — finds all `@ReflectionVisitorMethod` methods in the class hierarchy, validates each, and fails with `IllegalStateException` if none are found; pass `1` for `ReflectionVisitor`, `2` for `StatefulReflectionVisitor`.
- Validation rules: `public` access, name `visit`, return type assignable from `Optional`, exact argument count (which must be greater than 0).
- `getVisitableClass()` / `getVisitorMethod()` — Lombok-generated getters over the definition.
- The `MethodHandle` is created once via `MethodHandles.publicLookup().unreflect(...)` — allocation-free hot path, no per-call access checks, and target exceptions thrown directly (no `InvocationTargetException` wrapping).
- Override-equivalent declarations (same name + parameter types) are deduplicated in class-hierarchy order, keeping the most-derived one.

## Quick Start

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitor;
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorDefinition;
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;

import java.lang.reflect.Method;
import java.util.List;
import java.util.Optional;

public class LogVisitor extends ReflectionVisitor<String> {

    @ReflectionVisitorMethod
    public Optional<String> visit(Number number) {
        return Optional.of(String.valueOf(number));
    }
}

List<Method> visitorMethods =
        ReflectionVisitorDefinition.collectVisitorMethodsOrThrow(LogVisitor.class, 1);
// -> the 'visit(Number)' method; argument count: 1 for ReflectionVisitor, 2 for StatefulReflectionVisitor

ReflectionVisitorDefinition.VISITOR_METHOD_NAME; // -> "visit"
```

## Examples

### Scanning a stateful visitor

The `numberOfMethodArguments` argument selects the validation strictness: stateful visitors declare `visit(visitable, state)` and are scanned with `2`.

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorDefinition;
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;
import guru.nicks.commons.designpattern.visitor.StatefulReflectionVisitor;

import java.lang.reflect.Method;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.atomic.AtomicInteger;

public class CountingVisitor extends StatefulReflectionVisitor<AtomicInteger, Integer> {

    @ReflectionVisitorMethod
    public Optional<Integer> visit(Number number, AtomicInteger state) {
        return Optional.of(state.incrementAndGet());
    }
}

List<Method> visitorMethods =
        ReflectionVisitorDefinition.collectVisitorMethodsOrThrow(CountingVisitor.class, 2);
// -> the 'visit(Number, AtomicInteger)' method
```

### What gets rejected

Each check produces a labeled `IllegalStateException` mentioning the offending method — useful when a visitor silently stops matching because of a signature typo.

```java
// rejected at scan time with IllegalStateException:
// - package-private/protected/private 'visit' ("must be public")
// - wrong method name ("must be 'visit'")
// - non-Optional return type ("must be Optional")
// - wrong argument count ("number of arguments")
// - zero annotated methods at all ("No @ReflectionVisitorMethod-annotated methods found in ...")
```

## Notes

- **Not for direct instantiation:** the class is abstract with a `protected` constructor; `ReflectionVisitor`/`StatefulReflectionVisitor` create their own private subclasses internally.
- **Public declaring class required:** `MethodHandles.publicLookup()` can only unreflect methods of public classes — a non-public visitor class fails at construction ("not accessible for handle-based invocation").
- **MethodHandle exceptions are transparent:** handlers throw the target exception as-is; the visitor base classes rethrow anything via sneaky throw, so visitors can declare whatever checked exceptions they like.
- **Hierarchy scan:** the search covers superclasses and superinterfaces via `guru.nicks.commons.utils.ReflectionUtils` (module `commons-utils`), returning subclass declarations first — which is what makes the most-derived-wins deduplication work.

## See Also

- [ReflectionVisitor](ReflectionVisitor.md) — stateless dispatcher built on this definition
- [StatefulReflectionVisitor](StatefulReflectionVisitor.md) — stateful dispatcher (argument count 2)
- [ReflectionVisitorMethod](ReflectionVisitorMethod.md) — the annotation being scanned for
- [Module README](../../../../../../README.md)
