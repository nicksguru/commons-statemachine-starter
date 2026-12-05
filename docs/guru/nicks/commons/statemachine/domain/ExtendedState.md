# ExtendedState

`guru.nicks.commons.statemachine.domain.ExtendedState` — module `statemachine-starter`.

Interface for typed keys of state machine context variables stored in Spring Statemachine's `org.springframework.statemachine.ExtendedState`. Implement it with an enum (one constant per variable) to avoid raw `String` keys, and use its static helpers to track the last machine exception.

## Overview

- `Class<?> getValueClass()` — the only abstract member; declares the value type of the variable (type-checked on save).
- `readFromStateMachine(StateMachine<?, ?>, Class<T>)` / `saveInStateMachine(StateMachine<?, ?>, @Nullable Object)` / `removeFromStateMachine(StateMachine<?, ?>)` — default typed read/save/remove; saving `null` removes the value, and a value of the wrong class is rejected with `IllegalArgumentException`.
- `LAST_EXCEPTION_KEY = "_lastException"` — reserved key for the last exception, which must be managed by a listener: cleared before entering a new state (`TRANSITION_START`), set on state machine error (caused by a transition-bound action).
- `static readLastExceptionFromStateMachine(StateMachine<?, ?>)` — returns the saved `Exception` or `null`.
- `static saveLastExceptionInStateMachine(StateMachine<?, ?>, @Nullable Exception)` — saves the exception (logging it at `ERROR` level) or clears it when `null`.

## Quick Start

Define the variables enum:

```java
import guru.nicks.commons.statemachine.domain.ExtendedState;

import lombok.Getter;
import lombok.RequiredArgsConstructor;

import java.util.UUID;

@Getter
@RequiredArgsConstructor
public enum OrderExtendedState implements ExtendedState {

    ORDER_ID(UUID.class);

    private final Class<?> valueClass;

}
```

Read and write through the machine:

```java
import guru.nicks.commons.statemachine.domain.ExtendedState;

import org.springframework.statemachine.StateMachine;

import java.util.UUID;

public class OrderMachineOps {

    public void tagMachine(StateMachine<OrderState, OrderEvent> stateMachine, UUID orderId) {
        OrderExtendedState.ORDER_ID.saveInStateMachine(stateMachine, orderId);
    }

    public UUID readOrderId(StateMachine<OrderState, OrderEvent> stateMachine) {
        return OrderExtendedState.ORDER_ID.readFromStateMachine(stateMachine, UUID.class);
    }

    public Exception lastError(StateMachine<OrderState, OrderEvent> stateMachine) {
        return ExtendedState.readLastExceptionFromStateMachine(stateMachine);
    }
}
```

## Examples

### Listener contract: clear on transition start, read on change

The exception key follows a strict lifecycle — this is how the module's own test listener manages it:

```java
import guru.nicks.commons.statemachine.domain.ExtendedState;

import org.springframework.statemachine.StateContext;
import org.springframework.statemachine.listener.StateMachineListenerAdapter;

public class OrderStateMachineListener
        extends StateMachineListenerAdapter<OrderState, OrderEvent> {

    @Override
    public void stateContext(StateContext<OrderState, OrderEvent> stateContext) {
        switch (stateContext.getStage()) {
            case TRANSITION_START:
                // clear the previous exception before entering the new state
                ExtendedState.saveLastExceptionInStateMachine(stateContext.getStateMachine(), null);
                break;

            case EXTENDED_STATE_CHANGED:
                var e = ExtendedState.readLastExceptionFromStateMachine(stateContext.getStateMachine());
                if (e != null) {
                    // a transition-bound action failed - surface it
                }
                break;

            default:
                break;
        }
    }
}
```

### Error-handler action writing the exception

The exception appears in the extended state only if an error-handler action (2nd action of the transition) saves it — see [NoOpAction](../action/NoOpAction.md) for the placeholder pattern:

```java
import guru.nicks.commons.statemachine.domain.ExtendedState;

import org.springframework.statemachine.StateContext;
import org.springframework.stereotype.Component;

@Component
public class OrderErrorHandlerAction implements OrderAction {

    @Override
    public void execute(StateContext<OrderState, OrderEvent> context) {
        var e = new RuntimeException("Transition failed");
        ExtendedState.saveLastExceptionInStateMachine(context.getStateMachine(), e);
    }
}
```

## Notes

- `readFromStateMachine` can return `null` (absent variable); `saveInStateMachine` never accepts `null` as a stored value — it removes the key instead, because the underlying map may reject nulls.
- `saveInStateMachine` validates the value against `getValueClass()` — storing a `String` under an `UUID.class`-typed variable throws `IllegalArgumentException`.
- The static last-exception helpers use the raw `String` key `_lastException`, deliberately outside the enum.
- Listener exceptions (DB down, missing beans, etc.) do not affect machine behavior and are not propagated — persist entity state changes defensively.
- It is impossible to distinguish "event did not match the graph" from "action failed" in `eventNotAccepted(...)`; the error-handler action is the reliable way to catch transition errors (and `StateMachineAware.processEventInStateMachine` relies on it).

## See Also

- [StateMachineAware](../StateMachineAware.md) — consumes extended state (ORDER_ID-style tagging before start, last-exception checks)
- [NoOpAction](../action/NoOpAction.md) — enables error-handler actions
- [StateMachineException](StateMachineException.md) — wraps the last exception for the caller
- [StateMachineStartCompletionListener](../StateMachineStartCompletionListener.md) — set context before starting the machine
- [Module README](../../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
