# ValidationPipeline

`guru.nicks.commons.designpattern.pipeline.ValidationPipeline` — module `commons-design-patterns`.

Ready-made chain-of-responsibility pipeline for boolean validation: a collection of `Predicate`s is turned into pipeline steps, execution stops at the first failure, and after `apply(...)` the `PipelineState.getOutput()` holds the final (non-null) `Boolean` result. Use it when several cheap checks should short-circuit on the first violation.

## Overview

- `ValidationPipeline.of(Collection<Predicate<T>>)` — the only way to construct (the constructor is private); predicates run in collection order.
- Internally a `ChainOfResponsibility<I, Boolean, PipelineStep<I, Boolean>>`: each predicate step returns `null` (= valid, pass on) or `FALSE` (= invalid, stop the chain).
- `apply(input)` post-processes the state: a `null` output (all predicates passed) is converted to `Boolean.TRUE`, so the result is always non-null.
- Nothing else is overridden — ordering, timing and state semantics come from `ChainOfResponsibility`/`Pipeline`.

## Quick Start

```java
import guru.nicks.commons.designpattern.pipeline.PipelineState;
import guru.nicks.commons.designpattern.pipeline.ValidationPipeline;

import java.util.List;

ValidationPipeline<String> pipeline = ValidationPipeline.of(List.of(
        s -> s != null,
        s -> s.length() > 3));

pipeline.apply("hello").getOutput(); // -> true   (all predicates passed)
pipeline.apply("ab").getOutput();    // -> false  (2nd predicate failed, chain stopped)
```

## Examples

### Short-circuit behavior

The failing predicate is the last one that runs — `PipelineState.getExecutedStepCount()` proves the chain stopped early.

```java
import guru.nicks.commons.designpattern.pipeline.PipelineState;
import guru.nicks.commons.designpattern.pipeline.ValidationPipeline;

import java.util.List;

ValidationPipeline<Integer> pipeline = ValidationPipeline.of(List.of(
        n -> n > 0,
        n -> n % 2 == 0,
        n -> n < 1_000_000));

PipelineState<Integer, Boolean> state = pipeline.apply(-5);
state.getOutput();             // -> false  (2nd predicate: '-5 % 2' != 0)
state.getExecutedStepCount();  // -> 2      (3rd predicate never ran)
```

### All predicates pass

When no predicate fails, every step returns null (interpreted as "no objection"), the chain runs to the end, and `apply(...)` converts the final null into `TRUE`.

```java
import guru.nicks.commons.designpattern.pipeline.ValidationPipeline;

import java.util.List;

ValidationPipeline<String> pipeline = ValidationPipeline.of(List.of(
        s -> s != null,
        s -> s.length() > 3));

pipeline.apply("hello").getOutput();          // -> true
pipeline.apply((String) null).getOutput();    // -> false  (1st predicate fails)
```

## Notes

- **Result is never null:** the null-to-TRUE conversion happens inside the overridden `apply(...)` — callers can rely on a non-null `Boolean` in `PipelineState.getOutput()`.
- **Predicates must not throw:** unlike nullable-tolerant checks, a predicate exception propagates and aborts the pipeline without a boolean result.
- **Private constructor:** use the static `of(...)` factory; this keeps the step plumbing (null = pass, FALSE = stop) out of user code.
- **Order matters:** predicates execute in the collection's iteration order — put cheap checks first.

## See Also

- [ChainOfResponsibility](../ChainOfResponsibility.md) — the stop-on-non-null mechanism this class builds on
- [Pipeline](Pipeline.md) — base execution semantics
- [PipelineStep](PipelineStep.md) — how the predicate steps are represented
- [PipelineState](PipelineState.md) — the returned state (executed step count, output)
- [Module README](../../../../../../README.md)
