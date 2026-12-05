# StateMachineInMemoryRuntimePersister

`guru.nicks.commons.statemachine.StateMachineInMemoryRuntimePersister` — module `statemachine-starter`.

`StateMachineRuntimePersister` that stores state machine contexts in memory. For testing purposes only — wire it in place of a DB-backed runtime persister to run state machine scenarios without a database.

## Overview

- Extends `AbstractPersistingStateMachineInterceptor<S, E, T>` and implements `StateMachineRuntimePersister<S, E, T>`; `getInterceptor()` returns itself, so one bean serves both roles.
- `write(context, contextObj)` / `read(contextObj)` delegate to an internal [StateMachineInMemoryPersister](StateMachineInMemoryPersister.md) (keyed by `contextObj.toString()`).
- Type parameter `<T>` is the context object type — usually `String` (the machine ID).
- Registered in the machine configuration via `withPersistence().runtimePersister(...)`; `DefaultStateMachineService` uses it to restore machines.

## Quick Start

```java
import guru.nicks.commons.statemachine.StateMachineInMemoryRuntimePersister;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.statemachine.config.builders.StateMachineConfigurationConfigurer;
import org.springframework.statemachine.persist.StateMachineRuntimePersister;
import org.springframework.statemachine.service.DefaultStateMachineService;
import org.springframework.statemachine.service.StateMachineService;
import org.springframework.statemachine.config.StateMachineFactory;

@Configuration
public class OrderStateMachineTestConfig {

    @Bean
    public StateMachineRuntimePersister<OrderState, OrderEvent, String> orderStateMachineRuntimePersister() {
        return new StateMachineInMemoryRuntimePersister<>();
    }

    @Bean
    public StateMachineService<OrderState, OrderEvent> orderStateMachineService(
            StateMachineFactory<OrderState, OrderEvent> stateMachineFactory,
            StateMachineRuntimePersister<OrderState, OrderEvent, String> stateMachineRuntimePersister) {
        return new DefaultStateMachineService<>(stateMachineFactory, stateMachineRuntimePersister);
    }
}
```

## Examples

### Registering in the machine configuration

```java
import guru.nicks.commons.statemachine.StateMachineInMemoryRuntimePersister;

import org.springframework.statemachine.config.EnumStateMachineConfigurerAdapter;
import org.springframework.statemachine.config.builders.StateMachineConfigurationConfigurer;
import org.springframework.statemachine.persist.StateMachineRuntimePersister;

public class OrderStateMachineConfig
        extends EnumStateMachineConfigurerAdapter<OrderState, OrderEvent> {

    @Override
    public void configure(StateMachineConfigurationConfigurer<OrderState, OrderEvent> config)
            throws Exception {
        config.withConfiguration()
                .and()
                .withPersistence()
                    .runtimePersister(new StateMachineInMemoryRuntimePersister<>());
    }
}
```

### Swapping for production

The bean type is what matters — replace the in-memory instance with a JPA/Redis-backed `StateMachineRuntimePersister<OrderState, OrderEvent, String>` and everything downstream ([StateMachineAware](StateMachineAware.md) implementations, `DefaultStateMachineService`) keeps working unchanged.

## Notes

- Persistence here is by-reference within one JVM: no serialization, nothing survives a restart, nothing is shared across instances.
- Runtime persisting intercepts state changes as they happen — contexts are written during transitions, not only on explicit `write` calls.
- `write` / `read` declare `throws Exception` (interface contract); the in-memory implementation never actually throws.

## See Also

- [StateMachineInMemoryPersister](StateMachineInMemoryPersister.md) — the underlying `StateMachinePersist`
- [StateMachineAware](StateMachineAware.md) — end-to-end wiring including this persister
- [CommonsKryoAutoConfiguration](config/CommonsKryoAutoConfiguration.md) — Kryo fix for serialized persistence
- [Module README](../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
