# Script shape for /data-fix

Every name here is invented.
Adapt the shape to the project's database and its conventions for one-time scripts.

## The parts, in order

1. **Header comment**: what is wrong, how it was proven (the query and its count, with the date), what the script changes, and who asked for it.
2. **Switches at the top**: `dry_run` (default true) and `expected_rows` (the proven count).
3. **Guard**: count the rows the predicate selects; stop with a clear message when the count is not `expected_rows`.
4. **Backup**: copy the key and the old values of the selected rows into a backup table named for this fix.
5. **Change**: update only the selected rows, with the same predicate.
6. **Report**: print the rows changed, by id.
7. **Dry-run exit**: when `dry_run` is true, undo everything and say so.

## PostgreSQL skeleton

One block that runs as a whole in any SQL client.
Keep comments free of apostrophes, since some clients split statements on them.

```sql
DO $fix$
DECLARE
  dry_run       boolean := true;   -- set to false for the real run
  expected_rows integer := 12;     -- proven on 2030-01-15
  found_rows    integer;
BEGIN
  SELECT count(*) INTO found_rows
  FROM invoice
  WHERE status = 'paid' AND paid_at IS NULL;

  IF found_rows <> expected_rows THEN
    RAISE EXCEPTION 'Expected % rows, found %. Nothing changed.', expected_rows, found_rows;
  END IF;

  CREATE TABLE IF NOT EXISTS fix_2030_01_invoice_paid_at AS
    SELECT id, paid_at FROM invoice WHERE false;

  INSERT INTO fix_2030_01_invoice_paid_at (id, paid_at)
  SELECT id, paid_at FROM invoice
  WHERE status = 'paid' AND paid_at IS NULL;

  UPDATE invoice
  SET paid_at = settled_at
  WHERE status = 'paid' AND paid_at IS NULL;

  RAISE NOTICE 'Changed % rows.', found_rows;

  IF dry_run THEN
    RAISE EXCEPTION 'Dry run: nothing was changed. Set dry_run to false to apply.';
  END IF;
END
$fix$;
```

The dry run ends in an exception on purpose: the block's work is undone, and the message says why.

## Rollback

```sql
UPDATE invoice i
SET paid_at = b.paid_at
FROM fix_2030_01_invoice_paid_at b
WHERE i.id = b.id;
```

## Verify

Returns no rows when the fix holds.

```sql
SELECT id FROM invoice WHERE status = 'paid' AND paid_at IS NULL;
```

## Traps

- A predicate that also matches rows created after the proof: pin it by id list or by a date bound.
- A row with no parent record yet: the script creates it, or the guard counts it out.
- A schema change the script depends on: name the migration that must be deployed first.
- Two fixes in one script: one defect, one script, one backup table.
- A backup table left for ever: the run sheet says when it may be dropped.
