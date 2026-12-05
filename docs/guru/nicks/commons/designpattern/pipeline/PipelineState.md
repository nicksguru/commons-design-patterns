# PipelineState

`guru.nicks.commons.designpattern.pipeline.PipelineState` — module `commons-design-patterns`.

Mutable per-run state of a pipeline: the original input, the intermediate/final output (what the last executed step returned), the number of executed steps and — when timing is enabled — per-step durations. `Pipeline.apply(Object)` creates it, mutates it while running, and returns it; callers inspect it only after the pipeline completes.

## Overview

- `getInput()` — the pipeline input as passed to `apply(...)`; `getOutput()` / `setOutput(...)` — Lombok-generated accessors for the accumulator.
- `getExecutedStepCount()` — how many steps actually ran (early stops included).
- `getStepDurations()` — list of `StepDuration` records (`stepName()`, `durationMillis()`); a list, not a map, because the same step object may be queued multiple times.
- `getMillisElapsed()` — running total of recorded durations; `isTimingEnabled()` tells whether timing was on at all.
- `runStep(step, runner)` — public method executing one step via the given `PipelineStepRunner` and recording its duration.
- Thread-confined by design: created, mutated and read by the single thread running `apply(...)` — plain non-volatile fields, no synchronization.

## Quick Start

```java
import guru.nicks.commons.designpattern.pipeline.PipelineState;
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepRunner;

PipelineState<String, String> state = new PipelineState<>("hello", 1, true); // timing on

state.runStep(
        PipelineStep.of("uppercase", (input, output) -> input.toUpperCase()),
        (input, output, step) -> step.apply(input, output));

state.getOutput();            // -> "HELLO"
state.getExecutedStepCount(); // -> 1
```

## Examples

### Inspecting a completed pipeline run

`Pipeline.apply(...)` returns the final state; the step durations are only filled when debug logging was enabled for the pipeline class (the flag is captured once, at state creation).

```java
import guru.nicks.commons.designpattern.pipeline.PipelineState;

PipelineState<String, Integer> state = somePipeline.apply("12345");

state.getInput();             // -> "12345"
state.getOutput();            // -> 4321 (whatever the last step produced)
state.getExecutedStepCount(); // -> number of steps that ran before any stop condition

for (PipelineState.StepDuration duration : state.getStepDurations()) {
    duration.stepName();       // step name as printed by PipelineStep.toString()
    duration.durationMillis(); // milliseconds spent in that step
}
state.getMillisElapsed();     // sum of the recorded durations (0 when timing disabled)
```

### Timing on vs off

The constructor decides whether timestamps are taken at all. With timing disabled, `getStepDurations()` stays empty and `getMillisElapsed()` stays 0 — no per-step overhead.

```java
import guru.nicks.commons.designpattern.pipeline.PipelineState;

var timed = new PipelineState<>("hello", 2, true);  // durations recorded
var silent = new PipelineState<>("hello", 2, false); // no timestamps, empty durations
```

## Notes

- **Output starts as null:** before any step runs (and if the first step does not set it), `getOutput()` is `null` — the Javadoc of `Pipeline.shouldStop(...)` relies on this.
- **Timing granularity:** durations are wall-clock milliseconds (`System.currentTimeMillis()`), chosen deliberately over nanos for speed; they only exist to feed the DEBUG log in `Pipeline.apply(...)`.
- **Step names cost nothing when disabled:** `step.toString()` (used for `StepDuration.stepName()`) is only computed when trace logging is on or timing is enabled.
- **Not for concurrent reading:** the state is thread-confined — share it between threads only after the pipeline has completed.

## See Also

- [Pipeline](Pipeline.md) — creates and drives this state
- [PipelineStep](PipelineStep.md) — the steps recorded here
- [PipelineStepRunner](PipelineStepRunner.md) — invoked by `runStep(...)`
- [Module README](../../../../../../README.md)
