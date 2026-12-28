# .NET, C# and EF Core checklist

Report only what the diff makes reachable.

## Async and concurrency
- `.Result`, `.Wait()`, `GetAwaiter().GetResult()` on a request path.
- `async void` outside an event handler.
- `CancellationToken` accepted but not passed on.
- Fire-and-forget task with no error handling.
- Static or singleton mutable state with no synchronisation; `lock` around an `await`.
- Check-then-act on shared data with no transaction or concurrency token.

## Dependency injection
- Scoped service (for example `DbContext`) captured by a singleton.
- One `DbContext` used by parallel tasks.
- `new HttpClient()` per call instead of `IHttpClientFactory`.
- Service locator calls where constructor injection fits.

## EF Core
- Query inside a loop; lazy load in a loop (N+1).
- `ToList()` or `AsEnumerable()` before a filter, sort or page.
- `Include` of two or more collections with no `AsSplitQuery` (cartesian explosion).
- Full entity loaded where a `Select` projection is enough.
- Read-only query with change tracking on.
- Unbounded result: no page size, or no upper limit on it.
- Deep `Skip`/`Take` on a large table where keyset paging fits.
- Predicate that cannot translate, or that wraps the column in a function.
- `Contains` over a list with no size limit.
- `SaveChanges` inside a loop; several writes with no transaction.
- `FromSqlRaw` or `ExecuteSqlRaw` with string concatenation.
- Update with no concurrency token where two users can edit one row.
- Migration: see `sql.md`.

## API surface
- New endpoint with no authorisation, or with a weaker policy than its siblings.
- Authorisation by role only where the resource belongs to a tenant or owner.
- Entity bound directly from the request body (overposting) or returned directly (data leak).
- Missing validation on input; no upper limit on size or count.
- Retried `POST` with no idempotency.
- Breaking change to a route, contract or status code with no version.

## Errors and resources
- `catch` that swallows, or `throw ex;` that resets the stack.
- Exception used for normal control flow on a hot path.
- `IDisposable` or `IAsyncDisposable` not disposed; stream read fully into memory.
- Nullable warning suppressed with `!` where null is possible.

## Resilience
- Outbound call with no timeout.
- Retry on a call that is not idempotent; retry with no backoff or limit.
- Background job that is not safe to run twice.

## Logging and config
- Secret, token or PII written to a log.
- Interpolated string in a log call in place of a message template.
- Failure path with no log, or a log with no identifier to correlate.
- Secret in `appsettings*.json`; option class with no validation at startup.
- `DateTime.Now` for stored or compared time; use UTC or `TimeProvider`.
- `float` or `double` for money.

## Tests
- Test that asserts on a mock it configured itself.
- Test bound to private implementation in place of observable behaviour.
- Time, randomness or ordering that makes a test non-deterministic.
