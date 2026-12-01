# IMDb PostgreSQL Practice

[Engineering portfolio](https://github.com/Ighorreis97) · PostgreSQL · SQL · relational data exploration

An introductory relational data analysis exercise using a course-provided IMDb database snapshot and PostgreSQL. Completed during IV1351 — Data Storage Paradigms at KTH Royal Institute of Technology.

This project documents experience importing a substantial SQL dump, inspecting relational tables and querying entertainment metadata.

**Status:** Documentation of completed practice, not a standalone analytics application. The original course dataset and assessed quiz solutions are not distributed here.

## Data ingestion

The database was imported locally through the PostgreSQL command-line interface (`psql`). The workflow was:

1. Set up a local PostgreSQL instance and a suitable database role.
2. Create a dedicated IMDb database.
3. Import the uncompressed SQL snapshot.
4. Inspect the resulting tables and run analytical queries.

Use an authorized copy of the snapshot and a disposable local database. SQL dumps may execute statements that create, replace or modify database objects; inspect the file before importing.

For an existing local database role, an illustrative CLI workflow is:

```bash
createdb imdb
psql -d imdb -v ON_ERROR_STOP=1 -f imdb_dump.sql
```

The actual course snapshot may require a particular role or permissions. Follow its authorized setup instructions.

## Dataset scale

![Approximate row counts across six imported IMDb tables](images/dataset-scale.svg)

The chart shows approximate counts recorded during the original coursework, not a new database measurement. The six displayed counts sum to about 18.24 million rows after rounding.

Previously recorded import counts indicate approximately 18.25 million records across six tables, including titles, ratings, names, principals, crew and alternative titles. These are counts from the course snapshot, not the current IMDb dataset. The complete schema and precise counts have not been independently rechecked for this repository.

## SQL skills practiced

- Filtering records and sorting results.
- Joining title metadata with ratings.
- Grouping and aggregation.
- Subqueries and group-level filtering.
- Extracting distinct categorical combinations.
- Working with relational identifiers and aliases.

### Illustrative schema inspection

The following example is provided as a general PostgreSQL inspection query, not as an original assessed submission:

```sql
SELECT table_name, column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;
```

This helps identify the available relations, columns and types before writing analytical queries.

## Data availability and scope

The original SQL dump is not included. IMDb data is subject to its applicable usage terms; obtain permitted datasets from [IMDb's official non-commercial datasets page](https://developer.imdb.com/non-commercial-datasets/). Those current TSV datasets are not necessarily equivalent to the course SQL snapshot.

This repository documents introductory SQL work rather than claiming new research findings, advanced analytics or independently verified benchmarks.

## Academic context

Ighor Halmenschlager Reis — KTH Royal Institute of Technology, IV1351, 2026.
