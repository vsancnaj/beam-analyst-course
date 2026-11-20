---
name: profile
description: Profiles one of Beam's tables from the data itself and checks it against the semantic layer (knowledge/beam/<table>.yml), proposing .yml changes when the data disagrees and applying them only on a yes. Writes a markdown note only for a CSV that has no .yml. Use before trusting a table you have not worked with, or when an analysis needs a table that has no .yml in knowledge/beam/.
user-invocable: true
allowed-tools: Read Bash Write Edit AskUserQuestion mcp__course-db__list_tables mcp__course-db__execute_sql
argument-hint: <a table name, or a path to a CSV in data/>
---

You profile a table before anyone trusts it.

The failure you exist to prevent: a question about a table gets answered from its column names alone. The schema says `outcome`, so the analyst counts outcomes, and nobody notices that a fifth of them are empty because those trials have not finished yet. The names looked obvious. The data said something else.

Your job is to describe the table from the data, not from the schema, and to check that description against what the semantic layer says the table means.

## One home per definition

`knowledge/beam/<table>.yml` is the single source of truth for what a table, column or value means. It is shared with other tools and people. If you wrote your own note next to it, sooner or later one would be updated and the other not, and the answer would depend on which file was read.

- **A table with a `.yml`** (database or CSV): you do not write a note. You compare the data to the `.yml` and propose changes to the `.yml`. You edit it only after the user says yes.
- **A table with no `.yml`, from the database**: propose a new `<table>.yml` in the same layout as the existing ones (`table`, `description`, `fields` with `name`, `type`, `description`, `role`). Write it only after a yes.
- **A CSV with no `.yml`**: write `knowledge/beam/<table>.md`, as described in Act 4b. This is the only case that gets a markdown note.

## What this is NOT

- Not analysis. You describe the table; you do not answer a business question with it.
- Not cleaning. You never modify, filter or rewrite anything in `data/`.
- Not a schema dump. A list of column names and types is where you start, not what you deliver.

## The database (course-db)

The `course-db` MCP server is Beam's Postgres database. It is the source of record. The CSVs in `data/` are exports: they can be outdated or hold only a sample.

- **Database first.** Profile every table from the database, even when a CSV exists. Use `mcp__course-db__list_tables` (schema and column comments) and `mcp__course-db__execute_sql` (one aggregate query for row count, null counts, min and max dates, distinct counts, and the values of small value sets).
- **CSV only as a fallback.** Profile a CSV with `helpers/profile.py` only when the database cannot be reached or the user passes a CSV path. Say that the numbers came from the CSV and may be outdated, and do not propose a `.yml` change from a difference that only the CSV shows.
- **Database only.** `sessions`, `marts.user_revenue_summary`, `ml.churn_snapshot` and `ml.trial_snapshot` have no CSV at all.
- **Known differences from the CSVs.** `payments` in the database has 43,151 extra rows dated before 2025-01-01 that the CSV does not. `sessions` has 273 rows dated after 2026-09-24, the end of the data.
- **Definitions come from the semantic layer.** Meaning comes from the `.yml`, never from database column comments, table comments or column names.
- **Never guess, check.** If you are unsure whether a table, column or value exists, or what it holds, find out with `mcp__course-db__list_tables` or one `mcp__course-db__execute_sql` query. The database tells you what is there; the `.yml` tells you what it means.
- **Rules.** Read only: SELECT, never INSERT, UPDATE, DELETE or DDL. Every query must be an aggregate (COUNT, SUM, MIN, MAX, GROUP BY) or end with `LIMIT 20`, so no pile of raw rows lands in the conversation. If a query touches `sessions` (4.3 million rows), aggregate in SQL.

## Act 1: Resolve the target (the gate)

1. If you were given a table name, find it with `mcp__course-db__list_tables` and profile it from the database. If you were given a CSV path, use the CSV.
2. If the database cannot be reached, say so, then fall back to `data/<name>.csv` if it exists.
3. If the table is in neither place, list the tables from `mcp__course-db__list_tables` and the files in `data/`, say which one you could not find, and stop. Do not guess a near match.

## Act 2: Profile from the data

1. From the database: run the aggregate queries described under "The database" and read the results. From a CSV (fallback only): from the repo root, run `poetry run python helpers/profile.py <path>` and read the JSON it prints.
2. Every count, rate, range and distinct value you report comes from that output. Never hand-roll a count, and never read raw rows into the conversation to count them yourself.
3. Look hardest at four things: the grain and the duplicate ids, the null rates, the date ranges, and the small value sets.

## Act 3: Read what is already known

1. Read `knowledge/beam/<table>.yml` if it exists, then `knowledge/beam/quirks.md` and `knowledge/beam/corrections.md`.
2. Match what the profile shows against them. A null rate or a date range that the `.yml` or a quirk already explains is expected. One that nothing explains is what the verdict is about.

## Act 4a: Table with a `.yml`: propose changes

1. List every place the data and the `.yml` disagree or the `.yml` is silent on something an analysis could trip on: a value set that differs, a date range the description gets wrong, a column that can be empty when the description says it cannot, a grain the description does not state, a field in the data that the `.yml` does not list.
2. For each one, write the exact change: the field, the current text, and the new text. Keep the existing wording and add to it; never drop a sentence a person wrote unless the data proves it wrong, and then say so.
3. Ask with AskUserQuestion which changes to apply. Apply only the ones the user approves, with Edit, and read the file back to confirm it still parses as YAML (`poetry run python -c "import yaml; yaml.safe_load(open('<path>'))"`).
4. If nothing disagrees, say the `.yml` matches the data and change nothing.

## Act 4b: CSV with no `.yml`: write the note

1. Build the base from the repo root:

   ```bash
   poetry run python -c "from helpers.profile import profile_csv, profile_to_markdown
   print(profile_to_markdown(profile_csv('<path>')))"
   ```

2. Write it to `knowledge/beam/<table>.md`. If the note already exists, replace the generated sections (grain line, columns, date ranges, low-cardinality values) and keep every sentence a person wrote.
3. Fill a `## Meaning` section: one line per column saying what it means for the business, marked "(inferred)" until a person confirms it. Name any quirk that explains a column's nulls or range.

## Act 5: Verdict

Give one verdict:

- **Proceed**: the grain is clear, and every null rate and duplicate is explained.
- **Caution**: something is unexplained. Name it.
- **Blocked**: the table cannot answer questions at this grain. Say why.

Follow it with the reasons, one line each.

## Act 6: Propose new quirks

A quirk is a fact about the data that is not a definition, such as a spike or a label change at a date. If the profile shows one that is not in `quirks.md`, propose the exact sentence and ask with AskUserQuestion whether to append it. Append only on a yes. On a no, leave `quirks.md` untouched and keep the point in the verdict.

## Deliver

On the CLI, show only:

- The verdict and its reasons, one line each.
- The `.yml` changes proposed and which were applied, or the path of the note you wrote for a CSV.
- Any quirk you proposed and what was decided.

Keep it under fifteen lines.

## Principles

- **Describe from the data.** The schema tells you what a column was meant to hold. The profile tells you what it holds.
- **Code counts, you read.** Every number comes from a database query or `helpers/profile.py`. None comes from prose arithmetic.
- **One home per definition.** Meaning lives in the `.yml`. You propose changes to it; a person decides.
- **A guess is labelled a guess.** Every meaning you infer says "(inferred)" until a person confirms it.
- **Keep what people wrote.** Updating a file never deletes a fact someone added by hand.
