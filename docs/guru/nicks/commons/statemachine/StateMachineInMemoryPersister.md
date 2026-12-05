# StateMachineInMemoryPersister

`guru.nicks.commons.statemachine.StateMachineInMemoryPersister` — module `statemachine-starter`.

`StateMachinePersist` implementation that keeps state machine contexts in a `ConcurrentHashMap`. For testing purposes only — a real deployment needs a DB-backed persister.

## Overview

- Implements `StateMachinePersist<S, E, Object>`: `write(context, machineId)` stores the context under `machineId.toString()`; `read(machineId)` returns it (or `null` when absent).
- Storage is a `ConcurrentHashMap<String, StateMachineContext<S, E>>` — no serialization, contexts are kept by reference.
- Instantiation is trivial: `new StateMachineInMemoryPersister<>()`; usually you use [StateMachineInMemoryRuntimePersister](StateMachineInMemoryRuntimePersister.md), which wraps this class.

## Quick Start

```java
import guru.nicks.commons.statemachine.StateMachineInMemoryPersister;

import org.springframework.statemachine.StateMachinePersist;
import org.springframework.statemachine.support.DefaultStateMachineContext;

StateMachinePersist<OrderState, OrderEvent, Object> persister = new StateMachineInMemoryPersister<>();

persister.write(new DefaultStateMachineContext<>(OrderState.NEW, null, null, null), "orderId:1");
var restored = persister.read("orderId:1");   // context with state NEW
var missing  = persister.read("orderId:2");   // null - nothing was stored under this ID
```

## Examples

### Standalone use in a unit test

```java
import guru.nicks.commons.statemachine.StateMachineInMemoryPersister;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.statemachine.StateMachinePersist;
import org.springframework.statemachine.support.DefaultStateMachineContext;

class PersisterTest {

    private StateMachinePersist<OrderState, OrderEvent, Object> persister;

    @BeforeEach
    void setUp() {
        persister = new StateMachineInMemoryPersister<>();
    }

    @Test
    void roundTripsContext() {
        persister.write(new DefaultStateMachineContext<>(OrderState.PAID, null, null, null), "order-1");
        org.assertj.core.api.Assertions.assertThat(persister.read("order-1").getState()).isEqualTo(OrderState.PAID);
    }
}
```

### As the storage of a runtime persister

See [StateMachineInMemoryRuntimePersister](StateMachineInMemoryRuntimePersister.md) — it delegates `write`/`read` to this class and plugs into `withPersistence().runtimePersister(...)` and `DefaultStateMachineService`.

## Notes

- Data lives only in the current JVM: restarts lose it, and multiple app instances do not share it.
- `read(...)` returns `null` for unknown IDs — callers (e.g. `DefaultStateMachineService`) treat that as "create a new machine".
- Any `Object` machine ID is accepted; it is converted with `toString()` internally, so `"orderId:1"` and `orderId.toString()` land in the same slot.

## See Also

- [StateMachineInMemoryRuntimePersister](StateMachineInMemoryRuntimePersister.md) — runtime-persister wrapper
- [StateMachineAware](StateMachineAware.md) — the service layer consuming persisters
- [CommonsKryoAutoConfiguration](config/CommonsKryoAutoConfiguration.md) — Kryo fix relevant for real (serialized) persisters
- [Module README](../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
