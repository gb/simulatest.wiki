# Beyond Tests

The environment tree and the Insistence Layer are independent tools. You can use either one outside of a test runner.

## Dev database seeding

Your environments already describe realistic system states. Why maintain a separate seed script?

```java
EnvironmentFactory factory = new EnvironmentReflectionFactory();
EnvironmentRunner.runEnvironment(StaffedOrganizationsEnvironment.class, factory);
```

That's it. No JUnit, no TestEngine, no `@UseEnvironment`. The runner walks the tree and calls `run()` on each environment.

Against a raw `DataSource` (no Insistence Layer), every `INSERT` commits. The data persists. Point your app at the database and go.

```java
private static void seed() {
    JdbcDataSource ds = new JdbcDataSource();
    ds.setURL("jdbc:h2:file:./target/dev-seed;DB_CLOSE_DELAY=-1");
    ds.setUser("sa");
    DevSchema.create(ds);

    DevDatabase.use(ds);
    EnvironmentRunner.runEnvironment(StaffedOrganizationsEnvironment.class, factory());

    System.out.println("Seeded. JDBC URL: " + ds.getURL());
}
```

Everyone on the team gets the same realistic starting state. No SQL dump files. No import scripts. The environments are the source of truth.

## What-if experiments

Seed the baseline, then wrap a risky operation in an Insistence Layer level. Inspect it. Roll it back.

```java
private static void whatIf() {
    // seed phase: raw datasource, data persists
    JdbcDataSource ds = h2File();
    DevSchema.create(ds);
    DevDatabase.use(ds);
    EnvironmentRunner.runEnvironment(StaffedOrganizationsEnvironment.class, factory());

    // risky phase: wrapped datasource
    InsistenceLayerFactory.configure(ds);
    DevDatabase.use(InsistenceLayerFactory.requireDataSource());

    InsistenceLayer layer = InsistenceLayerFactory.resolve().orElseThrow();
    layer.increaseLevel();
    try {
        // delete an entire subsidiary
        DevDatabase.execute(
            "DELETE FROM employee WHERE department_id IN " +
            "(SELECT id FROM department WHERE company_id = 2)");
        DevDatabase.execute("DELETE FROM department WHERE company_id = 2");
        DevDatabase.execute("DELETE FROM company WHERE id = 2");

        // inspect: the subsidiary is gone
        report("AFTER DELETE");
    } finally {
        layer.decreaseLevel();
    }

    // the subsidiary is back
    report("AFTER ROLLBACK");
}
```

```
== AFTER DELETE ==
companies:    1
departments:  2
employees:    5

== AFTER ROLLBACK ==
companies:    2
departments:  4
employees:    10
```

Nothing was harmed.

## Use cases

**Migration dry-run.** Push a level, apply the migration, check the result, pop. If something looks wrong, nothing happened.

**Prod safety net.** Wrap a bulk `UPDATE` or `DELETE` in a level. Validate the numbers. Roll back if they're off. Commit only when confident.

**Demo environments.** Seed a rich state for a product demo. Reset between sessions instantly.

**Data exploration.** Push a level, run destructive queries to test hypotheses, pop. The database never changes.

> Full working example: [dev-seeding](https://github.com/gb/simulatest-examples/tree/master/dev-seeding)
