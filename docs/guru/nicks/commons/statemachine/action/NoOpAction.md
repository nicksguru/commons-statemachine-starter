# NoOpAction

`guru.nicks.commons.statemachine.action.NoOpAction` — module `statemachine-starter`.

A Spring Statemachine `Action` that does nothing. Use it to fill the mandatory first action slot when you only need the second slot — the error handler — in `ExternalTransitionConfigurer.action(Action, Action)`.

## Overview

- Implements `org.springframework.statemachine.action.Action<S, E>`; `execute(StateContext<S, E>)` is an empty body.
- Generic — instantiate as `new NoOpAction<>()` with the machine's state/event types inferred from context.
- Static in nature (no state), so a single instance per configuration is fine; it does not need to be a Spring bean.

## Quick Start

```java
import guru.nicks.commons.statemachine.action.NoOpAction;

import org.springframework.statemachine.action.Action;
import org.springframework.statemachine.config.EnumStateMachineConfigurerAdapter;
import org.springframework.statemachine.config.builders.StateMachineTransitionConfigurer;

public class OrderStateMachineConfig
        extends EnumStateMachineConfigurerAdapter<OrderState, OrderEvent> {

    private final OrderErrorHandlerAction errorHandlerAction;   // @Component Action bean

    private final Action<OrderState, OrderEvent> noOpAction = new NoOpAction<>();

    @Override
    public void configure(StateMachineTransitionConfigurer<OrderState, OrderEvent> transitions)
            throws Exception {
        transitions
                .withExternal()
                    .source(OrderState.NEW)
                    .event(OrderEvent.CANCEL)
                    .target(OrderState.CANCELLED)
                    // 1st action: placeholder; 2nd action: error handler
                    .action(noOpAction, errorHandlerAction);
    }
}
```

## Examples

### Error-handler-only transitions

When a transition's business work lives in listeners (e.g. updating the entity in DB, see [StateMachineAware](../StateMachineAware.md)), the normal action slot stays a placeholder and only the error handler matters:

```java
import guru.nicks.commons.statemachine.action.NoOpAction;

import org.springframework.statemachine.action.Action;
import org.springframework.statemachine.config.EnumStateMachineConfigurerAdapter;
import org.springframework.statemachine.config.builders.StateMachineTransitionConfigurer;

public class OrderStateMachineConfig
        extends EnumStateMachineConfigurerAdapter<OrderState, OrderEvent> {

    private final Action<OrderState, OrderEvent> noOpAction = new NoOpAction<>();

    @Override
    public void configure(StateMachineTransitionConfigurer<OrderState, OrderEvent> transitions)
            throws Exception {
        transitions
                .withExternal()
                    .source(OrderState.REFUND_REQUESTED)
                    .event(OrderEvent.REJECT_REFUND)
                    .target(OrderState.REFUND_REJECTED)
                    .action(rejectRefundAction, errorHandlerAction)   // real action + error handler
                .and()
                .withExternal()
                    .source(OrderState.PAID)
                    .event(OrderEvent.DELIVER)
                    .target(OrderState.DELIVERED)
                    .action(noOpAction, errorHandlerAction);          // only the error handler is real
    }
}
```

## Notes

- Spring Statemachine provides no built-in "empty" action for the `action(Action, Action)` overload — passing `null` is not an option, hence this class.
- The error handler (2nd action) runs only when the 1st action throws; with `NoOpAction` nothing throws, so pair it with actions that can still fail elsewhere, or accept that the handler is a no-op too.
- The error-handler pattern this class enables is what stores exceptions under `ExtendedState.LAST_EXCEPTION_KEY` — see [ExtendedState](../domain/ExtendedState.md).

## See Also

- [ExtendedState](../domain/ExtendedState.md) — `LAST_EXCEPTION_KEY` written by error-handler actions
- [StateMachineAware](../StateMachineAware.md) — full wiring showing `NoOpAction` in place
- [StateMachineException](../domain/StateMachineException.md) — how action failures surface to callers
- [Module README](../../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
