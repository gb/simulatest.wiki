# Real Databases

The examples use H2 for convenience, but the Insistence Layer works with any JDBC driver that supports savepoints: PostgreSQL, MySQL, Oracle, SQL Server.

Swapping the database is a one-file change: your [[Database Setup|SimulatestDatabaseSetup]].

## PostgreSQL with Testcontainers

Replace the H2 `DataSource` with a Testcontainers-managed Postgres instance:

```java
public final class LibraryDatabaseSetup implements SimulatestDatabaseSetup {

    private static final PostgreSQLContainer<?> POSTGRES =
        new PostgreSQLContainer<>(DockerImageName.parse("postgres:16.4-alpine"))
            .withDatabaseName("library")
            .withUsername("library")
            .withPassword("library")
            .withReuse(true);

    static { POSTGRES.start(); }

    @Override
    public DataSource dataSource() {
        PGSimpleDataSource ds = new PGSimpleDataSource();
        ds.setUrl(POSTGRES.getJdbcUrl());
        ds.setUser(POSTGRES.getUsername());
        ds.setPassword(POSTGRES.getPassword());
        return ds;
    }

    @Override
    public void setupSchema(DataSource ds) {
        Flyway.configure().dataSource(ds).load().migrate();
    }
}
```

Register it in `META-INF/services/org.simulatest.environment.bootstrap.SimulatestDatabaseSetup`. Same environments. Same tests. Same tree. Different engine.

`withReuse(true)` keeps the Docker container alive between JVM restarts. Enable it in `~/.testcontainers.properties`:

```properties
testcontainers.reuse.enable=true
```

First run pulls the image (~80 MB). Subsequent runs connect instantly.

> Full working example: [junit6-postgres-testcontainers](https://github.com/gb/simulatest-examples/tree/master/junit6-postgres-testcontainers)

## PostgreSQL quirk: transaction abort on errors

H2 silently fails a constraint violation and moves on. PostgreSQL aborts the entire transaction. If a test intentionally triggers a FK violation (like deleting a branch that still has books), the enclosing savepoint is poisoned and every subsequent test gets garbage.

The `ConnectionWrapper` handles this with nested statement-level savepoints. A constraint violation rolls back only that statement; the outer savepoint survives. This is automatic when using `InsistenceLayerDataSource`.

```java
@Test
void deletingBranchWithCopiesFails() {
    // FK violation; on Postgres this would normally kill the transaction
    assertThrows(RuntimeException.class, () ->
        db.execute("DELETE FROM branch WHERE id = 1"));

    // savepoint is still healthy
    assertEquals(3, db.queryInt("SELECT COUNT(*) FROM branch"));
}
```

## Other engines

Any JDBC driver with savepoint support works. The setup is always the same: implement [[Database Setup|SimulatestDatabaseSetup]] — return your `DataSource` from `dataSource()` and run schema creation in `setupSchema(DataSource)`.

No framework-specific adapters needed. If `Connection.setSavepoint()` works, Simulatest works.

## Things savepoints don't cover

This applies to all databases, not just Postgres:

- **DDL auto-commits.** `CREATE TABLE`, `ALTER`, `DROP` can't be rolled back. Always run schema setup via `SimulatestDatabaseSetup#setupSchema` before the tree starts.
- **Sequences keep advancing.** PostgreSQL sequences, MySQL auto-increment, Oracle sequence caches don't rewind on rollback. Don't assert on generated ID values.
- **Out-of-band writes.** Anything that bypasses the wrapped `DataSource` (a second connection pool, a background job with its own connection) won't participate in the savepoint stack.

See [[Limitations]] for the full list.
