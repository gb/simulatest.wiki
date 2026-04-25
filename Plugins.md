# Plugins

Plugins are the bootstrap mechanism. They configure the database, wire DI containers, and control how environments and tests are created.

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

## A typical plugin

Most projects need one that configures the Insistence Layer and creates the schema:

```java
public class AppPlugin implements SimulatestPlugin {

    @Override
    public void initialize(Collection<Class<?>> testClasses) {
        JdbcDataSource ds = new JdbcDataSource();
        ds.setURL("jdbc:h2:mem:app;DB_CLOSE_DELAY=-1");
        ds.setUser("sa");
        InsistenceLayerFactory.configure(ds);

        AppSchema.create(InsistenceLayerFactory.requireDataSource());
    }
}
```

If you're using raw JDBC with no DI framework, that's the whole thing.

## Coexisting with DI plugins

Multiple plugins run side by side. A typical setup with Spring:

```
com.example.AppPlugin                         ← your plugin: database + schema
org.simulatest.di.spring.SimulatestSpringPlugin  ← auto-discovered from simulatest-di-spring
```

They don't interfere. Your plugin configures the Insistence Layer. The Spring plugin boots the context, replaces the `DataSource` bean, and handles injection. Ordering doesn't matter.

## Lifecycle

```
Suite start
  ├── ServiceLoader discovers plugins
  ├── initialize() on each
  │     → configure DataSource, boot DI, create schema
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

All three extend `DependencyInjectionPlugin`, which handles the common plumbing: creating instances via the DI container and falling back to reflection when the container doesn't know about a class.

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

The Insistence Layer's own savepoint management is wired through this same mechanism. You can add logging, metrics, or custom resource management alongside it.
