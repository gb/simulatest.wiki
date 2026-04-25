# Other JVM Languages

Simulatest runs on any JVM language. Environments implement `org.simulatest.environment.Environment`, annotations are standard Java annotations, and the JUnit Platform TestEngine doesn't care what compiled the `.class` files.

## Kotlin

Kotlin is the smoothest non-Java experience. Annotations, lambdas, and Spring integration all work exactly as you'd expect:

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

@EnvironmentParent(TaskListEnvironment::class)
class TaskListDayTwoEnvironment : Environment {
    @Autowired lateinit var tasks: TaskRepository

    override fun run() {
        val done = setOf("Set up CI pipeline", "Write unit tests", "Fix login bug")
        tasks.saveAll(
            tasks.findAll()
                .filter { it.title in done }
                .onEach { it.done = true }
        )
    }
}
```

```kotlin
@UseEnvironment(TaskListEnvironment::class)
class TaskListTest {
    @Autowired lateinit var tasks: TaskRepository

    @Test fun tenTasksOnAFreshBoard() = assertEquals(10, tasks.count())
}
```

Kotlin class references use `::class` (e.g., `TaskListEnvironment::class`). Build with `kotlin-maven-plugin`; set source directories to `src/main/kotlin` and `src/test/kotlin`. If using Spring or JPA, enable the `spring` and `jpa` Kotlin compiler plugins.

> Full working example: [junit6-kotlin-spring-jpa](https://github.com/gb/simulatest-examples/tree/master/junit6-kotlin-spring-jpa)

## Scala

Scala 3 works with one sharp edge.

Environments and tests use the same annotations with Scala's `classOf[...]` syntax:

```scala
class OpenCatalogEnvironment extends Environment {
    override def run(): Unit = {
        CatalogDb.insertCategory(1, "Books")
        CatalogDb.insertCategory(2, "Electronics")
        CatalogDb.insertCategory(3, "Home & Garden")
    }
}

@EnvironmentParent(classOf[OpenCatalogEnvironment])
class StockedCatalogEnvironment extends Environment {
    override def run(): Unit = {
        CatalogDb.insertProduct(1, "Scala Book", 1, 2_995L)
        CatalogDb.insertProduct(2, "JVM Internals", 1, 3_495L)
    }
}
```

Tests use Jupiter annotations directly:

```scala
@UseEnvironment(classOf[StockedCatalogEnvironment])
class ProductsTest:

    @Test def sevenProductsExist(): Unit =
        Assertions.assertEquals(7, CatalogDb.productCount())

    @Test def updateProductPrice(): Unit =
        CatalogDb.updateProductPrice(1, 2_495L)
        Assertions.assertEquals(2_495L, CatalogDb.productPrice(1))

    @Test def priceIsBackToOriginal(): Unit =
        Assertions.assertEquals(2_995L, CatalogDb.productPrice(1))
```

### The sharp edge: ScalikeJDBC and `localTx`

If you're using ScalikeJDBC, **use `DB.autoCommit`, not `DB.localTx`**.

`DB.localTx` issues an explicit `Connection.commit()`. Inside the Insistence Layer, that bumps a `USER_COMMIT` savepoint and corrupts the level stack. `DB.autoCommit` avoids this; the auto-commit mode is silently intercepted and no explicit commits are issued.

```scala
// correct
def productCount(): Long = DB.autoCommit { implicit session =>
    sql"SELECT COUNT(*) FROM product".map(_.long(1)).single.apply().getOrElse(0L)
}

// broken: issues commit(), corrupts savepoint stack
def productCount(): Long = DB.localTx { implicit session =>
    sql"SELECT COUNT(*) FROM product".map(_.long(1)).single.apply().getOrElse(0L)
}
```

### Why not ScalaTest?

ScalaTest registers its own JUnit Platform `TestEngine`. Simulatest's engine doesn't route tests through it, so `@UseEnvironment` won't be picked up. Stick with Jupiter annotations (`@Test`, `Assertions.*`).

> Full working example: [junit6-scala](https://github.com/gb/simulatest-examples/tree/master/junit6-scala)
