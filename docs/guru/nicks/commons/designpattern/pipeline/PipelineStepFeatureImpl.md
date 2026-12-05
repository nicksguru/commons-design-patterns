# PipelineStepFeatureImpl

`guru.nicks.commons.designpattern.pipeline.PipelineStepFeatureImpl` — module `commons-design-patterns`.

Immutable holder of a single pipeline step feature — a name plus a reflective value getter — with per-class discovery of `@PipelineStepFeature` methods cached in Caffeine. This is mostly internal plumbing behind `PipelineStep.toString()` and `PipelineStep.getFeaturesValues()`; reach for it only when you need the feature list of a step class directly.

## Overview

- Lombok `@Value` + `@Builder(toBuilder = true)`: fields `name` and `valueGetter` (a `Function<PipelineStep<?, ?>, Object>`).
- `findFeatures(Class<? extends PipelineStep>)` — scans the given step class for `@PipelineStepFeature` getters (cached per class, weak keys so unloaded classes can be GC'd).
- `readFeatureValue(PipelineStep, Map<String, Object>)` — reads the current value into the given map: nulls are skipped, `true` becomes `"yes"`, `false` becomes null (omitted), and same-named duplicates collapse into a deduplicated `LinkedHashSet` (single values stay bare).
- Validation at registration: feature getters must be public with zero parameters; getter failures throw `IllegalArgumentException`.
- The cache uses raw `PipelineStep` keys because of type erasure.

## Quick Start

```java
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepFeature;
import guru.nicks.commons.designpattern.pipeline.PipelineStepFeatureImpl;

import java.util.List;
import java.util.Map;
import java.util.TreeMap;

public class MyStep extends PipelineStep<String, String> {

    @PipelineStepFeature
    public boolean isCacheable() {
        return true;
    }

    @Override
    public String apply(String input, String output) {
        return input;
    }
}

List<PipelineStepFeatureImpl> features = PipelineStepFeatureImpl.findFeatures(MyStep.class);

Map<String, Object> values = new TreeMap<>();
features.forEach(feature -> feature.readFeatureValue(new MyStep(), values));
// values -> {cacheable=yes}
```

## Examples

### Building a feature programmatically

The Lombok builder allows constructing features without reflection — handy for custom step introspection tools.

```java
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepFeatureImpl;

PipelineStepFeatureImpl feature = PipelineStepFeatureImpl.builder()
        .name("priority")
        .valueGetter(step -> 42) // read from any PipelineStep at any time
        .build();

feature.getName(); // -> "priority"
```

### Reading into an existing map

`readFeatureValue` uses `putIfAbsent` semantics and merges repeated reads of the same name: multiple values accumulate into a deduplicated set in encounter order, while a single unique value is stored as-is. Bridge methods of generic getters return the same value and are deduplicated silently.

```java
import guru.nicks.commons.designpattern.pipeline.PipelineStep;
import guru.nicks.commons.designpattern.pipeline.PipelineStepFeatureImpl;

import java.util.HashMap;
import java.util.Map;

Map<String, Object> container = new HashMap<>();
PipelineStepFeatureImpl priority = PipelineStepFeatureImpl.builder()
        .name("priority")
        .valueGetter(step -> 1)
        .build();

priority.readFeatureValue(someStep, container);
container.get("priority"); // -> 1   (absent before -> stored as-is, not [1])

priority.readFeatureValue(someStep, container); // same value again -> still bare 1, no duplicates
```

## Notes

- **Prefer the public API:** `PipelineStep.getFeaturesValues()` and `PipelineStep.toString()` call this class internally — only use it directly for custom introspection.
- **Weak-key cache:** `findFeatures` results are cached per class with identity semantics and weak keys, so short-lived classes don't pin their classloaders.
- **Registration errors fail fast:** non-public or argument-carrying getters are rejected when the class is first scanned; a throwing getter surfaces as `IllegalArgumentException` at read time.
- **null values are skipped:** a feature whose getter returns null (or false) leaves no trace in the target map.

## See Also

- [PipelineStep](PipelineStep.md) — public feature API (`toString()`, `getFeaturesValues()`)
- [PipelineStepFeature](PipelineStepFeature.md) — the annotation being processed
- [Module README](../../../../../../README.md)
