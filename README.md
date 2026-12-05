# [Nicks.Guru](https://nicks.guru) Commons Spring State Machine Starter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/statemachine-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/statemachine-starter?label=&color=orange&cacheSeconds=10800)

Starter for working with Spring State Machine.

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
        <artifactId>state-machine-starter</artifactId>
    </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-statemachine-starter/apidocs).

This software adheres to the BDD (Behavior-Driven Development) approach. See module usage examples in Cucumber
test [scenarios](src/test/resources/cucumber/) and [steps](src/test/java/guru/nicks/cucumber/).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure,
so `guru.nicks.commons.statemachine.StateMachineAware` lives at
`docs/guru/nicks/commons/statemachine/StateMachineAware.md`).

#### `guru.nicks.commons.statemachine` — machine lifecycle helpers

| Class                                                                                                                | Purpose                                                                                 |
|----------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| [StateMachineAware](docs/guru/nicks/commons/statemachine/StateMachineAware.md)                                       | Per-entity machine access: synchronous event processing, state and extended-state reads |
| [StateMachineGraphVisualizer](docs/guru/nicks/commons/statemachine/StateMachineGraphVisualizer.md)                   | Renders the transition graph as PNG/SVG/DOT via GraphViz                                |
| [StateMachineInMemoryPersister](docs/guru/nicks/commons/statemachine/StateMachineInMemoryPersister.md)               | In-memory `StateMachinePersist` storage, for testing purposes only                      |
| [StateMachineInMemoryRuntimePersister](docs/guru/nicks/commons/statemachine/StateMachineInMemoryRuntimePersister.md) | In-memory `StateMachineRuntimePersister` for `withPersistence(...)`, testing only       |
| [StateMachineLoggingMonitor](docs/guru/nicks/commons/statemachine/StateMachineLoggingMonitor.md)                     | `DEBUG` logs of transition and action durations                                         |
| [StateMachineStartCompletionListener](docs/guru/nicks/commons/statemachine/StateMachineStartCompletionListener.md)   | Waits until a machine's asynchronous start completes (state becomes non-null)           |

#### `guru.nicks.commons.statemachine.action` — actions

| Class                                                                   | Purpose                                                                       |
|-------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [NoOpAction](docs/guru/nicks/commons/statemachine/action/NoOpAction.md) | Placeholder action freeing the error-handler slot in `action(Action, Action)` |

#### `guru.nicks.commons.statemachine.config` — auto-configuration

| Class                                                                                                       | Purpose                                                                                                 |
|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [CommonsKryoAutoConfiguration](docs/guru/nicks/commons/statemachine/config/CommonsKryoAutoConfiguration.md) | Primary `Kryo` bean with `registrationRequired=false`, fixing 'Class not registered' persistence errors |

#### `guru.nicks.commons.statemachine.domain` — domain helpers

| Class                                                                                         | Purpose                                                                          |
|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| [ExtendedState](docs/guru/nicks/commons/statemachine/domain/ExtendedState.md)                 | Typed extended-state variable keys (enums) plus last-exception read/save helpers |
| [StateMachineException](docs/guru/nicks/commons/statemachine/domain/StateMachineException.md) | Runtime exception thrown when state machine event processing fails               |

#### `org.springframework.statemachine.kryo` — upstream patch

| Class                                                                                                                      | Purpose                                                                 |
|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| [KryoStateMachineSerialisationService](docs/org/springframework/statemachine/kryo/KryoStateMachineSerialisationService.md) | Patched copy of the upstream Kryo service allowing unregistered classes |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
