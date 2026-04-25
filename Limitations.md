# Limitations

Savepoint-based isolation is powerful but has real tradeoffs. Know these before adopting.

## Single connection

Simulatest drives one underlying JDBC connection for the entire suite, even when callers request multiple connections. Code under test must go through the `InsistenceLayerDataSource` to participate in the sandbox. Anything that opens its own connection (a second DataSource, a background job, an external service) won't see environment data, and its writes won't roll back.

## No true `REQUIRES_NEW`

Because every connection resolves to the same underlying session, Spring's `Propagation.REQUIRES_NEW` doesn't actually create an isolated inner transaction. If your code relies on inner-transaction isolation (writing an audit row that must survive a parent rollback, for example), that semantic breaks here.

## DDL is not rolled back

`CREATE TABLE`, `ALTER`, `DROP` commit implicitly on most databases. Always run schema setup in your plugin's `initialize()` method, before the environment tree starts. Never put DDL inside an environment.

## Single-threaded within a JVM

The connection model is not thread-safe. Don't enable JUnit 5 parallel execution inside a test JVM; levels will interleave and corrupt each other.

Parallelize across JVMs instead: Maven Surefire's `forkCount` gives each fork its own Insistence Layer. If the forks share a real database, give each one its own schema or instance.

## Database-specific quirks

Savepoints don't cover everything:

| Engine | What doesn't roll back |
|---|---|
| PostgreSQL | Sequences keep advancing |
| MySQL | Auto-increment leaves gaps |
| Oracle | Sequence caches don't rewind |

Don't assert on generated ID values. Assert on data.

## PostgreSQL transaction abort

PostgreSQL aborts the entire transaction on any SQL error. The `ConnectionWrapper` handles this with nested statement-level savepoints, but it's worth knowing about if you're debugging unexpected behavior. See [[Real Databases]] for the full explanation.

## ScalikeJDBC `localTx`

`DB.localTx` issues an explicit `commit()` that corrupts the savepoint stack. Use `DB.autoCommit`. See [[Other JVM Languages]] for details.

## When Simulatest might not fit

If your suite is flat (every test builds its own world from scratch), the environment tree doesn't add much. If you need true multi-connection isolation or your code depends on `REQUIRES_NEW` semantics, Testcontainers with per-test `TRUNCATE` or Spring's `@Transactional` rollback may be a better fit.

Simulatest shines when you have deep environment hierarchies and want sub-millisecond test isolation without rebuild cost.
