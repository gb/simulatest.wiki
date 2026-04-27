# Database Setup

Simulatest needs two things to start: a `DataSource` it can wrap, and a
schema already created in that database. You give it both by implementing
one interface — `SimulatestDatabaseSetup` — and registering it once via
Java's standard `ServiceLoader`. That's the entire bootstrap contract.

This page covers: what to write, when each method runs, why
`setupSchema` exists at all, and the discovery rules.

## The interface

```java
public interface SimulatestDatabaseSetup {
    default DataSource dataSource()              { return null; }
    default void setupSchema(DataSource ds)      {}
}
```

Both methods default. Implement only the ones you actually need — that
depends on whether you use a DI container.

## Plain JDBC: implement both

You build the `DataSource`, you create the schema. Simulatest does the
rest.

`src/test/java/com/example/AppDatabaseSetup.java`:

```java
public class AppDatabaseSetup implements SimulatestDatabaseSetup {

    @Override
    public DataSource dataSource() {
        JdbcDataSource ds = new JdbcDataSource();
        ds.setURL("jdbc:h2:mem:app;DB_CLOSE_DELAY=-1");
        ds.setUser("sa");
        return ds;
    }

    @Override
    public void setupSchema(DataSource ds) {
        try (var conn = ds.getConnection(); var stmt = conn.createStatement()) {
            stmt.execute("""
                CREATE TABLE product (
                    id INT PRIMARY KEY,
                    name VARCHAR(50),
                    price INT
                )
                """);
        } catch (SQLException e) {
            throw new IllegalStateException("Schema setup failed", e);
        }
    }
}
```

`src/test/resources/META-INF/services/org.simulatest.environment.bootstrap.SimulatestDatabaseSetup`:

```
com.example.AppDatabaseSetup
```

That's it. Save the file, run `mvn test`, Simulatest discovers the
class and runs the lifecycle.

## With Spring, Guice, CDI, or Quarkus: usually only `setupSchema`

Your DI container already builds a `DataSource`. The matching Simulatest
plugin (`simulatest-di-spring`, `simulatest-di-guice`, etc.) discovers
that bean and wires it into the Insistence Layer for you. So you skip
`dataSource()` and only implement `setupSchema`:

```java
public class AppDatabaseSetup implements SimulatestDatabaseSetup {

    @Override
    public void setupSchema(DataSource ds) {
        Flyway.configure().dataSource(ds).load().migrate();
    }
}
```

Same one-line `META-INF/services` registration as before.

If your DI container *also* creates schema — JPA's
`hibernate.hbm2ddl.auto=create`, a Liquibase Spring bean with
`initMethod="update"`, etc. — you don't need this class at all. Delete
both files. Simulatest sees zero registered implementations, sees the
layer configured by DI, and proceeds.

## When does each method run?

Once per test suite, in this exact order, before any test class loads:

```
1. Simulatest finds your SimulatestDatabaseSetup via ServiceLoader
2. Calls dataSource()                      — if you implemented it
3. Wraps the result in the Insistence Layer
4. Calls setupSchema(wrappedDataSource)    — if you implemented it
5. Pushes the outer savepoint
6. Tests start running
```

After step 6, neither method is called again. Schema is permanent for
the suite; per-test data goes in environments and is rolled back via
savepoint.

## Why `setupSchema` exists

This is the question that always comes up: "I'm already running Flyway
in my Spring config. Why give Simulatest its own hook?"

The answer is JDBC's rule: **DDL auto-commits on every database that
matters.** `CREATE TABLE`, `ALTER TABLE`, `DROP INDEX` — Postgres,
Oracle, MySQL, SQL Server all commit them immediately, ignoring any
transaction or savepoint you have open.

Simulatest's whole premise is "every test runs inside a savepoint, and
when the test ends we roll back." If schema creation runs *inside* that
outer savepoint, the auto-commit kills it. Worse, it breaks the
savepoint stack on the underlying connection, so the next test's
rollback silently does nothing.

There is exactly one safe moment for DDL: after the `DataSource` exists,
after Simulatest has wrapped it, *before* the first savepoint is pushed.
That's what `setupSchema` is. The hook isn't about ownership or
framework politeness; it's about that one specific moment.

If your schema is already in place at that moment by some other means
(your DI container ran Flyway during bootstrap, your CI pipeline ran
migrations, your H2 URL has `INIT=...` baked in), then `setupSchema`
has nothing to do. Leave it as the default no-op or omit the class
entirely.

## Choosing how to create schema

Simulatest doesn't care. The four common patterns, all expressed as a
`setupSchema(DataSource)` body:

### Flyway

```java
@Override
public void setupSchema(DataSource ds) {
    Flyway.configure().dataSource(ds).load().migrate();
}
```

### Liquibase

```java
@Override
public void setupSchema(DataSource ds) {
    try (var conn = ds.getConnection()) {
        new Liquibase("db/changelog/master.xml",
                      new ClassLoaderResourceAccessor(),
                      new JdbcConnection(conn)).update("");
    } catch (Exception e) {
        throw new IllegalStateException("Liquibase update failed", e);
    }
}
```

### Plain SQL file via H2's `RunScript`

```java
@Override
public void setupSchema(DataSource ds) {
    try (var conn = ds.getConnection();
         var reader = new InputStreamReader(
                 getClass().getResourceAsStream("/schema.sql"))) {
        RunScript.execute(conn, reader);
    } catch (Exception e) {
        throw new IllegalStateException("Schema setup failed", e);
    }
}
```

### JPA (Hibernate creates it for you)

```java
@Override
public void setupSchema(DataSource ds) {
    var props = new Properties();
    props.put("hibernate.hbm2ddl.auto", "create");
    props.put("hibernate.connection.datasource", ds);
    Persistence.createEntityManagerFactory("test-pu", props).close();
}
```

### Raw DDL (smallest schemas only)

```java
@Override
public void setupSchema(DataSource ds) throws SQLException {
    try (var conn = ds.getConnection(); var stmt = conn.createStatement()) {
        stmt.execute("CREATE TABLE product (...)");
        stmt.execute("CREATE TABLE order_line (...)");
    }
}
```

## Discovery

Simulatest uses Java's standard `ServiceLoader` to find your
implementation. Register it in
`src/test/resources/META-INF/services/org.simulatest.environment.bootstrap.SimulatestDatabaseSetup`:

```
com.example.AppDatabaseSetup
```

One line per implementation, fully-qualified class name. The same
mechanism JDBC drivers use, the same mechanism JUnit Platform engines
use, the same mechanism the Simulatest DI plugins use.

The rules:

| Lines in services file | DataSource configured by DI? | Result |
|---|---|---|
| 0 | yes | Proceed. DI owns DataSource and schema. |
| 0 | no  | Proceed. No DataSource is configured; if a test actually tries to use one, it will fail there with a clear error. |
| 1 | yes | Skip `dataSource()`. Run `setupSchema(...)` against the DI-owned DataSource. |
| 1 | no  | Run both. |
| 2+ | — | **Fail at suite start.** Error names every implementation found and asks you to keep one. |

There is no precedence chain, no "primary" annotation, no override file.
One implementation, or none. The constraint is intentional: it makes
"where is my test database configured?" answerable by reading a single
text file.

## What this *replaces*

If you're coming from the older docs:

- Writing a `SimulatestPlugin` just to call
  `InsistenceLayerFactory.configure(ds)` — gone. Implement
  `SimulatestDatabaseSetup` instead.
- Calling `InsistenceLayerFactory.configure(...)` yourself — gone.
  Simulatest does it after `dataSource()` returns.

`SimulatestPlugin` still exists for advanced cases (custom
`EnvironmentFactory`, custom `EnvironmentLifecycle`, framework
integration). For database setup, you don't need it.
