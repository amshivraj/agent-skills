# SQL Server and migrations checklist

## Queries
- Function or arithmetic on a column in `WHERE` or `JOIN`.
- Leading wildcard `LIKE '%x'` on a large table.
- Implicit conversion: `varchar` column compared with `nvarchar` parameter, or number with string.
- `SELECT *` in application code or a view.
- New predicate, join or sort column with no supporting index; new foreign key with no index.
- Scalar function called per row; `OR` across different columns; correlated subquery per row.
- `TOP` or paging with no `ORDER BY`, or with an order that is not unique.
- Unbounded read with no page or limit.
- `NOLOCK` where a wrong read has a business cost.
- Dynamic SQL built by concatenation; use `sp_executesql` with parameters.

## Writes and transactions
- Several statements that must succeed together with no transaction.
- Transaction held open across a network call or user wait.
- Tables locked in a different order from other code paths (deadlock).
- Read-then-write race with no lock hint, constraint or row version.
- `UPDATE` or `DELETE` of many rows in one statement on a large table; batch it.
- `UPDATE` or `DELETE` with no `WHERE`, or a `WHERE` that can match all rows.
- `MERGE` used for upsert under concurrency with no `HOLDLOCK`.
- Uniqueness enforced only in application code.

## Types
- `datetime` or local time for stored instants; use `datetime2` in UTC or `datetimeoffset`.
- `float` or `real` for money.
- `nvarchar(max)` on a column that is filtered or indexed.
- Nullable column where the code assumes a value.

## Migrations
- Not backward compatible with the application version that is still running during rollout. Use expand, deploy, contract.
- Column or table dropped or renamed while old code still reads it.
- `NOT NULL` column added to a large table with no default, or with a default that rewrites the table.
- Index built on a large table without `ONLINE = ON` where the edition allows it.
- Data backfill inside the schema migration, in one transaction.
- Script that fails or duplicates data when run twice.
- No rollback path, or a `Down` that loses data without a note.
- Long blocking operation with no maintenance window stated.
- New object with broader permissions than its neighbours.
