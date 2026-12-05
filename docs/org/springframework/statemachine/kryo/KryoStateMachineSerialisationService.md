# KryoStateMachineSerialisationService

`org.springframework.statemachine.kryo.KryoStateMachineSerialisationService` — module `statemachine-starter`.

Patched copy of Spring Statemachine's Kryo serialization service that allows Kryo to run without mandatory class registration. You never reference this class directly — being compiled into the same package as the original (`org.springframework.statemachine.kryo`), it overrides the original one in the JVM.

## Overview

- Extends `AbstractKryoStateMachineSerialisationService<S, E>` (`<S>` state, `<E>` event types).
- `doEncode` / `doDecode` use `kryo.writeObject(...)` / `kryo.readObject(...)`, same as upstream.
- The patch lives in `configureKryoInstance(Kryo)`: `kryo.setRegistrationRequired(false)` before registering the upstream default serializers (`StateMachineContextSerializer`, `MessageHeadersSerializer`, `UUIDSerializer`).
- Without the patch, persisting machine contexts fails: Kryo first complains that `DefaultStateContext` is not registered; register that manually and it complains about `ArrayList`; consequently state transitions do not take place.

## Quick Start

No code — classpath shadowing does the work. Once this module is on the classpath, every Spring Statemachine Kryo serialization picks up the patched class:

```text
statemachine-starter.jar
  └── org/springframework/statemachine/kryo/KryoStateMachineSerialisationService.class
        (overrides spring-statemachine-core's same-named class at runtime)
```

Pair it with the `Kryo` instance fix from [CommonsKryoAutoConfiguration](../../../../guru/nicks/commons/statemachine/config/CommonsKryoAutoConfiguration.md), which sets `registrationRequired=false` on the primary `Kryo` bean.

## Examples

### What the patch changes

The relevant fragment of `configureKryoInstance(Kryo)`:

```java
import com.esotericsoftware.kryo.Kryo;

import org.springframework.messaging.MessageHeaders;
import org.springframework.statemachine.StateMachineContext;

import java.util.UUID;

// inside the patched configureKryoInstance(Kryo kryo):
kryo.setRegistrationRequired(false);   // <- the patch
kryo.addDefaultSerializer(StateMachineContext.class, new StateMachineContextSerializer<S, E>());
kryo.addDefaultSerializer(MessageHeaders.class, new MessageHeadersSerializer());
kryo.addDefaultSerializer(UUID.class, new UUIDSerializer());
```

### When you would care

Any serialized persister (JPA blob, Redis, file) round-trips the machine context through this service. With the patch active, restoring a machine with states/events/extended-state variables works without registering each of your enum and entity classes:

```java
import guru.nicks.commons.statemachine.StateMachineInMemoryRuntimePersister;

// in tests the in-memory persister bypasses serialization entirely:
var persister = new StateMachineInMemoryRuntimePersister<OrderState, OrderEvent, String>();
// in production, a DB-backed runtime persister exercises the patched Kryo service
```

## Notes

- The class name, package, and superclass hierarchy mirror the upstream class on purpose — that is what makes the JVM prefer this version; do not "fix" the package name.
- `registrationRequired=false` embeds class names into payloads: persisted blobs depend on class compatibility across deployments (see also [CommonsKryoAutoConfiguration](../../../../guru/nicks/commons/statemachine/config/CommonsKryoAutoConfiguration.md) for the same trade-off at the `Kryo` instance level).
- Keep this class in sync when upgrading Spring Statemachine — it is a copy; upstream changes between '// PATCH START' and '// PATCH END' markers are minimal, but the rest tracks the original.

## See Also

- [CommonsKryoAutoConfiguration](../../../../guru/nicks/commons/statemachine/config/CommonsKryoAutoConfiguration.md) — the `Kryo` bean half of the fix
- [StateMachineAware](../../../../guru/nicks/commons/statemachine/StateMachineAware.md) — persistence wiring that relies on serialization
- [StateMachineInMemoryRuntimePersister](../../../../guru/nicks/commons/statemachine/StateMachineInMemoryRuntimePersister.md) — test persister avoiding serialization
- [Module README](../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
