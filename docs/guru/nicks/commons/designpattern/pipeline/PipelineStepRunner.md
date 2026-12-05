# PipelineStepRunner

`guru.nicks.commons.designpattern.pipeline.PipelineStepRunner` — module `commons-design-patterns`.

Functional interface that wraps the invocation of a single pipeline step — do something before, after, or instead of the step, such as caching, metrics or retrying. It is a `TriFunction<I, O, S, O>` (Apache Commons Lang) consumed by the second `Pipeline` constructor argument; without it, steps are invoked directly.

## Overview

- `@FunctionalInterface`, `extends TriFunction<I, O, S, O>` — lambda signature: `(input, previousOutput, step) -> newOutput`.
- `S` is bounded to `PipelineStep<I, O>`, so the runner has full access to the step it executes.
- The default runner used by the one-argument `Pipeline` constructor is exactly `(pipelineInput, previousStepResult, step) -> step.apply(pipelineInput, previousStepResult)`.
- Stored in a `final` field inside the pipeline (set once at construction) for safe publication — pipelines are shareable between threads, and a runner swapped mid-run could tear a single `apply()` invocation.

## Quick Start

```java
import guru.nicks.commons.designpattern.pipeline.Pipeline;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepRunner;

import java.util.List;

PipelineStepRunner<String, String, PipelineStep<String, String>> runner =
        (input, output, step) -> step.apply(input, output); // plain pass-through

Pipeline<String, String, PipelineStep<String, String>> pipeline = new Pipeline<>(
        List.of(PipelineStep.of("noop", (in, out) -> out)), runner) { // anonymous subclass (protected ctor)
};
```

## Examples

### Wrapping steps with metrics

The runner sees the input, the accumulator and the step, and returns the new accumulator — anything can happen around the actual `apply()` call.

```java
import guru.nicks.commons.designpattern.pipeline.Pipeline;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepRunner;

import java.util.List;

PipelineStepRunner<String, String, PipelineStep<String, String>> timingRunner =
        (input, output, step) -> {
            long start = System.currentTimeMillis();
            try {
                return step.apply(input, output);
            } finally {
                long took = System.currentTimeMillis() - start;
                // emit 'took' to your metrics system, keyed by step.getName()
            }
        };

Pipeline<String, String, PipelineStep<String, String>> pipeline = new Pipeline<>(
        List.of(PipelineStep.of("noop", (in, out) -> out)), timingRunner) {
};
```

## Notes

- **Contract:** the returned value becomes the accumulator passed to the next step and, at the end, `PipelineState.getOutput()`.
- **Exceptions abort the pipeline:** anything thrown by the runner propagates out of `Pipeline.apply()`.
- **One runner per pipeline:** the runner is fixed for the pipeline lifetime — there is no per-step runner selection.
- **`S` gives step access:** the third lambda argument is the typed step, enabling runner logic keyed on step names or features.

## See Also

- [Pipeline](Pipeline.md) — where the runner is plugged in
- [PipelineStep](PipelineStep.md) — the objects being run
- [PipelineState](PipelineState.md) — the state object the runner feeds via `runStep(...)`
- [Module README](../../../../../../README.md)
