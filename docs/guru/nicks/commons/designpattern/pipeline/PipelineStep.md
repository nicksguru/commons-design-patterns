# PipelineStep

`guru.nicks.commons.designpattern.pipeline.PipelineStep` — module `commons-design-patterns`.

Abstract base class for pipeline steps: a `BiFunction<I, O, O>` whose 1st argument is always the original pipeline input and whose 2nd argument is the accumulator (initially `null`) that each step replaces with a new instance. Reach for it when defining steps for `Pipeline` and its specializations; use the static `of(...)` factory for quick lambda steps.

## Overview

- `apply(I pipelineInput, O previousStepResult)` — the contract: return a new `O` (create a new object instead of mutating the accumulator).
- `PipelineStep.of(String name, BiFunction<I, O, O>)` — creates an anonymous step out of a lambda, with the given name appearing in logs.
- `getName()` — step name for logs; default returns the class simple name.
- `toString()` — pretty-prints the name plus any `@PipelineStepFeature` values (`Name{feature=val, ...}`); the result is cached, overload it for dynamic behavior.
- `getFeaturesValues()` — unmodifiable map of the current feature values (may differ from call to call).
- Steps are classes (not interfaces) only because of the cached `toString()`; declaring a dedicated base step class per pipeline avoids repeating generic types.

## Quick Start

```java
import guru.nicks.commons.designpattern.pipeline.PipelineStep;

PipelineStep<String, String> step = PipelineStep.of("uppercase", (input, output) -> input.toUpperCase());

step.getName();           // -> "uppercase"
step.apply("hello", null); // -> "HELLO"   (1st step of a pipeline would receive null as 'output')
```

## Examples

### Named step class with features

Annotate public no-argument getters with `@PipelineStepFeature` to enrich logs and `toString()` with live step capabilities. `false`/`null` features are omitted; `true` is rendered as `yes`; feature names derive from the getter names (prefix stripped, then un-capitalized).

```java
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepFeature;

import java.util.Map;

public class CachingStep extends PipelineStep<String, String> {

    @PipelineStepFeature
    public boolean isCacheable() { // feature name derived: 'cacheable'
        return true;
    }

    @PipelineStepFeature(name = "retries")
    public int getRetryCount() {   // explicit name overrides the derived one
        return 3;
    }

    @Override
    public String apply(String input, String output) {
        return input + output;
    }
}

new CachingStep().toString();          // -> "CachingStep{cacheable=yes, retries=3}"
new CachingStep().getFeaturesValues(); // -> {cacheable=yes, retries=3}
```

### Dedicated base step class per pipeline

This avoids repeating `<String, String>` in every step declaration; the pipeline then only needs one generic parameter for steps.

```java
import guru.nicks.commons.designpattern.pipeline.PipelineStep;

public class TextSteps {

    public abstract static class Step extends PipelineStep<String, String> {
    }

    public static final class Trim extends Step {
        @Override
        public String apply(String input, String output) {
            return input.trim();
        }
    }
}
```

## Notes

- **First step gets null:** the accumulator starts as `null`; steps must handle that (usually by ignoring it and working off the pipeline input).
- **Immutability contract:** the Javadoc insists on creating a new output object instead of changing the state of the existing accumulator.
- **toString() is cached once:** computed lazily on first call and stored in an `AtomicReference`; if the step needs dynamic rendering, overload `toString()`.
- **Feature getters must be public and argument-less** — non-public getters are rejected at registration time by `PipelineStepFeatureImpl`.
- **Anonymous steps via of():** the factory exists precisely so that `PipelineStep.of("name", fn)` reads well in pipeline constructors; the name replaces the default class simple name.

## See Also

- [Pipeline](Pipeline.md) — how steps are executed and ordered
- [PipelineState](PipelineState.md) — per-run state including step durations
- [PipelineStepFeature](PipelineStepFeature.md) — the annotation behind feature rendering
- [PipelineStepFeatureImpl](PipelineStepFeatureImpl.md) — internal feature discovery/read machinery
- [PhasedPipeline](PhasedPipeline.md) — its `Step` subclass adds a phase dimension
- [Module README](../../../../../../README.md)
- Cucumber tests: [PipelineStep.feature](../../../../../../src/test/resources/cucumber/PipelineStep.feature)
