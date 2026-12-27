# Global Intelligence Watch — Operational Status

**Last verified:** 27 December 2026  
**Repository:** `johnjohn112357/g1`, branch `main`  
**Render service:** `global-intelligence-watch` — `https://global-intelligence-watch.onrender.com`  
**Overall state:** Web service reported not suspended; durable database-backed collection is currently blocked.

## Verified infrastructure

- Render web service `srv-dbrcqagae00c73f9peug` is configured from this repository's `main` branch and is reported not suspended.
- Latest recorded deployment is commit `d17d833fd09e1a8b3e4b51e237807288fac644cb`, marked live.
- Render PostgreSQL `giw-intelligence-db` (`dpg-dbrcq7l9fdbs73e0mi60-a`) is **suspended by billing**. Its recorded expiry was 13 December 2026; last update was 13 December 2026.
- Render service environment variable **names** include `DATABASE_URL`, `GIW_BACKGROUND_COLLECTOR` and `GIW_DATABASE_URL`. Values were not accessed or exposed; the presence of a variable name does not prove that it points to a valid database.
- The independent GitHub Actions workflow `.github/workflows/collect.yml` is scheduled every ten minutes and requires the repository Actions secret `GIW_DATABASE_URL`.

## Latest collection workflow evidence

The latest ten scheduled/manual workflow runs inspected on 27 December 2026 all ended in failure. The latest run:

- [Run 52076941199](https://github.com/johnjohn112357/g1/actions/runs/52076941199)
- Dependency installation succeeded.
- The **Validate external database secret** step failed because `GIW_DATABASE_URL` was empty in the workflow environment.
- The collector/persistence step was skipped.

This establishes that the GitHub Actions secret is absent or empty for the workflow. No database connection string or secret value was read.

## Consequences

- The Render PostgreSQL instance cannot currently be treated as an available persistence layer.
- The scheduled independent collector is not persisting records; the current workflow fails before collection.
- Do not claim that continuous collection or durable archive history is operational.
- Existing code and repository records remain available. No database rows were inspected, exported, modified or deleted during this audit.

## Safe recovery path

1. Owner confirms whether a separate external PostgreSQL database (the README describes Neon as the suggested provider) already exists and whether it contains the intended GIW archive.
2. If it exists, the owner adds its pooled SSL connection string as the GitHub Actions repository secret named `GIW_DATABASE_URL`. Never place the connection string in Git, chat messages or public documentation.
3. Run the workflow manually and confirm that the secret-validation and collection steps succeed.
4. Only after a successful collector run, verify database tables/row counts and confirm that the Render web service points to the same external database.
5. If historical migration from the suspended Render database is required, first establish whether the source is recoverable and obtain a safe backup/export. Do not delete, replace or overwrite any database before confirming recovery and row counts.
6. Re-check the application health endpoint and archive/history APIs after connection cutover.

**No paid resource was created, no database was restored or replaced, and no environment variable or secret was changed during this audit.**
