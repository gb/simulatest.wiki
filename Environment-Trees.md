# Environment Trees

Most test suites treat fixtures as setup code: duplicated across tests, rebuilt per class, tightly coupled to execution order.

Simulatest treats fixtures as **composable system states**. This isn't a convenience layer on top of the same model. It's a different way to think about test data.

## World-states, not tables

The most common mistake is modeling environments after your schema:

```
UserEnvironment
ProductEnvironment
OrderEnvironment
```

This forces every test to reassemble the world from pieces. You're back to `@Before` with extra steps.

Instead, model environments as **what the system looks like at a moment in time**:

```
ReferenceDataEnvironment                  (the library is chartered)
  └── OpenLibraryEnvironment              (branches exist, doors open)
        ├── StockedLibraryEnvironment     (books on the shelves)
        │     └── LendingLibraryEnvironment       (members enrolled, ready to lend)
        │           └── ActiveCirculationEnvironment    (loans out, holds queued)
        └── StaffedLibraryEnvironment     (staff hired, no books yet)
```

Read that as a story. Each node is a complete, meaningful snapshot. A test picks the level of the world it needs:

```java
@UseEnvironment(ActiveCirculationEnvironment.class)
class LoanTest { ... }

@UseEnvironment(StockedLibraryEnvironment.class)
class CatalogTest { ... }
```

`CatalogTest` doesn't need members or loans. It asks for a stocked library and gets exactly that. `LoanTest` needs active circulation and gets the full chain: reference data → open library → stocked shelves → members → loans.

## Two annotations

| Annotation | Goes on | Meaning |
|---|---|---|
| `@EnvironmentParent(X.class)` | Environment class | "I build on top of X" |
| `@UseEnvironment(X.class)` | Test class | "Run me inside X" |

An environment without `@EnvironmentParent` is a root. A test without `@UseEnvironment` runs in the empty `BigBangEnvironment`.

```java
public class ReferenceDataEnvironment implements Environment {
    @Override
    public void run() {
        db.execute("INSERT INTO genre VALUES (1, 'Fiction')");
        db.execute("INSERT INTO genre VALUES (2, 'Non-Fiction')");
        db.execute("INSERT INTO member_type VALUES (1, 'Regular', 5, 14, 25)");
    }
}
```

```java
@EnvironmentParent(ReferenceDataEnvironment.class)
public class OpenLibraryEnvironment implements Environment {
    @Override
    public void run() {
        // reference data is already here; just add branches
        db.execute("INSERT INTO branch VALUES (1, 'Downtown')");
        db.execute("INSERT INTO branch VALUES (2, 'Westside')");
    }
}
```

## Execution model

Simulatest resolves the full tree from annotations, then walks it depth-first:

1. Enter `ReferenceDataEnvironment` → push savepoint level, call `run()`
2. Enter `OpenLibraryEnvironment` → push level, call `run()`
3. Enter `StockedLibraryEnvironment` → push level, call `run()`
4. Run all `@UseEnvironment(StockedLibraryEnvironment.class)` tests, **resetting between each**
5. Enter child `LendingLibraryEnvironment` → push level, `run()`, run its tests...
6. Pop back to `OpenLibraryEnvironment` → rollback undoes everything from `StockedLibraryEnvironment` and below
7. Enter sibling `StaffedLibraryEnvironment` → push level, clean slate

Each environment runs **exactly once**. Tests sharing an environment pay zero setup cost after the first. Level resets between tests are instant savepoint rollbacks, not deletes or truncates.

## Parents are guarantees

A child environment trusts its parent like a subclass trusts its superclass. `StockedLibraryEnvironment` doesn't verify that branches exist; it knows `OpenLibraryEnvironment` already created them.

This compounds. By the time you reach `ActiveCirculationEnvironment`, five levels of setup have accumulated, each adding only what's new. No duplication.

## Siblings are parallel universes

`StockedLibraryEnvironment` and `StaffedLibraryEnvironment` are both things that can happen to an open library. They represent different directions. The Insistence Layer rolls back one before the other runs, so tests under `StaffedLibraryEnvironment` see zero books and tests under `StockedLibraryEnvironment` see zero staff:

```java
@UseEnvironment(StockedLibraryEnvironment.class)
class CatalogTest {
    @Test
    void noStaffExist() {
        // StaffedLibraryEnvironment is a sibling; invisible here
        assertEquals(0, db.queryInt("SELECT COUNT(*) FROM staff"));
    }
}
```

## When to split, when to combine

**Split** when a meaningful intermediate state exists that tests care about. Some tests need "members enrolled but no loans." Others need "active loans." Those are two levels.

**Combine** when splitting would create a level nobody uses. A customer without an account isn't meaningful in a banking domain; seed both together.

## Keep `run()` small

If an environment's `run()` method is longer than 30 lines, you're probably combining states that belong at different levels. The tree structure naturally encourages small, focused additions. Use it.

## Schema goes in the plugin, not here

DDL (`CREATE TABLE`, `ALTER`) auto-commits on most databases. Putting schema creation inside an environment invalidates the savepoint stack. Always run schema setup in your plugin's `initialize()` method, before the tree starts. Environments only do DML.
