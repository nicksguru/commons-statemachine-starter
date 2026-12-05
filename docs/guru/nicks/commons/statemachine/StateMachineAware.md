# StateMachineAware

`guru.nicks.commons.statemachine.StateMachineAware` — module `statemachine-starter`.

Interface for services that interact with a per-entity state machine (e.g. a CRUD service which also manages entity states). Implement it once per state machine to get event processing, state reads and extended-state reads out of the box.

## Overview

- Type parameters: `<S>` state (usually enum), `<E>` event (usually enum), `<P extends ExtendedState>` extended-state property type (enum implementing [ExtendedState](domain/ExtendedState.md)), `<ID>` entity ID type.
- `processEventInStateMachine(ID, E)` — sends an event and waits synchronously for the outcome: accepted, rejected by a transition-bound action, or rejected by the transition graph (mapped to `ConflictException`). Throws [StateMachineException](domain/StateMachineException.md) on any failure.
- `withStateMachine(ID, Function<StateMachine<S, E>, T>)` — abstract; acquires the machine, applies the function, releases the machine (waits until all asynchronous listeners have completed).
- `getStateFromStateMachine(ID)` — current state; `getExtendedStateFromStateMachine(ID, P, Class<T>)` — extended-state property (mainly for testing/debugging; business data belongs in the DB, written by actions or listeners).
- `waitForStateMachineStart(ID)` / `waitForStateMachineStop(ID)` — abstract; wrap `StateMachineService.acquireStateMachine(String, boolean)` / `releaseStateMachine(String)`.
- `getLog()` — logger named after the AOP target class (correct under proxies).

## Quick Start

Implement the interface over your own `StateMachineService` bean:

```java
import guru.nicks.commons.statemachine.StateMachineAware;
import guru.nicks.commons.statemachine.StateMachineStartCompletionListener;

import guru.nicks.commons.exception.http.NotFoundException;
import jakarta.annotation.Nullable;
import lombok.RequiredArgsConstructor;
import org.springframework.statemachine.StateMachine;
import org.springframework.statemachine.service.StateMachineService;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;
import java.util.function.Function;

@Service
@RequiredArgsConstructor
public class OrderService implements StateMachineAware<OrderState, OrderEvent, OrderExtendedState, UUID> {

    private final StateMachineService<OrderState, OrderEvent> orderStateMachineService;
    private final OrderRepository repository;

    @Transactional
    @Nullable
    @Override
    public <T> T withStateMachine(UUID orderId, Function<StateMachine<OrderState, OrderEvent>, T> mapper) {
        if (!repository.existsById(orderId)) {
            throw new NotFoundException();
        }

        var stateMachine = waitForStateMachineStart(orderId);
        T result = mapper.apply(stateMachine);
        waitForStateMachineStop(orderId);
        return result;
    }

    @Override
    public StateMachine<OrderState, OrderEvent> waitForStateMachineStart(UUID orderId) {
        var stateMachine = orderStateMachineService.acquireStateMachine("orderId:" + orderId, false);
        OrderExtendedState.ORDER_ID.saveInStateMachine(stateMachine, orderId);
        StateMachineStartCompletionListener.waitForStateMachineStart(stateMachine);
        return stateMachine;
    }

    @Override
    public void waitForStateMachineStop(UUID orderId) {
        orderStateMachineService.releaseStateMachine("orderId:" + orderId);
    }
}
```

Send events from anywhere by injecting the service and calling `processEventInStateMachine(orderId, OrderEvent.PAY)` — see the failure-handling example below.

## Examples

### End-to-end Spring Statemachine wiring

The starter provides the pieces; you assemble them in a configuration class. This wiring mirrors the module's own Cucumber test setup (states/events as enums, actions as beans, in-memory persistence for tests). The `<P>` type — `OrderExtendedState` — is a one-constant enum implementing `ExtendedState`, shown in [ExtendedState](domain/ExtendedState.md):

```java
import guru.nicks.commons.statemachine.StateMachineInMemoryRuntimePersister;
import guru.nicks.commons.statemachine.StateMachineLoggingMonitor;
import guru.nicks.commons.statemachine.action.NoOpAction;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.statemachine.action.Action;
import org.springframework.statemachine.config.EnableStateMachineFactory;
import org.springframework.statemachine.config.EnumStateMachineConfigurerAdapter;
import org.springframework.statemachine.config.StateMachineFactory;
import org.springframework.statemachine.config.builders.StateMachineConfigurationConfigurer;
import org.springframework.statemachine.config.builders.StateMachineStateConfigurer;
import org.springframework.statemachine.config.builders.StateMachineTransitionConfigurer;
import org.springframework.statemachine.persist.StateMachineRuntimePersister;
import org.springframework.statemachine.service.DefaultStateMachineService;
import org.springframework.statemachine.service.StateMachineService;

import java.util.EnumSet;

@Configuration
@EnableStateMachineFactory(name = "orderStateMachineFactory")
@RequiredArgsConstructor
public class OrderStateMachineConfig extends EnumStateMachineConfigurerAdapter<OrderState, OrderEvent> {

    private final OrderErrorHandlerAction errorHandlerAction;   // @Component Action bean
    private final OrderRepository orderRepository;

    private final Action<OrderState, OrderEvent> noOpAction = new NoOpAction<>();

    @Override
    public void configure(StateMachineConfigurationConfigurer<OrderState, OrderEvent> config) throws Exception {
        config.withConfiguration()
                .listener(new OrderStateMachineListener(orderRepository))
                .and()
                .withPersistence()
                    .runtimePersister(orderStateMachineRuntimePersister())
                .and()
                .withMonitoring()
                    .monitor(new StateMachineLoggingMonitor<>());
    }

    @Override
    public void configure(StateMachineStateConfigurer<OrderState, OrderEvent> states) throws Exception {
        states.withStates()
                .states(EnumSet.allOf(OrderState.class))
                .initial(OrderState.NEW);
    }

    @Override
    public void configure(StateMachineTransitionConfigurer<OrderState, OrderEvent> transitions) throws Exception {
        transitions
                .withExternal()
                    .source(OrderState.NEW)
                    .event(OrderEvent.PAY)
                    .target(OrderState.PAID)
                    .action(noOpAction, errorHandlerAction);   // 2nd action = error handler
    }

    @Bean
    public StateMachineService<OrderState, OrderEvent> orderStateMachineService(
            StateMachineFactory<OrderState, OrderEvent> stateMachineFactory,
            StateMachineRuntimePersister<OrderState, OrderEvent, String> stateMachineRuntimePersister) {
        return new DefaultStateMachineService<>(stateMachineFactory, stateMachineRuntimePersister);
    }

    @Bean
    public StateMachineRuntimePersister<OrderState, OrderEvent, String> orderStateMachineRuntimePersister() {
        return new StateMachineInMemoryRuntimePersister<>();
    }
}
```

### Failure handling and state reads

```java
import guru.nicks.commons.statemachine.domain.StateMachineException;

import guru.nicks.commons.exception.http.ConflictException;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.util.UUID;

@Service
@RequiredArgsConstructor
public class OrderQueryService {

    private final OrderService orderService;

    public void cancel(UUID orderId) {
        try {
            orderService.processEventInStateMachine(orderId, OrderEvent.CANCEL);
        } catch (StateMachineException e) {
            // cause: ConflictException (event not accepted in this state, no action ran),
            // or the exception thrown by a transition-bound action / the machine itself
        }
    }

    public OrderState currentState(UUID orderId) {
        return orderService.getStateFromStateMachine(orderId);
    }

    public UUID machineOrderId(UUID orderId) {
        return orderService.getExtendedStateFromStateMachine(
                orderId, OrderExtendedState.ORDER_ID, UUID.class);
    }
}
```

## Notes

- Event processing is asynchronous and non-transactional inside Spring Statemachine — transition-bound actions must start their own transactions if needed; `processEventInStateMachine` merely waits for the outcome.
- `withStateMachine` is deliberately transaction-demarcation-free: subclasses decide (the reference implementation above is `@Transactional` because of the existence check).
- The recommended `withStateMachine` flow: check that the entity exists (throw a `NotFoundException` subclass if not) → `waitForStateMachineStart` (succeeds for any ID, hence the check) → business logic → `waitForStateMachineStop`.
- Set extended-state context *before* starting the machine — `resetStateMachineReactively()` bypasses the persistence interceptor and the context would not be persisted. The machine ID string (e.g. `"orderId:" + orderId`) keys the `StateMachineService` cache and the persister.

## See Also

- [ExtendedState](domain/ExtendedState.md), [StateMachineException](domain/StateMachineException.md) — typed extended state, the event-failure exception
- [StateMachineStartCompletionListener](StateMachineStartCompletionListener.md) — synchronous machine start
- [StateMachineInMemoryRuntimePersister](StateMachineInMemoryRuntimePersister.md), [StateMachineInMemoryPersister](StateMachineInMemoryPersister.md) — test persistence
- [StateMachineLoggingMonitor](StateMachineLoggingMonitor.md), [StateMachineGraphVisualizer](StateMachineGraphVisualizer.md) — timing logs and graph rendering
- [NoOpAction](action/NoOpAction.md) — placeholder for error-handler actions
- [CommonsKryoAutoConfiguration](config/CommonsKryoAutoConfiguration.md) — Kryo serialization fix for persistence
- [Module README](../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
