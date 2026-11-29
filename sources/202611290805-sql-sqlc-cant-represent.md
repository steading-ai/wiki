---
participants: [ivy]
---

# SQL that sqlc can't represent

A review in horizon, where an agent found that the [tech stack](../pages/tech-stack.md) overstated one rule. The stack had said SQL never goes in a Go string literal. ivy agreed it should change: "Some statements can't be represented in sqlc. So refusing to concede will work against us. We manage this in skift with golangci-lint."

## What sqlc can't represent

Some statements can't be written as sqlc queries or as static `.sql` files: SQL assembled at runtime from validated filters, for example, or a `COPY` for each table when taking a snapshot. skift keeps such SQL as Go string constants inside `internal/store`.

## The rule

- SQL ships only from the store.
- sqlc is the default.
- What sqlc can't represent stays in the store, as embedded `.sql` files or as Go string constants.
- There is no query builder.

## What holds it

The guarantee is structural, and golangci-lint enforces it. In skift:

- depguard lets only `internal/store` import pgx, so no other package can send SQL. Specs and the spec harness are exempt, since they lay fixtures with pgx directly.
- forbidigo limits the store's raw transaction and pool, `store.Raw` and `Store.Pool`, to specs. In code that ships, they would be a way around the store.

horizon's ADR-007 states the rule the same way.
