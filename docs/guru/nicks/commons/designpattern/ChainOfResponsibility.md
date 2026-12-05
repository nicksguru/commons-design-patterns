# ChainOfResponsibility

`guru.nicks.commons.designpattern.ChainOfResponsibility` — module `commons-design-patterns`.

Chain of Responsibility pattern: steps are tried one by one, and the chain stops as soon as a step returns non-null. Technically it is a `Pipeline` without an accumulator — `null` is passed to all steps — so "handled" means "returned something". Reach for it when several handlers may respond to a request and only the first matching one should win.

## Overview

- Extends `Pipeline<I, O, S>`; the only behavioral change is `shouldStop(...)` returning `true` when `PipelineState.getOutput()` is not null.
- Steps are plain `PipelineStep`s: returning `null` passes the request to the next step, returning any value stops the chain.
- Public constructor: `new ChainOfResponsibility<>(Collection<? extends S> steps)` — steps run in the collection's iteration order.
- `apply(input)` returns a `PipelineState<I, O>`; the final output is the value returned by the step that handled the request (`null` when nobody did).
- Ready-made subclass `ValidationPipeline` adapts the same mechanism to boolean validation with `Predicate`s.

## Quick Start

```java
import guru.nicks.commons.designpattern.ChainOfResponsibility;
import guru.nicks.commons.designpattern.pipeline.PipelineState;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;

import java.util.List;

ChainOfResponsibility<String, String, PipelineStep<String, String>> chain = new ChainOfResponsibility<>(List.of(
        // null = 'not my request', pass on to the next step
        PipelineStep.of("blank-guard", (input, output) -> input.isBlank() ? "blank input" : null),
        PipelineStep.of("uppercase", (input, output) -> input.toUpperCase())));

chain.apply("hello").getOutput(); // -> "HELLO"   (blank-guard passed, uppercase handled)
chain.apply("  ").getOutput();    // -> "blank input"   (handled by the 1st step, 2nd never ran)
```

## Examples

### Handlers as named subclasses

Declaring a dedicated handler base class avoids repeating the generic types in every handler. The 2nd `apply()` argument is always null and exists only to satisfy the `PipelineStep` signature.

```java
import guru.nicks.commons.designpattern.ChainOfResponsibility;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import jakarta.annotation.Nullable;

import java.util.List;

public class SupportChain extends ChainOfResponsibility<String, String, SupportChain.Handler> {

    /** Base handler type: avoids repeating the generic types in every handler. */
    public abstract static class Handler extends PipelineStep<String, String> {
    }

    public SupportChain() {
        super(List.of(new PasswordReset(), new Escalation()));
    }

    private static final class PasswordReset extends Handler {
        @Override
        @Nullable
        public String apply(String input, String alwaysNullAccumulator) {
            return input.contains("password") ? "reset link sent" : null;
        }
    }

    private static final class Escalation extends Handler {
        @Override
        @Nullable
        public String apply(String input, String alwaysNullAccumulator) {
            return "escalated to a human"; // fallback: never null, so it always stops the chain
        }
    }
}
```

Usage:

```java
SupportChain chain = new SupportChain();
chain.apply("forgot my password").getOutput(); // -> "reset link sent"
chain.apply("wrong invoice").getOutput();      // -> "escalated to a human"
```

### Inspecting the run

`apply()` returns the same `PipelineState` as any pipeline, so the number of executed handlers and their timings are available (the latter only when debug logging is on, see the `Pipeline` doc).

```java
PipelineState<String, String> state = chain.apply("forgot my password");
state.getExecutedStepCount(); // -> 1   (the 1st handler returned non-null and stopped the chain)
state.getOutput();            // -> "reset link sent"
```

## Notes

- **Stop condition checked before every step** (including the first one): the initial output is null, so the first handler always runs; the chain ends immediately after the first non-null result.
- **Nobody handled:** if all handlers return null, the chain ends with `PipelineState.getOutput()` equal to null — no exception is thrown. `ValidationPipeline` demonstrates converting that null into a meaningful result.
- **Accumulator is always null:** the 2nd argument of `apply()` carries no data in this pattern; handlers must ignore it.
- **Order matters:** handlers run in the collection's iteration order (the default `Pipeline.iterator()`).

## See Also

- [Pipeline](pipeline/Pipeline.md) — base class and execution mechanics
- [PipelineStep](pipeline/PipelineStep.md) — step base class and the `of()` lambda factory
- [PipelineState](pipeline/PipelineState.md) — input/output/step-count inspection
- [ValidationPipeline](pipeline/ValidationPipeline.md) — boolean-validation specialization
- [Module README](../../../../../README.md)
- Cucumber tests: [ChainOfResponsibility.feature](../../../../../src/test/resources/cucumber/ChainOfResponsibility.feature)
