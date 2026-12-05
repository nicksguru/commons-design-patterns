# PhasedPipeline

`guru.nicks.commons.designpattern.pipeline.PhasedPipeline` — module `commons-design-patterns`.

Abstract pipeline whose steps are automatically sorted by the position of each step's phase in the declared phases array — steps declare *what* phase they belong to, the pipeline decides the execution *order*. Sorting happens once, in the constructor (steps are immutable afterwards), so `iterator()` is allocation-free on every run. Use it when steps are developed independently but must always run in stage order (validate → transform → persist, ...).

## Overview

- `PhasedPipeline<I, O, P, S extends PhasedPipeline.Step<I, O, P>>`; subclasses implement `getPhases()` returning `P[]` — typically `P.values()` of an enum.
- Steps extend the nested `PhasedPipeline.Step<I, O, P>` and implement `getPhase()` (may return `null` when the position doesn't matter).
- Steps whose phase is missing from `getPhases()` go after all the others, in original declaration order; steps sharing a phase keep their original relative order (stable sort).
- `getPhase()` is annotated with `@PipelineStepFeature`, so phase values appear automatically in `toString()` output of the pipeline.
- Constructor takes the steps in any order — sorting is internal and precomputed.

## Quick Start

```java
import guru.nicks.commons.designpattern.pipeline.PhasedPipeline;

import java.util.List;

public class OrderPipeline extends PhasedPipeline<String, String, OrderPipeline.Phase, OrderPipeline.Step> {

    public enum Phase { VALIDATE, TRANSFORM, PERSIST }

    public abstract static class Step extends PhasedPipeline.Step<String, String, Phase> {
    }

    public OrderPipeline() {
        super(List.of(new Persist(), new Validate())); // declared out of order on purpose
    }

    @Override
    protected Phase[] getPhases() {
        return Phase.values();
    }

    private static final class Validate extends Step {
        @Override
        public Phase getPhase() {
            return Phase.VALIDATE;
        }

        @Override
        public String apply(String input, String output) {
            return output;
        }
    }

    private static final class Persist extends Step {
        @Override
        public Phase getPhase() {
            return Phase.PERSIST;
        }

        @Override
        public String apply(String input, String output) {
            return output;
        }
    }
}

new OrderPipeline().toString(); // -> "OrderPipeline[Validate{phase=VALIDATE} → Persist{phase=PERSIST}]"
```

## Examples

### Three phases, declared out of order

The constructor precomputes the execution order; the accumulator flows through it exactly as in a plain `Pipeline`.

```java
import guru.nicks.commons.designpattern.pipeline.PhasedPipeline;
import guru.nicks.commons.designpattern.pipeline.PipelineState;

import java.util.List;

public class OrderPipeline extends PhasedPipeline<String, String, OrderPipeline.Phase, OrderPipeline.Step> {

    public enum Phase { VALIDATE, TRANSFORM, PERSIST }

    public abstract static class Step extends PhasedPipeline.Step<String, String, Phase> {
    }

    public OrderPipeline() {
        super(List.of(new Persist(), new Validate(), new Transform()));
    }

    @Override
    protected Phase[] getPhases() {
        return Phase.values();
    }

    private static final class Validate extends Step {
        @Override
        public Phase getPhase() {
            return Phase.VALIDATE;
        }

        @Override
        public String apply(String input, String output) {
            return output; // accumulator still null here - validation passes it on
        }
    }

    private static final class Transform extends Step {
        @Override
        public Phase getPhase() {
            return Phase.TRANSFORM;
        }

        @Override
        public String apply(String input, String output) {
            return input + "-transformed";
        }
    }

    private static final class Persist extends Step {
        @Override
        public Phase getPhase() {
            return Phase.PERSIST;
        }

        @Override
        public String apply(String input, String output) {
            return output;
        }
    }
}

PipelineState<String, String> state = new OrderPipeline().apply("hello");
state.getOutput();               // -> "hello-transformed"   (Validate → Transform → Persist)
new OrderPipeline().toString();  // -> "OrderPipeline[Validate{phase=VALIDATE} → Transform{phase=TRANSFORM} → Persist{phase=PERSIST}]"
```

### Unlisted phases go last

A step returning a phase absent from `getPhases()` (or `null`) is placed after all properly-phased steps, preserving original declaration order among such steps.

```java
@Override
@Nullable
public Phase getPhase() {
    return null; // phase doesn't matter - runs after VALIDATE/TRANSFORM/PERSIST steps
}
```

## Notes

- **Sorted once, reused forever:** pipelines are long-lived singletons, so `iterator()` returns an iterator over the precomputed list — no sorting or allocation per run.
- **Stable sort:** steps in the same phase run in the order they were passed to the constructor.
- **Phase resolution uses the first occurrence** of a phase in the `getPhases()` array if it is listed more than once.
- **Inherits everything else** from `Pipeline` — `shouldStop(...)`, custom `PipelineStepRunner`, per-step debug timing.

## See Also

- [Pipeline](Pipeline.md) — base class, stop hooks and step runners
- [PipelineStep](PipelineStep.md) — the step base this class's `Step` extends
- [PipelineStepFeature](PipelineStepFeature.md) — renders the `phase` feature in logs
- [Module README](../../../../../../README.md)
- Cucumber tests: [PhasedPipeline.feature](../../../../../../src/test/resources/cucumber/PhasedPipeline.feature)
