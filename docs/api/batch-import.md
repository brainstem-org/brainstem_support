---
layout: default
title: Batch import
parent: API
nav_order: 7.5
---
# Batch import
{: .no_toc}

The batch import endpoints turn the rows of a table, such as a lab spreadsheet or the export of another system, into BrainSTEM records. They apply the validation and the write rules of the [import tool](/webinterface/import-tool/) in the web interface, and every write goes through the REST API as the account that owns the token, so a row can do nothing that account could not do by hand.

Use them for many records of one kind: the subjects of a colony, a year of sessions, the recordings of those sessions. To create or change single records, use the record's own [resource](/api/#available-endpoints).

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## How an import runs

1. **Choose the import model** for each kind of record in your table (see [Import models](#import-models)). One row of a source table often describes several records, such as an animal and its surgery; each kind goes through its own model.
2. **Build the rows**: one object per row with the columns of the model.
3. **Validate.** The server reports what a run would do with each row and writes nothing.
4. **Run**, a few rows per request. Each row reports its own outcome and the records it wrote.
5. **Keep the outcomes** in a file next to the source, and import the next model, which may refer to the records you just created.

The [Python API tool](/tools/python-api-tool/#batch-import) does steps 3 to 5 for you, including the waiting, the retries and the file of outcomes.

## Requirements

- **A token.** The endpoints accept a personal access token only, in the `Authorization: Bearer` header, on the private portal.
- **Access level.** Looking up values and validating work with every [access level](/api/#access-levels), **Read only** included. Running needs **Read and write**. In the `projects` model, the columns that decide who has access need **Full access** (see [What a token may import](#what-a-token-may-import)).
- **Your role.** A row is written with your own permissions: you need the role in the project that creating the record by hand would need.

The [MCP server](/api/mcp/) does not offer batch import. An AI application can read the model pages through it and then needs the Python client or the REST API to validate and run.

## Endpoints

| Request | Purpose |
|---|---|
| `GET /api/private/import/lookup/?field=<column>&q=<text>` | The values your account can use for a column |
| `POST /api/private/import/validate/` | What a run would do with these rows; writes nothing |
| `POST /api/private/import/run/` | Validates the rows again and writes them |

## Import models

Each model has a public page with its columns, which of them are required, the choice codes and the lookup format of each column. The pages need no account:

```
https://www.brainstem.org/reference/batch-import.md
https://www.brainstem.org/reference/batch-import/<model>.md
```

| Model | Creates | A row whose record exists | Import after |
|---|---|---|---|
| [`projects`](https://www.brainstem.org/reference/batch-import/projects.md) | [projects](/api/stem/project/) | is skipped, by name | |
| [`subjects`](https://www.brainstem.org/reference/batch-import/subjects.md) | [subjects](/api/stem/subject/) | is skipped, by name | `projects`, `breedings` |
| [`procedures`](https://www.brainstem.org/reference/batch-import/procedures.md) | [procedures](/api/modules/procedure/) | every row creates | `subjects` |
| [`subject_logs`](https://www.brainstem.org/reference/batch-import/subject_logs.md) | [subject logs](/api/modules/subjectlog/) | every row creates | `subjects` |
| [`subject_log_entries`](https://www.brainstem.org/reference/batch-import/subject_log_entries.md) | dated entries of a subject log that exists | adds an entry to the log | `subjects`, `subject_logs` |
| [`breedings`](https://www.brainstem.org/reference/batch-import/breedings.md) | [breedings](/api/stem/breeding/) | is skipped, by name | `projects`, `subjects` |
| [`sessions`](https://www.brainstem.org/reference/batch-import/sessions.md) | [sessions](/api/stem/session/) | is skipped, by name | `projects`, `subjects` |
| [`behaviors`](https://www.brainstem.org/reference/batch-import/behaviors.md) | [behaviors](/api/modules/behavior/) | every row creates | `sessions`, `subjects` |
| [`data_acquisition`](https://www.brainstem.org/reference/batch-import/data_acquisition.md) | [data acquisitions](/api/modules/dataacquisition/) | every row creates | `sessions`, `experimental_interfaces` |
| [`manipulations`](https://www.brainstem.org/reference/batch-import/manipulations.md) | [manipulations](/api/modules/manipulation/) | every row creates | `sessions`, `experimental_interfaces` |
| [`experimental_interfaces`](https://www.brainstem.org/reference/batch-import/experimental_interfaces.md) | [experimental interfaces](/api/modules/experimentalinterface/) | every row creates | `subjects` |
| [`epochs`](https://www.brainstem.org/reference/batch-import/epochs.md) | [epochs](/api/stem/epoch/) | is skipped, by name within the session | `sessions`, `behaviors`, `data_acquisition`, `manipulations` |
| [`cohorts`](https://www.brainstem.org/reference/batch-import/cohorts.md) | [cohorts](/api/stem/cohort/) | is skipped, by name | `projects`, `subjects` |
| [`collections`](https://www.brainstem.org/reference/batch-import/collections.md) | [collections](/api/stem/collection/) | is skipped, or gets its missing sessions added when the row names it in `collection__id` | `projects`, `sessions` |

- **Import after** applies to the references a row actually uses. Split a model into stages when its rows refer to each other: parent subjects, then breedings, then the offspring that name those breedings.
- **A value that another model holds is imported through that model.** Do not store it as text in a description or notes column of a different record: there it cannot be searched, filtered or exported as what it is.
- **A kind of record without a model** in this table cannot be batch imported. Create it through its own resource.

Scripts can read the same information as `batch_import` in `https://www.brainstem.org/reference/data/api_surface.json`.

## Rows

```json
{
  "import_model": "sessions",
  "import_id": "theta-maze-2026-03",
  "rows": [
    {"row_id": "sessions.csv:2",
     "values": {"project__name": "Place cells", "session__name": "M03_2026-03-02",
                "session__session_type": "subject", "session__subjects": "M03"}}
  ]
}
```

- **`row_id`** is a string of at most 80 characters, unique within the import. Derive it from the source, such as the sheet and line number, so every outcome maps back to the row it came from.
- **`values`** holds the columns of the model. An unknown column is an error. Values are text, as in a table cell: several values are separated by commas, dates are `YYYY-MM-DD`, and a JSON column takes an object or its JSON text. Leave out the optional columns you have no value for.
- **`import_id`** is needed for a run only (see [Running](#running)).
- **`active_projects_only: true`** narrows project lookups to your active projects. By default every project you may change is used.

{: .important }
> Never fill a required column with a value the source does not give. Ask whoever owns the data, as for any other write.

## Looking up values

Columns that name an existing record, such as a project, a strain or a setup, accept the values the lookup returns:

```bash
curl -g -H "Authorization: Bearer $BRAINSTEM_API_TOKEN" \
     "https://www.brainstem.org/api/private/import/lookup/?field=subject__strain&q=C57&species=Mus%20musculus"
```

The answer is `{"success": true, "results": [...]}`. A column that depends on another is narrowed by passing that value: `species`, `subject`, `session`, `project`, `setup`, `atlas`, `supplier`, `inventory`, `subtype` or `material_type`.

## Validating

`POST /api/private/import/validate/` takes at most 500 rows and 2 MB (2,097,152 bytes) per request. The answer has `valid`, a `summary` (rows per action, `warnings`, `blocked`) and one entry per row with `row_id`, `action` and `messages` (each with `severity`, `code`, `message` and `field`). Add `"detail": true` to the body to get each row's `normalized_values` and `resolved`, the id every name resolved to.

| `action` | A run would |
|---|---|
| `create` | create the row's records |
| `create_entry` | add an entry to an existing log |
| `append_sessions` | add sessions to an existing collection (`append_count` of them) |
| `skip_existing` | leave the row out, because a record with this name exists |
| `blocked` | refuse the row; `messages` say why |

A validation sees its own rows and the records that exist, nothing else. Rows that name records another part of the import will create, such as sessions of subjects that are not imported yet, stay `blocked` until that part has run. Validate each model after the ones it depends on have been written.

## Running

`POST /api/private/import/run/` takes at most 50 rows and 2 MB per request. Validate everything first, then send the rows in order.

- **`import_id` is required**: 8 to 64 letters, digits, `-` or `_`. Choose it once per import model of an import and send it with each of its requests.
- **A row is written once.** The server keeps the outcome of every written row under its `import_id` and `row_id` for up to 7 days. Sending the same row again in that time returns the first outcome with `replayed: true` and writes nothing. A row whose input changed, or that is still being written, comes back as `unknown`.
- **A request with a blocked row writes no new rows.** The answer is `400` with the validation and the outcomes of the rows, including those written by an earlier request. Keep them.
- **The server stops starting rows after about 20 seconds** and reports the rest as `not_processed`. Send those again.
- **After a timeout or a lost response**, send the same request again soon, with the same account, model, rows and identifiers. If more than 7 days passed, check the records in BrainSTEM before you retry, to avoid duplicates.

The answer has `success` (false when any row is `failed`, `partial` or `unknown`), a `summary` (rows per status) and one entry per row in request order: `row_id`, `status`, `records` (each with `op`, `resource` and `id`), and `error` or `warnings` when there are any.

| `status` | Meaning | What to do |
|---|---|---|
| `created` | The row was written; `records` lists what it created or changed. | Keep the ids. Never send the row under another `import_id`. |
| `unchanged` | The row needed no write. | |
| `skipped_existing` | A record with this name exists and was left as it is. | |
| `failed` | The row was not written; `error` says why. | Correct it and send it again. |
| `partial` | Some of the row's records were written before it failed. | Look at each record in `records` before you decide how to finish. |
| `not_processed` | The time or row budget ran out before the row started. | Send it again. |
| `unknown` | The row is in progress or its outcome is not available. | Check the records in BrainSTEM first. Never retry under a new `import_id` or `row_id`. |

{: .warning }
> A `created` row can include an update: a log that got an entry, or a collection that got sessions. The id it returns then names a record that existed before the import. Never delete that record to undo the row.

## What a token may import

A row that asks for more than the token allows is `blocked` by validation, before anything is written.

- **Sharing columns of the `projects` model** (`project__authenticated_groups`, `project__users__can_change`, `project__users__is_manager`, `project__users__is_owner`) decide who has access and need a **Full access** token.
- **`project__is_public`** must stay empty or `false`. A token makes a project public afterwards, with [`set_visibility`](/api/#access-levels).

## With the Python client

Version 2.3 of the [Python API tool](/tools/python-api-tool/#batch-import) wraps the three endpoints (see its [installation note](/tools/python-api-tool/#installation) while 2.3 is not yet on PyPI):

```python
client.import_lookup("subject__strain", "C57", species="Mus musculus")

check = client.import_validate("sessions", rows)
if check["valid"]:
    report = client.import_rows("sessions", rows, state_file="sessions.import-state.jsonl", progress=print)
    print(report["summary"], report["needs_attention"])
```

```bash
brainstem import validate sessions sessions.csv
brainstem import run sessions sessions.csv
```

`import_rows` sends small batches, waits out the rate limits, and writes every outcome to the state file, so an interrupted import continues where it stopped.

## Limits and errors

| Limit | Value |
|---|---|
| Rows per validation request | 500 |
| Rows per run request | 50 |
| Size of a request body | 2 MB (2,097,152 bytes) |
| Length of a `row_id` | 80 characters |
| Requests to these endpoints | 120 per minute per account |
| Rows started | 300 per minute per account |
| How long the outcome of a written row is kept | 7 days |

Scripts can read the current values from `batch_import.limits` in the public reference.

| Status | Meaning | What to do |
|---|---|---|
| `400` `{"success": false, "error": "..."}` | The request is malformed, names an unknown model or column, or holds a blocked row | Read `error` and, where present, `validation` and `rows` |
| `403` | A run was requested with a **Read only** token | Use a token with **Read and write** |
| `429` | The request limit was reached | Wait `Retry-After` seconds and send the request again unchanged |
| `200` with rows `not_processed` | The time or row budget ran out during a run | Send those rows again |
| `503` | The import service cannot count rows or keep outcomes right now. This request wrote nothing | Try again later |

## Related

- [Import tool](/webinterface/import-tool/): the same import in the web interface, in a grid or from CSV templates.
- [Python API tool](/tools/python-api-tool/#batch-import): `import_validate`, `import_rows` and the `brainstem import` commands.
- [Agent reference](/api/reference/): the model pages are part of it.
- [Access levels](/api/#access-levels): what a token may do.
