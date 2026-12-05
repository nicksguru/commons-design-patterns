# Pipeline

`guru.nicks.commons.designpattern.pipeline.Pipeline` — module `commons-design-patterns`.

Sequential step pipeline: `apply(input)` runs every step (in the order produced by `iterator()`), threading an accumulator from step to step, until all steps are executed, an exception is thrown, or `shouldStop(...)` returns `true`. Use it (or one of its specializations `ChainOfResponsibility`/`PhasedPipeline`/`ValidationPipeline`) when a task decomposes into ordered, independently testable transformations.

## Overview

- `Pipeline<I, O, S extends PipelineStep<I, O>>` implements `Function<I, PipelineState<I, O>>` and `Streamable<S>` (Spring Data), so `for (var step : pipeline)` and stream methods work.
- Each step receives the original input plus the accumulator (the previous step's result, `null` for the first step) and returns the new accumulator.
- `iterator()` defines the execution order — override it to reorder steps on every run; for a constant order simply pass pre-sorted steps to the constructor.
- `shouldStop(state, previousStep, nextStep)` is consulted before every step (including the first); default implementation never stops.
- An optional `PipelineStepRunner` constructor argument wraps each step execution (do something before/after/instead, e.g. caching).
- Constructors are `protected` — instantiate an anonymous or named subclass; steps are copied into an immutable list at construction.

## Quick Start

```java
import guru.nicks.commons.designpattern.pipeline.Pipeline;
import guru.nicks.commons.designpattern.pipeline.PipelineState;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;

import java.util.List;

Pipeline<String, String, PipelineStep<String, String>> pipeline = new Pipeline<>(List.of(
        PipelineStep.of("trim", (input, output) -> input.trim()),
        PipelineStep.of("suffix", (input, output) -> output + "!"))) { // anonymous subclass (protected ctor)
};

PipelineState<String, String> state = pipeline.apply("  hello  ");
state.getOutput(); // -> "hello!"   ('trim' produced 'hello', 'suffix' appended '!')
```

## Examples

### Named subclass with a dedicated base step class

Declaring a base step type per pipeline avoids repeating the generic types in every step. `getName()` (used in logs) defaults to the class simple name — self-descriptive pipeline/step class names pay off.

```java
import guru.nicks.commons.designpattern.pipeline.Pipeline;
import guru.nicks.commons.designpattern.pipeline.PipelineState;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;

import java.util.List;

public class TextPipeline extends Pipeline<String, String, TextPipeline.Step> {

    public abstract static class Step extends PipelineStep<String, String> {
    }

    public TextPipeline() {
        super(List.of(new Trim(), new Suffix()));
    }

    private static final class Trim extends Step {
        @Override
        public String apply(String input, String output) {
            return input.trim();
        }
    }

    private static final class Suffix extends Step {
        @Override
        public String apply(String input, String output) {
            return output + "!";
        }
    }
}

new TextPipeline().apply("  hello  ").getOutput(); // -> "hello!"
```

### Stopping early with shouldStop

Override `shouldStop(...)` to skip the remaining steps. It is called before each step, with the previous step possibly `null` (before the first one).

```java
import guru.nicks.commons.designpattern.pipeline.Pipeline;
import guru.nicks.commons.designpattern.pipeline.PipelineState;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import jakarta.annotation.Nullable;

import java.util.List;

Pipeline<String, String, PipelineStep<String, String>> firstStepOnly = new Pipeline<>(List.of(
        PipelineStep.of("trim", (input, output) -> input.trim()),
        PipelineStep.of("suffix", (input, output) -> output + "!"))) {
    @Override
    protected boolean shouldStop(PipelineState<String, String> state,
            @Nullable PipelineStep<String, String> previousStep,
            PipelineStep<String, String> nextStep) {
        return previousStep != null; // stop once one step has run
    }
};

firstStepOnly.apply("  hello  ").getOutput(); // -> "hello"   ('suffix' never ran)
```

### Custom step runner

The second constructor argument replaces the default invocation `(input, previousStepResult, step) -> step.apply(input, previousStepResult)` — e.g. to add caching or metrics around each step.

```java
import guru.nicks.commons.designpattern.pipeline.Pipeline;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepRunner;

import java.util.List;

PipelineStepRunner<String, String, PipelineStep<String, String>> loggingRunner =
        (input, output, step) -> {
            String result = step.apply(input, output); // wrap with try/catch, timing, caching, ...
            return result;
        };

Pipeline<String, String, PipelineStep<String, String>> pipeline = new Pipeline<>(
        List.of(PipelineStep.of("noop", (in, out) -> out)), loggingRunner) {
};
```

## Notes

- **Execution order = iterator() order:** the internal steps list order does not matter by itself; every run iterates via `iterator()`. Never return a shared iterator object — that would devastate thread safety.
- **Shareable between threads:** steps and the runner are `final` fields set at construction (safe publication); pipelines are expected to be long-lived singletons. Steps themselves run sequentially on the calling thread.
- **Exceptions abort the run:** a step exception propagates out of `apply()`; the `PipelineState` is then lost.
- **Debug timing:** per-step durations are recorded and logged at DEBUG level only when debug logging is on for the pipeline class — zero overhead otherwise.
- **toString():** prints `Name[step1 → step2 → ...]` using each step's `toString()`; handy for logs and tests.

## See Also

- [PipelineStep](PipelineStep.md) — step base class, `of()` lambda factory, feature annotations
- [PipelineState](PipelineState.md) — what `apply()` returns and how to inspect it
- [PipelineStepRunner](PipelineStepRunner.md) — the pluggable step invocation interface
- [ChainOfResponsibility](../ChainOfResponsibility.md) — no-accumulator specialization stopping on first non-null
- [PhasedPipeline](PhasedPipeline.md) — steps auto-sorted by declared phases
- [ValidationPipeline](ValidationPipeline.md) — boolean validation over a `Predicate` collection
- [Module README](../../../../../../README.md)
- Cucumber tests: [Pipeline.feature](../../../../../../src/test/resources/cucumber/Pipeline.feature)
