# Quick Start

Five minutes to your first passing test.

## 1. Add the dependency

```xml
<dependency>
    <groupId>org.simulatest</groupId>
    <artifactId>simulatest-environment-junit-platform</artifactId>
    <version>0.1.0</version>
    <scope>test</scope>
</dependency>
```

This pulls in the Insistence Layer and environment core transitively.

## 2. Tell Simulatest about your database

Two files: a Java class and a one-line registration.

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
            stmt.execute("CREATE TABLE product (id INT PRIMARY KEY, name VARCHAR(50), price INT)");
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

That's the entire bootstrap. Simulatest's standard `ServiceLoader`
discovery finds the class, calls `dataSource()`, wraps the result, then
calls `setupSchema(...)`. See [[Database Setup]] for the full
explanation, the DI variant (omit `dataSource()` — your container
provides it), and other schema-creation patterns (Flyway, Liquibase,
JPA, RunScript).

## 3. Define a world-state

An environment describes what the system looks like, not what to set
up. It runs once; every test that needs it shares the result.

```java
public class StockedStoreEnvironment implements Environment {
    @Override
    public void run() {
        db.execute("INSERT INTO product VALUES (1, 'Widget', 1999)");
        db.execute("INSERT INTO product VALUES (2, 'Gadget', 2999)");
    }
}
```

## 4. Write tests against it

```java
@UseEnvironment(StockedStoreEnvironment.class)
class StoreTest {

    @Test void twoProductsExist() {
        assertEquals(2, db.queryInt("SELECT COUNT(*) FROM product"));
    }

    @Test void deleteDoesNotLeakToNextTest() {
        db.execute("DELETE FROM product WHERE id = 1");
        assertEquals(1, db.queryInt("SELECT COUNT(*) FROM product"));
    }

    @Test void stillTwoProducts() {
        // the delete from the previous test is gone — savepoint rolled back
        assertEquals(2, db.queryInt("SELECT COUNT(*) FROM product"));
    }
}
```

`mvn test`. Done.

## What just happened

1. Simulatest's `ServiceLoader` discovery found `AppDatabaseSetup`
2. Called `dataSource()`, wrapped the result in the Insistence Layer
3. Called `setupSchema(...)` — the table is created
4. Pushed the outer savepoint
5. Walked the environment tree, ran your environment once
6. Before each test, pushed a per-test savepoint
7. After each test, rolled back to that savepoint — leaks vanish

No `@Before`. No `@After`. No `DELETE FROM`. No `TRUNCATE`. The
savepoint *is* the cleanup.

## Next

- [[Database Setup]] — full picture: DI variants, schema patterns, why `setupSchema` exists
- [[Reversible State]] — how the savepoint stack works
- [[Environment Trees]] — the composition model
- [[Dependency Injection]] — Spring, Guice, CDI, Quarkus

For JUnit 4, swap the dependency to `simulatest-environment-junit4` and
add `@RunWith(EnvironmentJUnitRunner.class)` to your test classes;
everything else stays the same.
