# Migrations

Structural migrations define durable invariants; application flows choose product defaults.

## Structure apart from data

- No row loops, temporary models, SQL updates or backfills in structural migrations; existing rows that need values get a separate reviewed data step.
- Account for existing records before adding non-null or identity columns. A project without production data may say so; never assume it. Never reset a database without authorization.

## Durable constraints

- Prefer a clear ownership or constraint change to schema that needs permanent application reconciliation; minimal, without dropping rollout, safety or reversibility.
- Set nullability, timestamps, defaults, references and foreign keys deliberately. Unique indexes guard uniqueness under concurrency; composite and partial indexes are named explicitly. Statuses are strings backed by model constants, never database enums.
- Table prefixes match their namespaced module; a prefix change needs a rename migration. One coherent structural action per migration, named for it.

## Rollback and rollout

- Current migration version, reversible `change`, explicit `up`/`down` when needed. Dropped tables and removed columns carry their structure and types so rollback restores them; restoring data needs its own plan.
- `db/schema.rb` changes only by running migrations; check its diff for unrelated changes. Edit unshared branch-local migrations in place; add new ones for shared history.
- With deployed data, roll out compatibly (expand then contract); never drop a column before its consumers and data are handled.

## Verify

`bin/rails db:migrate`, `bin/rails db:test:prepare`, relevant model tests; rollback and remigrate on a safe local database when reversibility is uncertain; confirm constraints and indexes in the generated schema.
