# StateMachineStartCompletionListener

`guru.nicks.commons.statemachine.StateMachineStartCompletionListener` — module `statemachine-starter`.

Listener that lets you wait until a state machine's asynchronous start completes — i.e. until its state becomes non-null. Spring Statemachine starts machines reactively; this class makes the wait synchronous.

## Overview

- Extends `StateMachineListenerAdapter<S, E>`; exposes the internal `CountDownLatch` via `getStartLock()`.
- `stateMachineStarted(StateMachine)` removes itself from the machine and counts down the latch.
- `static waitForStateMachineStart(StateMachine<S, E>)` — the main entry point:
    1. attaches a fresh listener to the machine,
    2. calls `startReactively().block()`,
    3. awaits the latch (re-interrupts the thread if interrupted),
    4. verifies `stateMachine.getState().getId()` is non-null.
- Used by [StateMachineAware](StateMachineAware.md) implementations inside `waitForStateMachineStart(ID)`.

## Quick Start

```java
import guru.nicks.commons.statemachine.StateMachineStartCompletionListener;

import org.springframework.statemachine.StateMachine;
import org.springframework.statemachine.config.StateMachineFactory;

StateMachineFactory<OrderState, OrderEvent> factory = /* injected */;
StateMachine<OrderState, OrderEvent> stateMachine = factory.getStateMachine();

StateMachineStartCompletionListener.waitForStateMachineStart(stateMachine);
// stateMachine.getState() is now guaranteed non-null
```

## Examples

### Acquire → hydrate → start (service-layer pattern)

Set context before starting: machine state restored from persistence is applied by the start, and the listener guarantees completion (this mirrors the module's Cucumber test service):

```java
import guru.nicks.commons.statemachine.StateMachineStartCompletionListener;

import org.springframework.statemachine.StateMachine;
import org.springframework.statemachine.service.StateMachineService;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class OrderService {

    private final StateMachineService<OrderState, OrderEvent> orderStateMachineService;

    public StateMachine<OrderState, OrderEvent> waitForStateMachineStart(UUID orderId) {
        var stateMachine = orderStateMachineService
                .acquireStateMachine("orderId:" + orderId, false);

        // set extended-state context BEFORE starting - see Notes
        OrderExtendedState.ORDER_ID.saveInStateMachine(stateMachine, orderId);

        StateMachineStartCompletionListener.waitForStateMachineStart(stateMachine);
        return stateMachine;
    }
}
```

### Manual listener usage

The instance form is available when you prefer to drive the lifecycle yourself:

```java
import guru.nicks.commons.statemachine.StateMachineStartCompletionListener;

import org.springframework.statemachine.StateMachine;

var listener = new StateMachineStartCompletionListener<OrderState, OrderEvent>();
stateMachine.addStateListener(listener);
stateMachine.startReactively().block();
listener.getStartLock().await();   // released by stateMachineStarted(...)
```

## Notes

- Do NOT use `resetStateMachineReactively()` to initialize machine context: such action is not intercepted by the persistence interceptor and the context will not be persisted. Set context first (e.g. via [ExtendedState](domain/ExtendedState.md) helpers), then start.
- `waitForStateMachineStart` throws `NullPointerException` if the machine state is still `null` after waiting — meaning the listener was not installed or did not work as expected.
- The listener detaches itself after the first `stateMachineStarted` callback; reuse the static helper per machine instance rather than keeping listeners around.
- Interruption while awaiting is logged and the interrupt flag restored; the subsequent null-state check still applies.

## See Also

- [StateMachineAware](StateMachineAware.md) — `waitForStateMachineStart(ID)` built on this class
- [ExtendedState](domain/ExtendedState.md) — setting context before start
- [StateMachineInMemoryRuntimePersister](StateMachineInMemoryRuntimePersister.md) — persistence used with this start pattern
- [Module README](../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
