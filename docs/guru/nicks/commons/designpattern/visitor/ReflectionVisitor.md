# ReflectionVisitor

`guru.nicks.commons.designpattern.visitor.ReflectionVisitor` — module `commons-design-patterns`.

Reflection-based visitor: annotate public `visit(X x)` methods with `@ReflectionVisitorMethod` and `apply(Object)` dispatches to the method whose parameter type is the closest match to the visited object's class — no manual `instanceof` chains or `visitor.visitXxx` plumbing. Implements `Function<Object, Optional<O>>`; an unmatched object yields `Optional.empty()`.

## Overview

- A visitor method must be annotated with `@ReflectionVisitorMethod`, be `public`, be named `visit` (`ReflectionVisitorDefinition.VISITOR_METHOD_NAME`), take exactly one argument, and return `Optional<O>`.
- Dispatch: exact class match wins; otherwise the first-registered parameter type assignable from the visited class wins (`SubclassBeforeSuperclassMap` semantics — unrelated ancestors like a superclass and an interface are resolved by registration order, not specificity).
- Constructor fails with `IllegalStateException` when no visitor methods are found — such a class cannot visit anything.
- Reflection scan and dispatch resolution run once per visitor class (cached JVM-wide), so short-lived visitor instances are cheap.
- Invocation uses a `MethodHandle`: no varargs array, no per-call access checks, and target exceptions propagate as-is (no `InvocationTargetException` wrapping).
- `apply(null)` returns `Optional.empty()`.

## Quick Start

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitor;
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;

import java.util.Optional;

public class StringifyVisitor extends ReflectionVisitor<String> {

    @ReflectionVisitorMethod
    public Optional<String> visit(Number number) {
        return Optional.of("number: " + number);
    }

    @ReflectionVisitorMethod
    public Optional<String> visit(String s) {
        return Optional.of("string: " + s);
    }
}

new StringifyVisitor().apply(42);    // -> Optional[number: 42]    (exact: no Integer method, Number matches)
new StringifyVisitor().apply("hi");  // -> Optional[string: hi]
new StringifyVisitor().apply(3.14);  // -> Optional[number: 3.14]  (Double -> closest superclass Number)
new StringifyVisitor().apply(null);  // -> Optional.empty
```

## Examples

### Dispatch on an unmatched type

If no registered parameter type is assignable from the visited object's class, the result is an empty `Optional` — the visitor contract leaves handling that to the caller.

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitor;
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;

import java.util.Optional;

public class NumberOnlyVisitor extends ReflectionVisitor<Integer> {

    @ReflectionVisitorMethod
    public Optional<Integer> visit(Number number) {
        return Optional.of(number.intValue());
    }
}

new NumberOnlyVisitor().apply(7);               // -> Optional[7]
new NumberOnlyVisitor().apply(new Object());    // -> Optional.empty (Object is not a Number)
```

### Overriding an inherited visitor method

A subclass may override an annotated `visit(...)` method with or without re-annotating it: override-equivalent declarations are deduplicated during registration, keeping the most-derived one — no confusing "two visitors" error.

```java
public class SpecializedVisitor extends StringifyVisitor {

    @Override
    public Optional<String> visit(String s) {
        return Optional.of("STRING: " + s.toUpperCase()); // this one is registered, not the base one
    }
}
```

## Notes

- **Return Optional, never null:** a visitor method returning plain `null` triggers `IllegalStateException` ("Visitor method returned null instead of Optional") at dispatch time.
- **Two visitors for one class are rejected:** registering two `visit` methods for the same visitable class fails at first instantiation with `IllegalStateException`.
- **Exceptions are transparent:** exceptions thrown inside a visitor method are rethrown unchanged (sneaky throw), preserving the original stack trace.
- **Need state?** Use `StatefulReflectionVisitor`, whose visitor methods additionally receive a mutable state object.
- **Anonymous classes work:** the scan covers the whole class hierarchy, so anonymous subclasses inherit registered methods.

## See Also

- [ReflectionVisitorMethod](ReflectionVisitorMethod.md) — the marker annotation
- [ReflectionVisitorDefinition](ReflectionVisitorDefinition.md) — signature validation and `MethodHandle` plumbing
- [StatefulReflectionVisitor](StatefulReflectionVisitor.md) — stateful variant
- [SubclassBeforeSuperclassMap](../SubclassBeforeSuperclassMap.md) — the dispatch-resolution map used internally
- [Module README](../../../../../../README.md)
- Cucumber tests: [ReflectionVisitor.feature](../../../../../../src/test/resources/cucumber/ReflectionVisitor.feature)
