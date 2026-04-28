# Dependency Injection

Simulatest has first-class plugins for Spring, Guice, and Jakarta CDI. Each one is auto-discovered via `ServiceLoader` when you add its Maven dependency. No manual registration, no configuration class.

The core problem each plugin solves: getting the DI container to route database connections through the Insistence Layer wrapper, and injecting dependencies into environments and tests.

## Spring

```xml
<dependency>
    <groupId>org.simulatest</groupId>
    <artifactId>simulatest-di-spring</artifactId>
    <version>0.2.0</version>
    <scope>test</scope>
</dependency>
```

Spring gets the cleanest integration. The plugin uses a `BeanPostProcessor` to **replace your `DataSource` bean** with the wrapped version. You define a normal `DataSource`; Simulatest intercepts it. Hibernate, Spring Data JPA, `JdbcTemplate`... everything goes through the wrapper without knowing it.

```kotlin
@Configuration
@EnableJpaRepositories(basePackages = ["org.example"])
class TestConfig {

    @Bean
    fun dataSource(): DataSource {
        return JdbcDataSource().apply {
            setURL("jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1")
        }
    }

    @Bean
    fun entityManagerFactory(dataSource: DataSource): LocalContainerEntityManagerFactoryBean {
        return LocalContainerEntityManagerFactoryBean().apply {
            setDataSource(dataSource)
            setPackagesToScan("org.example")
            jpaVendorAdapter = HibernateJpaVendorAdapter()
            setJpaProperties(Properties().apply {
                setProperty("hibernate.hbm2ddl.auto", "create")
            })
        }
    }
}
```

Environments and tests get `@Autowired` injection:

```kotlin
class TaskListEnvironment : Environment {
    @Autowired lateinit var tasks: TaskRepository

    override fun run() {
        tasks.saveAll(listOf(
            Task(title = "Set up CI pipeline"),
            Task(title = "Write unit tests"),
            Task(title = "Fix login bug"),
        ))
    }
}
```

```kotlin
@UseEnvironment(TaskListEnvironment::class)
class TaskListTest {
    @Autowired lateinit var tasks: TaskRepository

    @Test fun tenTasksOnAFreshBoard() = assertEquals(10, tasks.count())

    @Test fun deletingEverythingDoesNotLeak() {
        tasks.deleteAll()
        assertEquals(0, tasks.count())
        // rolled back; next test still sees 10
    }
}
```

> Full working example: [junit6-kotlin-spring-jpa](https://github.com/gb/simulatest-examples/tree/master/junit6-kotlin-spring-jpa)

## Guice

```xml
<dependency>
    <groupId>org.simulatest</groupId>
    <artifactId>simulatest-di-guice</artifactId>
    <version>0.2.0</version>
    <scope>test</scope>
</dependency>
```

Guice doesn't have a `BeanPostProcessor`. The pattern here is a thin database wrapper that always pulls its connection from `InsistenceLayerFactory`:

```java
@ApplicationScoped
public class BankingDatabase {
    public void update(String sql, Object... params) {
        try (Connection conn = InsistenceLayerFactory.requireDataSource().getConnection();
             PreparedStatement stmt = conn.prepareStatement(sql)) {
            bind(stmt, params);
            stmt.executeUpdate();
        }
    }
}
```

Services inject this wrapper, never a raw `DataSource`. That's the key.

Environments get constructor injection:

```java
@EnvironmentParent(OperatingBankEnvironment.class)
public final class FundedBankEnvironment implements Environment {

    private final BankingDatabase db;
    private final AccountRepository accounts;

    @Inject
    public FundedBankEnvironment(BankingDatabase db, AccountRepository accounts) {
        this.db = db;
        this.accounts = accounts;
    }

    @Override
    public void run() {
        db.update("INSERT INTO customer VALUES (?, ?)", 1, "Alice Thompson");
        accounts.open(1, 1, "USD", "CHECKING", 100_000L);
        accounts.open(2, 1, "USD", "SAVINGS",  100_000L);
    }
}
```

Tests use `@SimulatestGuiceConfig` to specify the module:

```java
@SimulatestGuiceConfig(BankingModule.class)
@UseEnvironment(FundedBankEnvironment.class)
class TransferTest {

    @Inject TransferService transfers;
    @Inject AccountRepository accounts;
    @Inject AuditLog audit;

    @Test void transferMovesMoneyBetweenAccounts() {
        transfers.transfer(ALICE_CHECKING, BOB_SAVINGS, 10_000L, "rent share");
        assertEquals(90_000L, accounts.balanceOf(ALICE_CHECKING));
        assertEquals(110_000L, accounts.balanceOf(BOB_SAVINGS));
    }

    @Test void auditLogIsEmptyAgainBetweenTests() {
        // the transfer and its two audit rows are gone
        assertEquals(0, audit.rowCount());
    }
}
```

> Full working example: [junit6-guice-banking](https://github.com/gb/simulatest-examples/tree/master/junit6-guice-banking)

## Jakarta CDI

```xml
<dependency>
    <groupId>org.simulatest</groupId>
    <artifactId>simulatest-di-jee</artifactId>
    <version>0.2.0</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.jboss.weld.se</groupId>
    <artifactId>weld-se-core</artifactId>
    <version>5.1.3.Final</version>
    <scope>runtime</scope>
</dependency>
```

Same wrapper pattern as Guice. The interesting part: **CDI events participate in the savepoint**.

A purchase fires an event. An observer catches it on the same thread, writes to the same connection. The savepoint covers everything:

```java
@ApplicationScoped
public class PurchaseService {
    @Inject Event<PurchaseEvent> purchaseEvent;

    public void buy(String email, int tierId, int quantity) {
        db.update("INSERT INTO purchase ...", email, tierId, quantity);
        purchaseEvent.fire(new PurchaseEvent(tierId, quantity));
    }
}

@ApplicationScoped
public class InventoryObserver {
    public void onPurchase(@Observes PurchaseEvent event) {
        db.update("UPDATE ticket_tier SET inventory = inventory - ?", event.quantity());
        db.update("INSERT INTO inventory_log ...", event.tierId(), -event.quantity());
    }
}
```

One purchase = three writes (the insert, the inventory update from the observer, the log entry from the observer). All three roll back together:

```java
@Dependent
@UseEnvironment(OnSaleEnvironment.class)
class PurchaseTest {
    @Inject PurchaseService purchases;
    @Inject TicketTierRepository tiers;

    @Test void purchaseDecrementsInventoryViaObserver() {
        purchases.buy("alice@example.com", STANDARD_JAVAONE, 1);
        assertEquals(99, tiers.inventoryOf(STANDARD_JAVAONE));
    }

    @Test void inventoryIsBackToFullBetweenTests() {
        assertEquals(100, tiers.inventoryOf(STANDARD_JAVAONE));
    }
}
```

CDI test classes need `@Dependent` scope (Weld SE requirement).

> Full working example: [junit6-cdi-ticketing](https://github.com/gb/simulatest-examples/tree/master/junit6-cdi-ticketing)

## The pattern across all three

Despite the framework differences, the same thing is always happening:

1. A plugin configures `InsistenceLayerFactory` with your real `DataSource`
2. All database access goes through the wrapped connection (via bean replacement in Spring, via a wrapper class in Guice/CDI)
3. Environments and tests get their dependencies injected by the DI container
4. The savepoint stack is invisible to application code

The DI framework manages object creation. Simulatest manages database state. They don't interfere with each other.
