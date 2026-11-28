# PostgreSQL 19.0 source review

Reviewed on 2026-11-28 against the official
[PostgreSQL 19.0 source archive](https://www.postgresql.org/ftp/source/v19.0/)
and the [PostgreSQL 19 RC 1 source archive](https://www.postgresql.org/ftp/source/v19rc1/).
The SHA-256 of `postgresql-19.0.tar.bz2` matched the publisher's checksum
`a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d`.

- In `src/bin/pg_dump/pg_dump.c`, `dumpTableSchema()` now quotes named
  table-level NOT NULL constraints using `fmtId()`. PgDumpPlane already quotes
  the constraint name in its column definition. The round-trip test now uses
  the name `"Source Required"`, which requires quoting.
- The final release retains `appendIndexStatTargets()` for standalone indexes
  and constraint-backed indexes, along with the session setting that forces
  `standard_conforming_strings` on. PgDumpPlane already handles both.
- The catalog fields used by PgDumpPlane and `pg_dump_sort.c` are unchanged
  between the two archives. Other changes cover binary upgrades, extended
  statistics, archive handling, and command-line options, outside the library's
  documented plain-text scope.
- CI uses the stable PostgreSQL 19 image. The restore compatibility test
  includes the final release's `19.0` dump header.

## Local verification

All 62 tests passed against PostgreSQL 19.0 on Windows, with the native
`pg_dump` 19.0 comparison tests enabled. The WinForms sample built in Release
with zero warnings and errors.

See the [RC 1 source review](postgresql-19-rc1-review.md) for earlier changes
and the [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html)
for the full upstream release scope.
