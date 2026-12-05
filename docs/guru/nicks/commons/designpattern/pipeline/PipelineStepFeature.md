# PipelineStepFeature

`guru.nicks.commons.designpattern.pipeline.PipelineStepFeature` — module `commons-design-patterns`.

Runtime method annotation marking getters in `PipelineStep` subclasses as *features*: name/value pairs that enrich step logging and `PipelineStep.toString()` (rendered as `Name{feature=val, ...}`). Use it when you want every pipeline log line to self-describe its steps (cacheable, async, retries, phase, ...).

## Overview

- `@Target(METHOD)`, `@Retention(RUNTIME)`, `@Documented`.
- `name()` — explicit feature name; if omitted, derived from the method name by stripping the first prefix among `get`, `is`, `has`, `have`, `can`, `may`, `should`, `must`, `wants`, `want` and un-capitalizing the rest (`getFeatureX` → `featureX`).
- `value()` — Spring `@AliasFor("name")`, so `@PipelineStepFeature("retries")` is the same as `@PipelineStepFeature(name = "retries")`.
- `FEATURE_METHOD_NAME_PATTERN` — public constant regex used for the prefix stripping.
- Marked getters must be publicly accessible and take no arguments (enforced at registration time by `PipelineStepFeatureImpl`).
- Rendering rules (applied by `PipelineStepFeatureImpl`): `true` → `"yes"`, `false`/`null` → omitted — defaults don't need to be mentioned.

## Quick Start

```java
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepFeature;

public class ApiCallStep extends PipelineStep<String, String> {

    @PipelineStepFeature
    public boolean isCacheable() { // derived feature name: 'cacheable'
        return true;
    }

    @Override
    public String apply(String input, String output) {
        return input;
    }
}

new ApiCallStep().toString(); // -> "ApiCallStep{cacheable=yes}"
```

## Examples

### Explicit names and value aliases

```java
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepFeature;

public class FetchStep extends PipelineStep<String, String> {

    @PipelineStepFeature("retries") // 'value' is an alias for 'name'
    public int getMaxAttempts() {
        return 5;
    }

    @PipelineStepFeature(name = "async")
    public boolean isParallelExecution() {
        return false; // false is omitted from the output
    }

    @Override
    public String apply(String input, String output) {
        return input;
    }
}

new FetchStep().toString(); // -> "FetchStep{retries=5}"   (async=false is not mentioned)
```

### Prefix stripping rules

Without an explicit name, the feature name comes from the method name with the first matching prefix removed, then un-capitalized: `isCacheable` → `cacheable`, `hasRetries` → `retries`, `wantsCompression` → `compression`, `mustValidate` → `validate`. A method name without any known prefix keeps its full name (un-capitalized) as the feature name.

## Notes

- **Public no-arg getters only:** the feature value is read reflectively via `Method.invoke` from another class, so non-public or parameterized getters are rejected at registration.
- **Values are read on demand:** every `getFeaturesValues()` call may yield different results; only the composed `toString()` string is cached by `PipelineStep`.
- **Multiple values per name:** if several getters share a feature name (or a value is an `Iterable`), the values are merged into a deduplicated set in encounter order — handled by `PipelineStepFeatureImpl.readFeatureValue(...)`.
- **Same annotation powers `PhasedPipeline`:** its `Step.getPhase()` is annotated, so phase names appear automatically in pipeline `toString()` output.

## See Also

- [PipelineStep](PipelineStep.md) — where features are collected and rendered
- [PipelineStepFeatureImpl](PipelineStepFeatureImpl.md) — discovery, caching and value reading
- [PhasedPipeline](PhasedPipeline.md) — built-in `phase` feature
- [Module README](../../../../../../README.md)
