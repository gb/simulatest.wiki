# Plugins

> **For database setup, you don't need this page.** Implement
> [[Database Setup|SimulatestDatabaseSetup]] instead — one interface,
> two methods, registered with one line in `META-INF/services`.
>
> `SimulatestPlugin` is the lower-level SPI that powers the DI plugins
> and a few advanced cases. Read on only if you need a custom
> `EnvironmentFactory`, a custom `EnvironmentLifecycle`, or you're
> integrating a new DI framework.

## The interface

```java
public interface SimulatestPlugin {
    default void initialize(Collection<Class<?>> testClasses) {}
    default void destroy() {}
    default EnvironmentFactory environmentFactory() { return null; }
    default Object createTestInstance(Class<?> testClass) { return null; }
    default void postProcessTestInstance(Object testInstance) {}
    default EnvironmentLifecycle environmentLifecycle() { return null; }
}
```

Everything has a default. Override what you need.

## Discovery

Java `ServiceLoader`. Register at:

```
src/test/resources/META-INF/services/org.simulatest.environment.plugin.SimulatestPlugin
```

```
com.example.MyPlugin
```

## Coexisting with the bootstrap plugin and DI plugins

Multiple plugins run side by side. The built-in `DatabaseBootstrapPlugin`
(ships in `simulatest-environment-core`) handles `SimulatestDatabaseSetup`
discovery and always runs after any DI plugin so DI-owned `DataSource`
beans win. Your own `SimulatestPlugin` slots in alongside them; ordering
between user plugins follows ServiceLoader discovery.

## Lifecycle

```
Suite start
  ├── ServiceLoader discovers plugins
  ├── initialize() on each (DI plugins first, DatabaseBootstrapPlugin last)
  │     → DI plugins boot containers and configure InsistenceLayerFactory
  │     → DatabaseBootstrapPlugin runs SimulatestDatabaseSetup
  ├── resolve environmentFactory()
  │     → first non-null wins (DI plugins provide these)
  ├── walk the environment tree
  │     → createTestInstance() per test class
  │     → postProcessTestInstance() for field injection
  │     → run tests
  └── destroy() on each
        → shut down containers, release resources
```

## Built-in DI plugins

| Dependency | Plugin class | What it provides |
|---|---|---|
| `simulatest-di-spring` | `SimulatestSpringPlugin` | Spring context, DataSource wrapping, `@Autowired` |
| `simulatest-di-guice` | `SimulatestGuicePlugin` | Guice injector, constructor injection |
| `simulatest-di-jee` | `SimulatestJakartaPlugin` | Weld SE container, `@Inject` fields |

All three extend `DependencyInjectionPlugin`, which handles the common
plumbing: creating instances via the DI container and falling back to
reflection when the container doesn't know about a class. Each one auto-
configures the Insistence Layer from a `DataSource` bean in the
container.

## Advanced: custom `EnvironmentLifecycle`

Override `environmentLifecycle()` to hook into the tree traversal:

```java
@Override
public EnvironmentLifecycle environmentLifecycle() {
    return new EnvironmentLifecycle() {
        void onEnter(EnvironmentDefinition env) { /* before run() */ }
        void onExit(EnvironmentDefinition env)  { /* after subtree completes */ }
    };
}
```

The Insistence Layer's own savepoint management is wired through this
same mechanism. You can add logging, metrics, or custom resource
management alongside it.
