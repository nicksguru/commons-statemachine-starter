# StateMachineLoggingMonitor

`guru.nicks.commons.statemachine.StateMachineLoggingMonitor` — module `statemachine-starter`.

State machine monitor that logs how long transitions and actions take. Register it in `withMonitoring().monitor(...)` when you need lightweight timing observability without metrics infrastructure.

## Overview

- Extends `AbstractStateMachineMonitor<S, E>` (`<S>` state, `<E>` event types).
- `transition(StateMachine, Transition, long duration)` — logs `Transition from <from> to <to> took <duration>`; source/target may be `null` during initialization, which is handled.
- `action(StateMachine, Function<StateContext, Mono<Void>>, long duration)` — logs `Last action took <duration>`.
- Durations (milliseconds) are formatted human-readably via `TimeUtils.humanFormatDuration` (a helper from another module of this project).
- Everything is logged at `DEBUG` level with the state machine ID as prefix: `[<machineId>] ...`.
- Stateless — one instance can be shared; typically created inline in the configuration.

## Quick Start

```java
import guru.nicks.commons.statemachine.StateMachineLoggingMonitor;

import org.springframework.statemachine.config.EnumStateMachineConfigurerAdapter;
import org.springframework.statemachine.config.builders.StateMachineConfigurationConfigurer;

public class OrderStateMachineConfig
        extends EnumStateMachineConfigurerAdapter<OrderState, OrderEvent> {

    @Override
    public void configure(StateMachineConfigurationConfigurer<OrderState, OrderEvent> config)
            throws Exception {
        config.withConfiguration()
                .and()
                .withMonitoring()
                    .monitor(new StateMachineLoggingMonitor<>());
    }
}
```

Sample output:

```text
[orderId:1] Transition from NEW to PAID took 12 ms
[orderId:1] Last action took 8 ms
```

## Examples

### Combining with listeners and persistence

The monitor slots into the same configuration chain as listeners and persisters (full wiring in [StateMachineAware](StateMachineAware.md)):

```java
import guru.nicks.commons.statemachine.StateMachineLoggingMonitor;

import org.springframework.statemachine.config.EnumStateMachineConfigurerAdapter;
import org.springframework.statemachine.config.builders.StateMachineConfigurationConfigurer;

public class OrderStateMachineConfig
        extends EnumStateMachineConfigurerAdapter<OrderState, OrderEvent> {

    @Override
    public void configure(StateMachineConfigurationConfigurer<OrderState, OrderEvent> config)
            throws Exception {
        config.withConfiguration()
                .listener(new OrderStateMachineListener(orderRepository))
                .and()
                .withPersistence()
                    .runtimePersister(orderStateMachineRuntimePersister())
                .and()
                .withMonitoring()
                    .monitor(new StateMachineLoggingMonitor<>());
    }
}
```

## Notes

- `null` from/to states in the transition log line are expected during machine initialization, not a bug.
- Monitor callbacks do not influence machine behavior — a slow/failing logger never blocks transitions.
- Enable the `DEBUG` level for your logging setup to actually see these lines; at default levels the monitor is silent.

## See Also

- [StateMachineAware](StateMachineAware.md) — full configuration wiring including this monitor
- [StateMachineGraphVisualizer](StateMachineGraphVisualizer.md) — static view of the same machine
- [ExtendedState](domain/ExtendedState.md) — last-exception tracking in listeners
- [Module README](../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
