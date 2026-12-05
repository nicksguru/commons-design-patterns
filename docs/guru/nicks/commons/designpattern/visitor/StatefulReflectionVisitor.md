# StatefulReflectionVisitor

`guru.nicks.commons.designpattern.visitor.StatefulReflectionVisitor` — module `commons-design-patterns`.

`ReflectionVisitor` augmented with a state object passed to every visitor call — visitor methods can accumulate into the state while staying instance-stateless, so one visitor instance stays shareable. Implements `BiFunction<Object, S, Optional<O>>`; dispatch rules (closest parameter type wins) are identical to the stateless visitor.

## Overview

- A visitor method must be annotated with `@ReflectionVisitorMethod`, be `public`, be named `visit`, take **two** arguments (the visited object + the state `S`), and return `Optional<O>`; the second argument must accept `S` (checked at registration).
- `S` is inferred automatically as the first materialized generic type of the concrete visitor class; `getStateClass()` is `final` because that resolution is fixed per class.
- `createNewState()` instantiates the state via an accessible no-arg constructor (constructor-bypassing fallback if missing); the state class should be concrete.
- Constructor fails with `IllegalStateException` when no visitor methods are found, when two methods target the same visitable class, or when a method's second argument doesn't accept `S`.
- Reflection scan and dispatch resolution are cached per visitor class; invocation uses `MethodHandle` with exception transparency.

## Quick Start

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;
import guru.nicks.commons.designpattern.visitor.StatefulReflectionVisitor;

import java.util.Optional;

public class LabelVisitor extends StatefulReflectionVisitor<StringBuilder, String> {

    @ReflectionVisitorMethod
    public Optional<String> visit(Integer number, StringBuilder state) {
        state.append("int;");
        return Optional.of("#" + state.length() + ":" + number);
    }

    @ReflectionVisitorMethod
    public Optional<String> visit(String s, StringBuilder state) {
        state.append("str;");
        return Optional.of("#" + state.length() + ":" + s);
    }
}

var visitor = new LabelVisitor();
StringBuilder state = visitor.createNewState(); // new StringBuilder()

visitor.apply(42, state);   // -> Optional[#4:42]   (state now holds "int;")
visitor.apply("hi", state); // -> Optional[#8:hi]   (state now holds "int;str;")
```

## Examples

### Custom state class

Any concrete class with an accessible no-arg constructor works as state; `getStateClass()` exposes what was inferred, and `createNewState()` produces a fresh instance per traversal.

```java
import guru.nicks.commons.designpattern.visitor.ReflectionVisitorMethod;
import guru.nicks.commons.designpattern.visitor.StatefulReflectionVisitor;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

public class CollectingVisitor extends StatefulReflectionVisitor<CollectingVisitor.Ctx, Integer> {

    public static class Ctx {
        private final List<Object> seen = new ArrayList<>();
    }

    @ReflectionVisitorMethod
    public Optional<Integer> visit(Number number, Ctx state) {
        state.seen.add(number);
        return Optional.of(state.seen.size());
    }
}

var visitor = new CollectingVisitor();
visitor.getStateClass();                    // -> class CollectingVisitor$Ctx
visitor.apply(1, visitor.createNewState()); // -> Optional[1]
```

### Unmatched types and null visitables

The stateless contract carries over: `null` visitables return `Optional.empty()`, and so do objects no registered parameter type can accept — the mutable state is untouched in both cases.

```java
visitor.apply(null, state);     // -> Optional.empty
visitor.apply(new Object(), state); // -> Optional.empty (no matching visit method)
```

## Notes

- **State class resolution:** `S` is the first materialized generic type argument (`ReflectionUtils.findFirstMaterializedGenericType`); forgetting the generic parameters fails at construction with "Failed to infer state class".
- **State instantiation fallback:** without an accessible no-arg constructor, instantiation bypasses constructors entirely — field initializers and constructor logic do NOT run; total failure surfaces as `BeanInstantiationException` (Spring).
- **Second argument must accept S:** a `visit(X, SomeUnrelatedType)` method is rejected at registration ("must accept state").
- **Same rules as the stateless visitor:** `Optional` return (never plain null), one method per visitable class, exceptions rethrown unchanged.
- **Keep visitors immutable:** the whole point of the state argument is that visitor instances hold no per-traversal state themselves.

## See Also

- [ReflectionVisitor](ReflectionVisitor.md) — stateless base with the same dispatch mechanics
- [ReflectionVisitorMethod](ReflectionVisitorMethod.md) — the marker annotation
- [ReflectionVisitorDefinition](ReflectionVisitorDefinition.md) — signature validation and `MethodHandle` plumbing
- [SubclassBeforeSuperclassMap](../SubclassBeforeSuperclassMap.md) — the dispatch-resolution map used internally
- [Module README](../../../../../../README.md)
- Cucumber tests: [StatefulReflectionVisitor.feature](../../../../../../src/test/resources/cucumber/StatefulReflectionVisitor.feature)
