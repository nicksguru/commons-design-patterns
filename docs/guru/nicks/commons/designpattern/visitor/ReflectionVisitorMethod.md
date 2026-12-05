# ReflectionVisitorMethod

`guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod` — module `commons-design-patterns`.

Marker annotation (no attributes) that marks visitor methods in `ReflectionVisitor` and `StatefulReflectionVisitor` subclasses: only methods carrying it are discovered, validated, and dispatched by `apply(...)`. `@Target(METHOD)`, `@Retention(RUNTIME)`, `@Documented`.

## Overview

- Pure marker: no `name()`, no `value()` — everything about the method is derived from its signature.
- Discovered via reflection in the visitor class **and its superclasses/superinterfaces**.
- Signature requirements (validated at visitor construction, see `ReflectionVisitorDefinition`):
  - access level `public`;
  - method name `visit` (`ReflectionVisitorDefinition.VISITOR_METHOD_NAME`);
  - return type `Optional` (of the visitor output type `O`);
  - exactly one argument for `ReflectionVisitor` (the visited object) or two for `StatefulReflectionVisitor` (visited object + state).
- An unannotated method — even one named `visit` with a perfect signature — is ignored.

## Quick Start

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitor;
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;

import java.util.Optional;

public class NumberToStringVisitor extends ReflectionVisitor<String> {

    @ReflectionVisitorMethod
    public Optional<String> visit(Number number) { // public + 'visit' + 1 arg + Optional return
        return Optional.of(number.toString());
    }
}

new NumberToStringVisitor().apply(42); // -> Optional[42]
```

## Examples

### Valid vs rejected signatures

Registration happens at the visitor's first instantiation; a single non-conforming annotated method aborts it with `IllegalStateException`. Overridden annotated methods are deduplicated — the most-derived declaration wins.

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitor;
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;

import java.util.Optional;

public class ExampleVisitor extends ReflectionVisitor<String> {

    @ReflectionVisitorMethod
    public Optional<String> visit(Number number) { // valid
        return Optional.of(String.valueOf(number));
    }

    // @ReflectionVisitorMethod here would FAIL registration:
    // not public, wrong name, wrong return type, wrong arity
    String transform(Number number) {
        return null;
    }
}
```

### Stateful variant

The same annotation marks two-argument methods; the second argument must accept the visitor's state type `S`.

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;
import guru.nicks.commons.designpattern.visitor.StatefulReflectionVisitor;

import java.util.Optional;
import java.util.concurrent.atomic.AtomicInteger;

public class CountingVisitor extends StatefulReflectionVisitor<AtomicInteger, Integer> {

    @ReflectionVisitorMethod
    public Optional<Integer> visit(Number number, AtomicInteger state) { // mutable counter
        return Optional.of(state.incrementAndGet());
    }
}
```

## Notes

- **No visitors — no visitor class:** if no annotated methods are found at all, the visitor constructor throws `IllegalStateException` because the class cannot visit anything.
- **One method per visitable class:** two annotated methods accepting the same visitable type are rejected at registration.
- **Inheritance-aware:** annotated methods are collected from the whole hierarchy; a subclass override (annotated or not) shadows the base declaration instead of clashing with it.

## See Also

- [ReflectionVisitor](ReflectionVisitor.md) — the stateless dispatcher consuming this annotation
- [StatefulReflectionVisitor](StatefulReflectionVisitor.md) — the stateful dispatcher
- [ReflectionVisitorDefinition](ReflectionVisitorDefinition.md) — where the signature validation happens
- [Module README](../../../../../../README.md)
