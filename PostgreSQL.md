# PostgreSQL

**What this page covers:** creating a PostgreSQL-backed `Storage` with `Storages.createPostgreSQL`,
why you must use that factory (and not the generic `create`), and how entities land in a native
`JSON` column. PostgreSQL is a full-featured SQL backend — every optional capability is supported
and enforced.

> 📌 **Note** — PostgreSQL shares the `SqlConfig`/`PoolTuning` configuration types with the other
> SQL dialects; only the dialect differs (double-quote identifiers, `JSON` column,
> `INSERT ... ON CONFLICT DO UPDATE` upsert). See [[Choosing a Backend]] for the comparison and
> [[MySQL & MariaDB|MySQL-and-MariaDB]] for the shared pool-tuning details.

---

## The smallest runnable example

```java
import br.com.finalcraft.everydatabase.*;
import br.com.finalcraft.everydatabase.codec.JacksonJsonCodec;
import br.com.finalcraft.everydatabase.modules.sql.SqlConfig;
import br.com.finalcraft.everydatabase.modules.sql.postgresql.PostgreSqlStorage;

EntityDescriptor<UUID, PlayerData> PLAYERS = EntityDescriptor.builder(UUID.class, PlayerData.class)
        .collection("players")
        .keyExtractor(PlayerData::getUuid)
        .codec(new JacksonJsonCodec<>(PlayerData.class))
        .build();

PostgreSqlStorage pg = Storages.createPostgreSQL(
        new SqlConfig("jdbc:postgresql://localhost:5432/mydb", "root", "root"));
pg.init().join();

Repository<UUID, PlayerData> repo = pg.repository(PLAYERS);
repo.save(new PlayerData(id, "Alice", 100)).join();
Optional<PlayerData> alice = repo.find(id).join();

pg.close().join();
```

`createPostgreSQL` returns the concrete `PostgreSqlStorage`, so `TransactionalStorage` and
`SchemaAwareStorage` are reachable without a cast. Every call returns a `CompletableFuture`;
`.join()` is shown for brevity — compose with `thenApply`/`thenCompose` in real code, there are no
blocking variants. See [[The Async API]].

---

## ⚠️ Use `createPostgreSQL`, not the generic `create`

This is the single most important thing to get right. `SqlConfig` is shared by MySQL/MariaDB,
PostgreSQL, and H2 — the **dialect comes from the storage subclass, not the config**. The generic
`Storages.create(SqlConfig)` can't tell them apart, so it **always falls back to the MySQL/MariaDB
dialect** for any `SqlConfig`:

```java
// ✅ correct — PostgreSQL dialect
PostgreSqlStorage pg = Storages.createPostgreSQL(
        new SqlConfig("jdbc:postgresql://localhost:5432/mydb", "u", "p"));

// ⚠️ WRONG — this builds a MySQL/MariaDB-dialect SqlStorage even with a postgres URL
Storage bad = Storages.create(
        new SqlConfig("jdbc:postgresql://localhost:5432/mydb", "u", "p"));
```

> ⚠️ **Gotcha** — `Storages.create(SqlConfig)` produces a MySQL-dialect `SqlStorage` regardless of
> the JDBC URL. Always call `createPostgreSQL` (or `createH2`) explicitly when you need those
> dialects. This is a common trap — it's also catalogued in [[Gotchas & Pitfalls|Gotchas-and-Pitfalls]].

---

## Configuration & pooling

The JDBC URL uses the `jdbc:postgresql://` prefix; everything else — credentials, the HikariCP
`PoolTuning` knobs, the four-/five-arg `SqlConfig` overloads — is identical to [[MySQL & MariaDB|MySQL-and-MariaDB]]:

```java
import br.com.finalcraft.everydatabase.modules.sql.PoolTuning;
import java.time.Duration;

PostgreSqlStorage tuned = Storages.createPostgreSQL(new SqlConfig(
        "jdbc:postgresql://db.internal:5432/app", "user", "pass",
        new PoolTuning(2, 10, Duration.ofSeconds(30), Duration.ofMinutes(10))));
```

See [[MySQL & MariaDB|MySQL-and-MariaDB]] for the full `PoolTuning` parameter table and defaults
(2 idle / 10 max / 30 s / 10 min / 30 min lifetime). The entity table is auto-created on first
`repository(...)`.

---

## How data is stored

PostgreSQL stores the entity in a native **`JSON` column** (plain-text JSON, not `JSONB`) — so rows
stay queryable and readable in standard SQL tooling. Identifiers use ANSI double-quote quoting and
upsert uses `INSERT ... ON CONFLICT DO UPDATE`. The payload is bound to the column as a JSON literal
and cast server-side (PostgreSQL's type system rejects binding a `JSON` column with a plain
`setString`, which the dialect handles for you).

Declared indexes ([[Indexing & Queries|Indexing-and-Queries]]) become real `_idx_<field>` columns with B-trees,
populated at save time, auto-`ALTER`ed/backfilled when added and dropped when removed.

> 📌 **Note** — like every SQL backend, PostgreSQL requires a **JSON codec** (`isJsonCodec()`); a
> `JacksonYamlCodec` is rejected. Only the file backends ([[Local Files]] and [[Grouped Files]])
> accept YAML. See [[Codecs]].

---

## Capabilities this backend supports

PostgreSQL implements **every** optional capability, all enforced:

- ✅ [[Transactions]] — `inTransaction(scope -> ...)` over a single shared connection.
- ✅ [[Schema Migrations]] — `register(new SqlMigration(){...}).migrate()`, tracked in
  `_schema_migrations`.
- ✅ [[Indexing & Queries|Indexing-and-Queries]] — native column + B-tree per declared index.
- ✅ [[Optimistic Locking]] — the version check is **enforced** (a stale write throws
  `OptimisticLockException`).
- ✅ [[Cross-Process Cache Sync|Cross-Process-Cache-Sync]] — a **push** change feed via `LISTEN/NOTIFY`
  (`changefeed.ChangeFeedStorage`), so other instances invalidate their caches when one writes.

### Cache sync via `LISTEN/NOTIFY`

`PostgreSqlStorage` implements `ChangeFeedStorage`: after each successful write it issues a `pg_notify`
on a shared channel, and a dedicated listener connection delivers the events. Zero extra infrastructure —
no broker. Wire it through `CacheSync`:

```java
CacheSync.attach(pgStorage).bind(playersManager).start();   // -> push, no pollEvery needed
```

> ⚠️ **Gotcha** — `NOTIFY` is **fire-and-forget**: an instance disconnected during a notification misses
> it. Pair the bound managers with a `CachePolicy.ttl(...)` so a dropped event self-heals. The driver is
> `runtimeOnly`, so the listener reaches `getNotifications` reflectively — no compile dependency added.
> See [[Cross-Process Cache Sync|Cross-Process-Cache-Sync]].

> 💡 **Tip** — for integration tests without a real PostgreSQL server, point an [[H2]] in-memory
> storage at `jdbc:h2:mem:testdb;MODE=PostgreSQL` and use `createH2` instead — handy for CI, though
> the dialects aren't a perfect match.

---

## See also

- [[Choosing a Backend]] — the full capability matrix and decision guide.
- [[MySQL & MariaDB|MySQL-and-MariaDB]] — the shared `SqlConfig`/`PoolTuning` details.
- [[H2]] — the embedded SQL dialect (and the PostgreSQL-mode test trick).
- [[Transactions]] · [[Schema Migrations]] · [[Indexing & Queries|Indexing-and-Queries]] · [[Optimistic Locking]] · [[Cross-Process Cache Sync|Cross-Process-Cache-Sync]] — the
  capabilities this backend supports.
- [[The Async API]] — the `CompletableFuture` model.
- [[Codecs]] — why a JSON codec is required here.
- [[Gotchas & Pitfalls|Gotchas-and-Pitfalls]] — the `create()` MySQL-dialect default explained.
- [[Dependency Versions & Overrides|Dependency-Versions-and-Overrides]] — the PostgreSQL driver and HikariCP versions.
