# Reversible State

> What if your database had an undo button?

The Insistence Layer wraps your `DataSource` and turns it into a transactional sandbox. You work normally: `INSERT`, `UPDATE`, `DELETE`. Data is real, queryable, constrained by foreign keys. But nothing persists beyond its scope.

## Levels

```java
layer.increaseLevel();   // push a JDBC savepoint

db.execute("INSERT INTO account VALUES (1, 'Alice', 100000)");
db.execute("UPDATE account SET balance = 50000 WHERE id = 1");
// data is real; SELECT works, FK constraints apply

layer.decreaseLevel();   // rollback. everything undone. instantly.
```

Levels nest:

```
Level 0: baseline
  Level 1: reference data (genres, currencies, config)
    Level 2: domain data (customers, products)
      Level 3: test writes (this one gets reset between tests)
```

Each `decreaseLevel()` undoes everything written at that level and below. Undo is instant regardless of volume; there are no deletes or truncates, just a savepoint rollback.

## What the wrapper intercepts

`InsistenceLayerDataSource` routes every `getConnection()` call to a single underlying JDBC connection. It also intercepts framework lifecycle calls so they don't break the savepoint stack:

| Call | What happens |
|---|---|
| `commit()` | Bumps an internal `USER_COMMIT` savepoint (no real commit) |
| `rollback()` | Rolls back to the `USER_COMMIT` savepoint |
| `close()` | No-op (the connection is managed) |
| `setAutoCommit(false)` | No-op when active (already managed) |

This is what makes it transparent to ORMs, connection pools, and DI frameworks. Hibernate calls `commit()` after flushing; Spring calls `close()` when returning a connection to the pool. The wrapper absorbs all of it.

## How Simulatest uses it

You don't call `increaseLevel()` / `decreaseLevel()` yourself in tests. The framework does it automatically as it walks the environment tree:

1. Enter an environment → `increaseLevel()`
2. Run the environment's `run()` method
3. Run tests (resetting the current level between each one)
4. Leave the environment → `decreaseLevel()` (undoes everything)

The result: environments are built once, tests share them, and no test can contaminate another.

## Setup

You don't call `InsistenceLayerFactory.configure(...)` yourself in tests. Implement [[Database Setup|SimulatestDatabaseSetup]] and Simulatest does it for you, returning the wrapped `DataSource` via `InsistenceLayerFactory.requireDataSource()`. If you're using a DI framework, see [[Dependency Injection]] for how Spring, Guice, and CDI each route connections through the wrapper.

## Using it directly

Outside of tests, you can use the Insistence Layer as a standalone tool. Push a level, do something risky, inspect the result, pop the level. See [[Beyond Tests]] for the full pattern.
