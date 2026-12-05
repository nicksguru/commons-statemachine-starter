# CommonsKryoAutoConfiguration

`guru.nicks.commons.statemachine.config.CommonsKryoAutoConfiguration` — module `statemachine-starter`.

Auto-configuration that fixes Kryo serialization errors ('Class not registered') for `DefaultStateMachineContext`, arrays, etc. — required whenever state machine contexts are serialized to a persistent store. Without it, state transitions fail silently once persistence kicks in.

## Overview

- Active only when Kryo is on the classpath (`@ConditionalOnClass(Kryo.class)`).
- Registers a `@Primary` `Kryo` bean (overriding the default one) configured with:
    - `setRegistrationRequired(false)` — the actual fix; unregistered classes no longer abort serialization,
    - `register(DefaultStateMachineContext.class)`.
- Complements the patched `org.springframework.statemachine.kryo.KryoStateMachineSerialisationService` shipped in this module (same fix applied at the serialization-service level).
- Disable with `@SpringBootApplication(exclude = CommonsKryoAutoConfiguration.class)` if you configure Kryo yourself.

## Quick Start

Nothing to do beyond adding the starter — with a serialized persister on the classpath, the primary `Kryo` bean is created automatically:

```java
// beans you get:
// Kryo kryo  - primary, registrationRequired=false, DefaultStateMachineContext registered
```

If you define your own `Kryo` bean, make it `@Primary` or disable this auto-configuration — otherwise two `Kryo` beans compete for injection points:

```java
import com.esotericsoftware.kryo.Kryo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Primary;

@SpringBootApplication(exclude = CommonsKryoAutoConfiguration.class)
public class Application {

    @Bean
    @Primary
    public Kryo kryo() {
        Kryo kryo = new Kryo();
        kryo.setRegistrationRequired(false);
        return kryo;
    }
}
```

## Examples

### Why the fix is needed

With default Kryo settings (`registrationRequired=true`), persisting a machine fails like this:

1. Kryo complains `DefaultStateContext` class is not registered;
2. once that class is registered manually, Kryo complains `ArrayList` is not registered;
3. consequently, state transitions do not take place.

Setting `registrationRequired=false` removes the whole class of errors — this auto-configuration applies it at the `Kryo` instance level, and the module's patched serialization service applies it at the service level.

### Disabling the auto-configuration

```java
import guru.nicks.commons.statemachine.config.CommonsKryoAutoConfiguration;

import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(exclude = CommonsKryoAutoConfiguration.class)
public class Application {
}
```

## Notes

- `setRegistrationRequired(false)` trades a little of Kryo's safety/performance for robustness — serialized payloads now depend on classes remaining serialization-compatible, since type information is embedded instead of registry IDs.
- The bean is `@Primary` on purpose: the Spring Statemachine Kryo integration injects a `Kryo` instance wherever one is available.
- In-memory persisters ([StateMachineInMemoryRuntimePersister](../StateMachineInMemoryRuntimePersister.md)) never serialize and do not need this fix; DB/file persisters do.

## See Also

- [KryoStateMachineSerialisationService](../../../../../org/springframework/statemachine/kryo/KryoStateMachineSerialisationService.md) — the same patch inside the serialization service
- [StateMachineAware](../StateMachineAware.md) — persistence wiring that benefits from this fix
- [StateMachineInMemoryRuntimePersister](../StateMachineInMemoryRuntimePersister.md) — test persister that needs no Kryo
- [Module README](../../../../../../README.md)
- Cucumber tests: [TestOrderStateMachine.feature](../../../../../../src/test/resources/cucumber/TestOrderStateMachine.feature)
