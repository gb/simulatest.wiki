# Quick Start

Add the JUnit Platform integration:

```xml
<dependency>
    <groupId>org.simulatest</groupId>
    <artifactId>simulatest-environment-junit-platform</artifactId>
    <version>0.1.0</version>
    <scope>test</scope>
</dependency>
```

This pulls in the Insistence Layer and environment core transitively.

## Bootstrap the database

Simulatest discovers your setup via Java's `ServiceLoader`. Write a plugin:

```java
public class AppPlugin implements SimulatestPlugin {

    @Override
    public void initialize(Collection<Class<?>> testClasses) {
        JdbcDataSource h2 = new JdbcDataSource();
        h2.setURL("jdbc:h2:mem:app;DB_CLOSE_DELAY=-1");
        h2.setUser("sa");
        InsistenceLayerFactory.configure(h2);

        // schema first; DDL auto-commits and can't be rolled back
        Schema.create(InsistenceLayerFactory.requireDataSource());
    }
}
```

Register it at `src/test/resources/META-INF/services/org.simulatest.environment.plugin.SimulatestPlugin`:

```
com.example.AppPlugin
```

## Define a world-state

An environment describes what the system looks like, not what to set up. It runs once; every test that needs it shares the result.

```java
public class StockedStoreEnvironment implements Environment {

    @Override
    public void run() {
        db.execute("INSERT INTO product VALUES (1, 'Widget', 1999)");
        db.execute("INSERT INTO product VALUES (2, 'Gadget', 2999)");
        db.execute("INSERT INTO shipping_config VALUES ('standard', 500)");
    }
}
```

## Write tests against it

```java
@UseEnvironment(StockedStoreEnvironment.class)
class StoreTest {

    @Test
    void twoProductsExist() {
        assertEquals(2, db.queryInt("SELECT COUNT(*) FROM product"));
    }

    @Test
    void deleteDoesNotLeakToNextTest() {
        db.execute("DELETE FROM product WHERE id = 1");
        assertEquals(1, db.queryInt("SELECT COUNT(*) FROM product"));
    }

    @Test
    void stillTwoProducts() {
        // the delete above is gone
        assertEquals(2, db.queryInt("SELECT COUNT(*) FROM product"));
    }
}
```

`mvn test`. Simulatest registers as a JUnit Platform TestEngine automatically.

## What just happened

1. The plugin configured the Insistence Layer (a transactional sandbox around your `DataSource`)
2. Simulatest built the environment tree and walked it depth-first
3. Before each test, a JDBC savepoint was pushed; after each test, it was rolled back
4. Every test saw the exact same stocked store, regardless of what previous tests did

No `@Before`. No `@After`. No `DELETE FROM`. No `TRUNCATE`.

## Next

Read [[Reversible State]] to understand the savepoint mechanics, then [[Environment Trees]] for the composition model.

For DI frameworks, see [[Dependency Injection]]. For JUnit 4, swap the dependency to `simulatest-environment-junit4` and add `@RunWith(EnvironmentJUnitRunner.class)` to your test classes; everything else stays the same.
