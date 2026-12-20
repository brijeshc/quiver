# Hunt list for /deep-review

Work in this priority order.
Items 9 to 16 are the bugs that pass the tests and a first read: do not skip them because a change looks clean.

1. **Logic errors** - inverted conditions, off-by-one, wrong operator, unreachable branches, early returns that skip cleanup.
2. **Edge cases** - empty/null/undefined, zero, negative, max-size, unicode, duplicate entries, already-deleted records.
3. **Error handling** - swallowed exceptions, errors that leave partial state, missing rollback, error paths that themselves throw.
4. **Concurrency & async** - race conditions, missing awaits, shared mutable state, stale closures, double-fire on retry, ordering assumptions.
5. **Resource handling** - leaks (handles, listeners, subscriptions, timers), unbounded growth, missing pagination, a query added inside a loop or to a list with a query budget.
6. **Security** - injection (SQL/command/path/template), unsafe deserialization, secrets in code or logs, missing authz on new endpoints, trusting client input. (For a dedicated pass, run `/security-audit`.)
7. **Contract breaks** - changed signatures or return shapes with un-updated callers, API/DB schema changes without migration, broken serialization compatibility.
8. **Data integrity** - writes without validation, lossy conversions, timezone/precision bugs, float money math.
9. **Lost updates** - a save that sends fields the person did not change; a row that two people, or two parent records, can edit; a read-then-write with no lock and no "the value I saw" check; a lock taken after the read it should protect; a conflict check that fires when nobody changed anything.
10. **A rule enforced at one door** - the same data changed through another endpoint, an older screen, an import, an admin tool, or a job; a neighbouring state with the same effect as the guarded one (archived or draft beside inactive) left unguarded.
11. **Derived and unset values** - a default worked out from the very thing it decides (a missing setting deciding whether that setting is required); behaviour for rows that have no value yet; a derived value treated as if someone had chosen it.
12. **Numbers that sit together** - a count beside a list from a different query (soft-deleted, hidden, or filtered rows in one and not the other); a total that is not the sum of its parts; one metric computed two ways on two screens.
13. **Promises the interface makes** (when the change has UI) - a label or link that does not match where it lands; an action offered that the server will always refuse; a link into a filtered view that opens empty; a claim shown while data is still loading; zero, one, and many forms; a value the client does not know from a newer or older server.
14. **Rollout** - new client against the old server and the reverse; deploy order between repos or services; a migration that fails on an empty database, cannot be reversed, drops history in its data step, or leaves existing rows without a sensible value.
15. **Tests that lie** - a fixture the real producer could never send; an assertion weaker than the test's name; a test that passes without the change; a new endpoint missing from the permission tests.
16. **The record of what happened** - an audit or log entry that cannot tell on from off, or who from whom; a save that changed nothing logged as a change; an error swallowed where someone will need it.
