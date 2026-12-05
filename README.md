# [Nicks.Guru](https://nicks.guru) Commons Design Patterns

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/design-patterns?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/design-patterns?label=&color=orange&cacheSeconds=10800)

Implementation of various design patterns.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
      <groupId>guru.nicks.commons</groupId>
      <artifactId>design-patterns</artifactId>
  </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-design-patterns/apidocs).

This software adheres to the BDD (Behavior-Driven Development) approach. See module usage examples in Cucumber
test [scenarios](src/test/resources/cucumber/) and [steps](src/test/java/guru/nicks/cucumber/).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.designpattern` — core patterns

| Class                                                                                               | Purpose                                                                                                            |
|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| [ChainOfResponsibility](docs/guru/nicks/commons/designpattern/ChainOfResponsibility.md)             | Chain of Responsibility: run steps until one returns non-null (a `Pipeline` with no accumulator)                   |
| [NestedBuilder](docs/guru/nicks/commons/designpattern/NestedBuilder.md)                             | Base class for builders nested in a parent builder; `and()` returns to the parent fluent chain                     |
| [SubclassBeforeSuperclassMap](docs/guru/nicks/commons/designpattern/SubclassBeforeSuperclassMap.md) | Thread-safe `LinkedHashMap` decorator keeping subclass keys before superclass keys, with closest-superclass lookup |

#### `guru.nicks.commons.designpattern.iterator` — thread-safe iterators

| Class                                                                                                          | Purpose                                                                                        |
|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| [ThreadSafeInfiniteIterator](docs/guru/nicks/commons/designpattern/iterator/ThreadSafeInfiniteIterator.md)     | Thread-safe iterator cycling an `Iterable` forever (round-robin)                               |
| [ThreadSafeListOffsetIterator](docs/guru/nicks/commons/designpattern/iterator/ThreadSafeListOffsetIterator.md) | Thread-safe iterator over a `List` starting at an offset, wrapping to the start, one full pass |

#### `guru.nicks.commons.designpattern.pipeline` — pipelines

| Class                                                                                                | Purpose                                                                                                            |
|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| [PhasedPipeline](docs/guru/nicks/commons/designpattern/pipeline/PhasedPipeline.md)                   | Pipeline sorting steps once by the position of each step's phase in a declared phases array                        |
| [Pipeline](docs/guru/nicks/commons/designpattern/pipeline/Pipeline.md)                               | Sequential step pipeline with stop hook, pluggable step runner and per-step debug timing                           |
| [PipelineState](docs/guru/nicks/commons/designpattern/pipeline/PipelineState.md)                     | Per-run pipeline state: input, output, executed step count and durations                                           |
| [PipelineStep](docs/guru/nicks/commons/designpattern/pipeline/PipelineStep.md)                       | Abstract pipeline step (`BiFunction`): original input + accumulator in, new accumulator out; `of()` lambda factory |
| [PipelineStepFeature](docs/guru/nicks/commons/designpattern/pipeline/PipelineStepFeature.md)         | Annotation marking `PipelineStep` getters as features shown in step names / logs                                   |
| [PipelineStepFeatureImpl](docs/guru/nicks/commons/designpattern/pipeline/PipelineStepFeatureImpl.md) | Internal cached reflection holder of step features (name + value getter)                                           |
| [PipelineStepRunner](docs/guru/nicks/commons/designpattern/pipeline/PipelineStepRunner.md)           | Functional wrapper around step execution (before / after / instead, e.g. caching)                                  |
| [ValidationPipeline](docs/guru/nicks/commons/designpattern/pipeline/ValidationPipeline.md)           | Ready-made chain stopping at the first failed predicate; output is a non-null `Boolean`                            |

#### `guru.nicks.commons.designpattern.visitor` — reflection-based visitors

| Class                                                                                                       | Purpose                                                                                                       |
|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| [ReflectionVisitor](docs/guru/nicks/commons/designpattern/visitor/ReflectionVisitor.md)                     | Reflection visitor: dispatches `apply()` to the closest-typed `visit()` method via `@ReflectionVisitorMethod` |
| [ReflectionVisitorDefinition](docs/guru/nicks/commons/designpattern/visitor/ReflectionVisitorDefinition.md) | Validated visitor method definition with `MethodHandle` dispatch (internal plumbing)                          |
| [ReflectionVisitorMethod](docs/guru/nicks/commons/designpattern/visitor/ReflectionVisitorMethod.md)         | Marker annotation for `visit()` methods picked up by reflection visitors                                      |
| [StatefulReflectionVisitor](docs/guru/nicks/commons/designpattern/visitor/StatefulReflectionVisitor.md)     | Reflection visitor with per-call mutable state, keeping visitor methods instance-stateless                    |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
