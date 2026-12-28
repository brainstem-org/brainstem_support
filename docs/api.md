---
layout: default
title: API
nav_order: 5
has_children: true
has_toc: false
---
# API
{: .no_toc}
The BrainSTEM REST API gives programmatic access to the complete data model: every record you can see in the web interface can be read, created, changed and deleted through HTTPS endpoints that return JSON. [API tools](/tools/) exist for Python and MATLAB, AI assistants can connect through the [MCP server](/api/mcp/) or the [agent skills](/tools/agent-skills/), and the server describes itself in a machine-readable [reference](/api/reference/) that is generated from its code.

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Quick start

1. Create a token on your [API token page](https://www.brainstem.org/private/users/tokens/) (see [Authentication](#authentication)) and copy it.
2. Install the Python client and put the token in the environment:

   ```bash
   pip install brainstem_python_api_tools
   export BRAINSTEM_API_TOKEN="<token>"
   ```

3. List your sessions and create one:

   ```python
   from brainstem_api_tools import BrainstemClient

   client = BrainstemClient()                      # reads BRAINSTEM_API_TOKEN
   sessions = client.load("session").json()["sessions"]
   print(len(sessions), "sessions on the first page")

   created = client.save("session", data={
       "name": "Example session",
       "projects": ["<project-id>"],
       "session_type": "subject",
       "subjects": ["<subject-id>"],
       "date_time": "2026-03-02T10:00:00Z",
   }).json()
   print(created["session"]["id"])
   ```

The same read and write with curl:

```bash
curl -H "Authorization: Bearer $BRAINSTEM_API_TOKEN" \
     https://www.brainstem.org/api/private/stem/session/

curl -X POST \
     -H "Authorization: Bearer $BRAINSTEM_API_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "Example session", "projects": ["<project-id>"], "session_type": "subject", "subjects": ["<subject-id>"], "date_time": "2026-03-02T10:00:00Z"}' \
     https://www.brainstem.org/api/private/stem/session/
```

Replace `<project-id>` and `<subject-id>` with the ids of entries you can change; open the entry in the web interface and copy the id from the address bar or the **API** button ([Finding an ID](/webinterface/import-tool/#finding-an-id)). A new session is recorded as performed unless you send `"status": "planned"`. The required fields of every resource are on its page under [Available endpoints](#available-endpoints).

## Authentication

BrainSTEM uses **Personal Access Tokens** (PATs) for API authentication. Because BrainSTEM enforces two-factor authentication (2FA), tokens are issued through the browser only: your password is never typed into a script or a command line tool.

| Token type | Lifetime | How to obtain | Best for |
|------------|----------|---------------|----------|
| **Personal Access Token** | One year from creation. Using the token does not extend it; create a new one before it expires. | Web UI, or the device authorization flow built into the Python and MATLAB tools | Scripts, integrations, CLI tools, AI assistants |

A user can hold up to 10 personal tokens. Each token has a name and an [access level](#access-levels), **Read only**, **Read and write** or **Full access**, records when it was last used, and can be deleted at any time. Deleting takes effect immediately. [Checking a token](#checking-a-token) shows when it expires.

### Option 1: Create a token in the web UI
{: .no_toc}

Open your [API tokens page](https://www.brainstem.org/private/users/tokens/) (avatar menu → **Security & access** → **API tokens**) and click **Create token**. You are asked to confirm your password and 2FA code first. Enter a **Token name** such as "Analysis pipeline", choose the **Access** the script needs (see [Access levels](#access-levels); **Read and write** is preselected), and click **Create token**. Copy the token right away; it is shown only once.

Use it as a bearer token:

```bash
curl -H "Authorization: Bearer $BRAINSTEM_API_TOKEN" \
     https://www.brainstem.org/api/private/stem/project/
```

{: .important }
> Whoever holds a token acts as you, within its access level, until it expires a year later or you delete it. A **Read only** token reads everything you can read. A **Read and write** token also creates, changes and deletes records as a contributor. A **Full access** token does everything your own role allows, including deleting projects, publishing and changing members. Keep every token out of shared code and notebooks, for example in the `BRAINSTEM_API_TOKEN` environment variable that all BrainSTEM tools read, and delete it on your token page if it leaks.

### Access levels
{: .no_toc}

Every token has an access level. You choose it when you create the token, on the approval page of the device flow, or on the sign-in page of an application you connect to the [MCP server](/api/mcp/#connecting). It means the same in the REST API, in the Python and MATLAB tools and through the MCP server.

The level is a ceiling on the [role](/datamodel/permissions/) you hold on a record, so a script or an AI application works as a collaborator and not with everything your account may do.

| Level | Works as | May |
|---|---|---|
| **Read only** | a member | read the records you have access to |
| **Read and write** | a contributor | also create records, and change and delete what a project or lab resource contains: sessions, subjects, procedures, logs and their entries, equipment, stock |
| **Full access** | you, with your own role: manager or owner where you are one | also change or delete a project, a lab resource (setup, inventory, protocol, license, data storage, behavioral assay) or a laboratory itself, make it public or private, and change who has access to it (its `users` and `groups` fields) |

- **Never more than your role.** A **Full access** token on a project where you are a contributor still works as a contributor.
- **Beyond the level:** the request answers `403` with a message that names what the token lacks.
- **Groups, invitations and join requests** need **Full access**, and so does leaving a project or lab resource. They change your own access, which no role covers.
- **Creating a project or lab resource** is an ordinary write, but changing it afterwards is not, because only its owner may. With a **Read and write** token, send every field in the create.
- **Making a record public** has one request, which needs **Full access**: `POST /api/private/<app>/<resource>/<id>/set_visibility/` with `{"is_public": true}`. `is_public: true` in an ordinary create or update of a private record is refused with `400`, so no request publishes by carrying the field along. Sent back for a record that is public already, as a script that saves a whole record does, it changes nothing and is accepted. Making a record private again also needs **Full access**.
- **Deleted records** can be restored in the web interface by the users who had access to them; see [Deleted entries](/webinterface/deleted-entries/).
- **Administrator roles**, such as approval rights for the shared catalogs, are never carried by a token. They work in the web interface only.
- **How to tell:** the token page shows **Access: Read only**, **Read and write** or **Full access** beside each token. The level is fixed when the token is created; to change it, create a new token and delete the old one.
- **Older tokens:** a token created before access levels existed keeps everything it could do and is shown as **Full access**. Replace it with a token of the level its script needs.

The web interface is not affected by any of this: it uses your browser session, not a token.

### Read-only tokens
{: .no_toc}

A **Read only** token "Reads everything you can read. Changes nothing." Use one for everything that only reads: analysis scripts, dashboards, a pipeline that pulls metadata, a shared computer, an AI agent that searches and exports.

- **What works:** every `GET` request on the private and public portals: lists, single records, the recent-activity feed, token information and direct exports (`GET .../export/`).
- **What is refused:** every `POST`, `PUT`, `PATCH` and `DELETE`, whatever your role in the project. The answer is `403` with `"detail": "This token may only read: ..."`, and it comes before the request is looked at, so nothing is validated or changed. This includes requesting a background export job, which is a `POST`; use the direct export instead.
- **The one exception:** checking the rows of a [batch import](/api/batch-import/) (`POST /api/private/import/validate/`), which writes nothing. Running the import needs **Read and write**.
- **Where it applies:** in the REST API, in the Python and MATLAB tools and the `brainstem` command line when they use the token (`BRAINSTEM_API_TOKEN`), and on the [MCP server](/api/mcp/#connecting), which then offers no writing tools.

### Option 2: Device authorization flow
{: .no_toc}

The Python and MATLAB tools and the `brainstem` command line sign you in through the browser. The tool asks the server for a device session, opens the approval page, and polls until you approve. The approval page requires your normal login including 2FA and asks for the token's **Access**: **Read only**, **Read and write** (preselected) or **Full access** (see [Access levels](#access-levels)).

In a headless environment (a server or a container without a browser) the tool prints the approval URL and a short code; open the URL on any device, enter the code and approve.

A token obtained this way appears on your token page under **Personal tokens** with the client name and a timestamp, has the same one-year lifetime, and can be deleted like any other. The requests behind the flow are described under [Device authorization protocol](#device-authorization-protocol), for authors of other clients.

### Checking a token
{: .no_toc}

`GET /api/auth/token/info/` with the bearer header returns the token's user, type, issue and expiry times. It answers `401` when the token is invalid or revoked.

### Authentication in the Python and MATLAB tools
{: .no_toc}

- **Python:** `BrainstemClient()` reads `BRAINSTEM_API_TOKEN`, then a cached token, and otherwise opens the browser; `BrainstemClient(headless=True)` prints the code instead. See the [Python API tool](/tools/python-api-tool/).
- **MATLAB:** `BrainstemClient()` reads `BRAINSTEM_API_TOKEN`, then a cached token, and otherwise opens the browser. See the [MATLAB API tool](/tools/matlab-api-tool/).
- **Web API tool:** uses your browser session; no token needed. See the [Web API tool](/tools/web-api-tool/).
- **MCP server:** sign in from the AI application, or send a token in the bearer header; see [MCP server](/api/mcp/#connecting).
- **Agent skills:** `brainstem login` in your own terminal, or `BRAINSTEM_API_TOKEN`; see [Agent skills](/tools/agent-skills/#connecting-to-brainstem).

Both clients and the NWB exporter also read `BRAINSTEM_API_URL` to talk to another server than `https://www.brainstem.org`.

### Security best practices
{: .no_toc}

- Never type your password into a script. Use the device flow or create a token in the web UI.
- Keep tokens out of version control, logs and shared notebooks.
- Give each script, machine and AI application its own named token so you can delete one without touching the others.
- Give each token the lowest [access level](#access-levels) its script needs: **Read only** unless it has to write, and **Full access** only for a script you would trust with deleting projects, publishing and changing members.
- Delete unused tokens on your [API tokens page](https://www.brainstem.org/private/users/tokens/).

### Device authorization protocol
{: .no_toc}

The requests the clients make during the [device authorization flow](#option-2-device-authorization-flow):

```
# Step 1 — the tool starts a device session (no authentication)
POST /api/auth/device/        body: {"client_name": "my-script"}
→ {"session_id": "...", "device_code": "...", "user_code": "WXYZ-1234",
   "verification_uri": "https://www.brainstem.org/account/authorize/",
   "verification_uri_complete": "https://www.brainstem.org/account/authorize/?session=...",
   "expires_in": 900, "interval": 5}

# Step 2 — you approve in the browser (with 2FA)

# Step 3 — the tool polls until approved
POST /api/auth/device/token/  body: {"device_code": "..."}
→ {"status": "authorization_pending"}            ← keep polling every 5 s
→ {"status": "success", "token": "...", "token_id": 42, "token_name": "my-script 2026-03-29 14:30:10"}
```

All poll responses return HTTP 200 with a status in the body:

```json
{"status": "authorization_pending"}   // keep polling
{"status": "success", "token": "..."}  // done; the token is returned exactly once
{"error": "access_denied"}            // you clicked Deny
{"error": "expired_token"}            // the 15-minute window elapsed; start again
{"error": "already_used"}             // the token was already collected
```

## Endpoint structure

All record endpoints follow one pattern:

```
https://www.brainstem.org/api/{portal}/{app}/{resource}/
https://www.brainstem.org/api/{portal}/{app}/{resource}/{id}/
```

| Part | Value |
|:-----|:------|
| `portal` | `private` (records you can read, needs a token) or `public` (records of public projects, read-only, no token) |
| `app` | `stem`, `modules`, `personal_attributes`, `resources`, `taxonomies`, `dissemination` or `users` |
| `resource` | the lower-case model name, for example `session`, `procedure`, `specimenset`, `experimentalinterface` or `anatomicalregion` |
| `id` | the UUID of one record |

Examples:

```
https://www.brainstem.org/api/private/stem/session/
https://www.brainstem.org/api/private/stem/session/<id>/
https://www.brainstem.org/api/private/modules/procedure/
https://www.brainstem.org/api/public/stem/project/
```

`taxonomies/brainregion` is a deprecated alias of `taxonomies/anatomicalregion`; use the new name.

## Available endpoints

Every resource has its own page with its fields, write rules, permissions and examples. The pages are generated from the server code, so they match the current release.

### Core records
{: .no_toc}
- **[STEM](/api/stem/)**: projects, subjects, sessions, specimen sets and specimens, cohorts, collections, breedings, epochs and the [extra fields](#extra-fields) a project defines.
- **[Modules](/api/modules/)**: procedures, procedure episodes and logs, specimen procedures and logs, experimental interfaces, material usages, data acquisition, manipulations, behaviors, equipment, consumable stock, and the templates for each of them.
- **[Personal attributes](/api/personal_attributes/)**: setups, inventories, behavioral assays, data storage, licenses and protocols.

### Shared catalog, taxonomies and dissemination
{: .no_toc}
- **[Resources](/api/resources/)**: consumables, hardware devices and suppliers.
- **[Taxonomies](/api/taxonomies/)**: species, strains, anatomical regions and atlas references, coordinate transforms, behavioral categories and paradigms, setup types and regulatory authorities.
- **[Dissemination](/api/dissemination/)**: publications and journals.

### Collaboration
{: .no_toc}
- **[Users](/api/users/)**: users, groups and laboratories.

### Supporting endpoints
{: .no_toc}
- **[Templates](/api/templates/)**: the templates that prefill procedures, episodes, interfaces, material rows, data acquisitions and manipulations.
- **[Approvals](/api/approvals/)**: the approval requests behind submissions to the shared catalogs and taxonomies.
- **[Invitations and requests](/api/invitations/)**: membership invitations to projects, groups and personal attributes, join requests and pending invitations.
- **[Link tables](/api/links/)**: the many-to-many rows with fields of their own, such as cohort subjects and the interfaces of a data acquisition.

### Technical reference
{: .no_toc}
- **[Schemas](/api/schemas/)**: the type-specific JSON payloads (`type` + `details`, coordinate systems) and their versions.
- **[Relationships](/api/relationships/)**: how resources connect, as the queries that follow each link.
- **[Batch import](/api/batch-import/)**: many records from the rows of a table, with validation before anything is written.
- **[Exports](/api/export/)**: a project or a session as one versioned JSON document.
- **[Public schemas](/api/public-schemas/)**: the permanent URLs of every schema version.
- **[Agent reference](/api/reference/)**: the server's own machine-readable description of its API.
- **[MCP server](/api/mcp/)**: access to the data model and your records for AI applications such as Claude, ChatGPT and Cursor.

## Public vs private portals

### Private portal
{: .no_toc}
- **Access**: a Personal Access Token, or your browser session in the [Web API tool](/tools/web-api-tool/).
- **Content**: records of the projects you are a member of and the lab resources shared with your groups.
- **Operations**: read, create, change and delete, according to your role on each record and the token's [access level](#access-levels).

### Public portal
{: .no_toc}
- **Access**: open, no token.
- **Content**: records of projects that their owners made public, and lab resources made public individually.
- **Operations**: read only. An empty public result says nothing about private data.

```
https://www.brainstem.org/api/public/stem/session/
```

## HTTP methods

- **GET**: retrieve a list or one record.
- **POST**: create a record.
- **PATCH**: change the fields you send (recommended for updates).
- **PUT**: update a record with the complete record. Fields you leave out are kept, not cleared, so PATCH does the same with less to send.
- **DELETE**: delete a record.

## Responses

A list response is an object with the plural response key of the resource and a `meta` object:

```json
{
    "sessions": [ ... ],
    "meta": {"page": 1, "per_page": 100, "total_results": 231, "total_pages": 3}
}
```

A detail, create or update response uses the singular key: `{"session": {...}}`. The keys are listed on each resource page and do not always match the resource name (`data_acquisition`, `consumable_stock`, `anatomical_region`).

Relations are returned as ids. Dates are ISO 8601 strings. Type-specific details are JSON objects validated against the [schema](/api/schemas/) of the selected type.

Records carry `created_at` and `updated_at`, set by the server; the field table of each resource page lists them. `user` is the id of the account that created a record. It is read-only and returned on the private portal only: public responses leave it out and cannot be filtered or sorted on it.

## Query parameters

With curl, pass `-g` (`--globoff`), because curl otherwise reads `{}` and `[]` in a URL as its own globbing syntax, and quote the URL so the shell leaves `&`, `[]` and `{}` alone. The Python and MATLAB tools build these parameters for you.

```bash
curl -g -H "Authorization: Bearer $BRAINSTEM_API_TOKEN" \
     "https://www.brainstem.org/api/private/stem/session/?filter{name.icontains}=rat&sort[]=-date_time&per_page=20"
```

### Filtering
{: .no_toc}

```
/?filter{<field>}=<value>
/?filter{<field>.<operator>}=<value>
/?filter{<field>.<related field>}=<value>      (nestable relations only)
```

Operators: `in`, `any`, `all`, `icontains`, `contains`, `startswith`, `istartswith`, `endswith`, `iendswith`, `iexact`, `eq`, `gt`, `gte`, `lt`, `lte`, `range`, `isnull`, `year`, `month`, `day`, `week_day`. No operator means exact match. Repeat the parameter for `in`:

```
/?filter{type.in}=ExtracellularEphys&filter{type.in}=TwoPhotonMicroscopy
```

A filter can follow a relation into the related record only when that relation is **nestable**, that is, when the server lets a query step through it into the related record's fields (marked "nestable" in the field table of each resource page). Any other relation can only be the last segment and is compared with ids:

| Query | Works? |
|---|---|
| `procedure/?filter{subject}=<subject-id>` | yes, `subject` is the last segment |
| `procedure/?filter{target_regions.acronym}=CA1` | yes, `target_regions` is nestable |
| `session/?filter{subjects.species}=<species-id>` | yes, `subjects` is nestable |
| `procedure/?filter{equipment.name}=Rig` | no, `equipment` is not nestable; look the equipment up first and filter with `filter{equipment.in}=<ids>` |

Tags are filtered by name: `filter{tags.name}=control` (also `.in` and `.icontains`); records return tags as names. Type-specific `details` cannot be filtered on the server: fetch the candidate records and compare the values yourself, respecting units. Extra fields are the exception; see [Extra fields](#extra-fields).

### Sorting
{: .no_toc}

```
/?sort[]=name
/?sort[]=-date_time
/?sort[]=-date_time&sort[]=name
```

### Including related records
{: .no_toc}

```
/?include[]=projects.*
/?include[]=dataacquisition.*&include[]=subjects.*
```

Included records are returned next to the main list, under their own plural key ("sideloaded"), not nested inside each record. Only nestable relations can be included; on any other relation `include[]` is ignored and you get ids only. Only records you can read are included, and the relation's id list in that response then shows only those (see the warning under [Writing records](#writing-records)).

`exclude[]=<field>` drops a field from the response. To sideload only some fields of the related records, name them and exclude the rest:

```
/?include[]=projects.id&include[]=projects.name&exclude[]=projects.*
```

This returns the id and name of each project, where `include[]=projects.*` returns every field of every project. Prefer it for lists: whole related records make a page many times larger.

Each record also carries a `links` block with the relative paths of its relation endpoints. It is not a field, so `exclude[]=links` answers `400`; add `exclude_links` to the query to leave it out.

### Pagination
{: .no_toc}

Lists are paged with `page` and `per_page`:

- **Default page size**: 100 records
- **Maximum page size**: 500 (larger values are reduced; `meta.per_page` reports the size used)
- `limit` and `offset` are accepted as aliases when `offset` is a multiple of `limit`; other offsets return `400`
- `exclude_count=1` skips the total count for faster responses

```
/?per_page=50&page=3
/?limit=50&offset=100      # the same page
```

Follow `page` up to `meta.total_pages`, or use `load_all` in the Python and MATLAB tools.

### Planned records
{: .no_toc}

Procedures, specimen procedures, sessions and breedings carry a `status` of `planned`, `performed` or `cancelled`. Lists return what happened: they leave out planned and cancelled sessions, procedures, specimen procedures and breedings, planned procedure episodes, the data acquisitions, manipulations, behaviors and epochs of a planned session, and the materials of a planned record.

- Add `include_planned=true`, or filter on the status yourself (`filter{status}=planned`, or `filter{session.status}=planned` for what belongs to a session), to get them. Materials carry `parent_status`.
- Subjects, specimen sets and specimens are always listed, with their `status`.
- A record fetched by id is returned whatever its status.
- A record created without `status` is recorded as performed.
- The public portal never returns planned records.

### Combining parameters
{: .no_toc}

```
/?filter{projects}=<project-id>&sort[]=-date_time&include[]=subjects.*&per_page=200
```

## Extra fields

A project can define [extra fields](/webinterface/extra-fields/): named values with a type, such as a number of trials or a spike-sorting status, that its records carry beside the built-in fields. Sessions, subjects and specimen sets take the extra fields of their projects, and a project its own. Behaviors, data acquisitions, procedures, specimens and specimen procedures take those of the projects of their session, subject or specimen set, and experimental interfaces those of the subject or specimen set they are placed on. Consumable stocks take the extra fields of their inventory and equipment those of its setup. Each of these resources returns four fields for them:

| Field | Holds |
|---|---|
| `extra_fields` | The values of the record's extra fields as `{name: value}`, for example `{"nTrials": 240, "criterionReached": true}`. |
| `extra_field_units` | Read-only. The units of those values, by the same names, for example `{"waterReward": "µL"}`. A value is a bare number; a name without an entry has no unit. |
| `extra_field_ids` | Read-only. The ids of the extra fields behind the record's values that you may open. `include[]=extra_field_ids.*` adds them to the response, with their label, type, unit, description and options. |
| `free_form_fields` | Keys and values that have no definition, as one JSON object. |

The definitions are records of the [`extrafield`](/api/stem/extrafield/) resource. List the ones a project uses before you read or write values:

```
/api/private/stem/extrafield/?filter{projects}=<project-id>
```

### Names
{: .no_toc}

A name in `extra_fields` is the `key` of the definition. Where you can read two definitions with the same key, one per project, the bare key names the BrainSTEM standard field, else the oldest one, and the other is named `<key>__<first eight characters of its id>`, for example `trialCount__3f9a2c1b`. A name means the same definition in every record you read.

### Filtering on extra fields
{: .no_toc}

```
/?filter{extra_fields.nTrials.gt}=100
/?filter{extra_fields.criterionReached}=true
/?filter{extra_fields.priority.in}=High
/?filter{extra_fields.nTrials.isnull}=true        (records without a value)
/?filter{free_form_fields.sorter}=Kilosort4
```

- The value is compared as the type of the extra field: numbers and dates take `eq`, `gt`, `gte`, `lt`, `lte`, `range` and `in`; yes/no takes `true` or `false`; text and choices take the text operators.
- A comparison matches only records that hold a value for the field.
- A name that is not an extra field you can read is refused.
- A free-form key is compared as text, or as a number or a date when the operator is a comparison and the value reads as one.

### Writing extra fields
{: .no_toc}

- **`extra_fields` is merged.** A name you do not send keeps its value, and `null` takes the value away. A name that is no extra field of the record is refused, and the answer lists the names that are.
- **Values are checked against the definition.** `value_type` is `number`, `integer`, `text`, `boolean`, `choice` or `date`. Text that reads as the type is converted (`"12"` is stored as `12`, `"true"` as `true`). A number must lie within the definition's `minimum` and `maximum` where it has them, a choice is one of its `options`, and a date is text in the form `YYYY-MM-DD`.
- **An extra field with `record_types`** applies only to records of those types, for example only to extracellular recordings.
- **`free_form_fields` is replaced as a whole.** Its keys start with a letter and contain only letters, digits and underscores; values are strings, numbers or booleans. On a record with a type, a new key must not repeat a field the type already has in `details`. A specimen set takes a list of `{"key": ..., "value": ...}` rows.
- **Defining an extra field** is a `POST` to [`extrafield`](/api/stem/extrafield/) with `key`, `label`, `description`, `value_type`, `category`, `record_kind` and the `projects` (or `inventories` or `setups`) whose records get it. To use a BrainSTEM standard field, send `key`, `record_kind`, `projects` and `is_standard: true`: label, type, unit, limits, options and types then come from the standard, and only `projects` can be changed later. The key of a standard field cannot be defined as a project's own extra field for the kinds of record the standard covers.

{: .important }
> `extra_fields` used to be a free JSON object on projects, subjects and sessions (`extra_content_json` on specimen sets). Those keys and values are now in `free_form_fields`, and `extra_fields` holds only the values of defined extra fields. A script that sends free keys in `extra_fields` gets `400` with the names the record accepts; send them in `free_form_fields`, or define the extra field first.

## Writing records

- Create with **POST**, update with **PATCH** (send only the fields you change).
- Required fields are listed on each resource page. The server validates with the same rules as the web forms and answers `400` with `{"field": ["message"]}`.
- **Lists replace**: sending `projects`, `subjects`, `equipment`, `target_regions` or `tags` replaces the whole list. Read the record first, change the list, send the full list.
- **JSON payloads replace**: `details`, the coordinate payloads and `free_form_fields` are replaced as a whole. Read, merge, send the full object. `extra_fields` is the exception: it is merged (see [Extra fields](#extra-fields)).
- **Type and payload go together**: `type` picks a schema type and the payload must match it. The resource page names the payload field to send (for example `details` on procedures, `details_json` on material usages). The server sets every `*_schema_version` field itself; do not send one.
- Some records need **form-only inputs** that are not returned in responses, for example `source` on a material usage (inventory, catalog or manual). They are listed under "Form-only inputs" on the resource page.
- Writes to shared taxonomies and catalog resources by users without approval rights create an **approval request** instead of the record.
- Deleting a record that other records still reference returns `400` ("still referenced by ...").
- Changing or deleting a project or lab resource itself, making it public and changing who has access need a token with **Full access** as well as the role; other records are changed and deleted with **Read and write** (see [Access levels](#access-levels)).
- To create many records from a table, use the [batch import](/api/batch-import/) instead of one request per record.

{: .warning }
> A list read with `include[]` holds only the linked records you can read. Sending that list back replaces the stored one, so the links to records you cannot see are removed. Read the record without `include[]` before you change one of its lists.

{: .warning }
> `PUT .../materials/` replaces the whole material collection: every row missing from `items` is deleted, and a request without `items` deletes them all. When you send `stages`, stages missing from them are deleted too. Read the collection with `GET` first, change it, and send it back with its `expected_parent_updated_at`; the server answers `409` if the record changed in between. After a `409`, read the record again without `include[]`, check what changed and decide anew; do not resend the same request.

## Other endpoints

| Endpoint | Purpose |
|---|---|
| `GET /api/private/recent-activity/` | What changed lately in records you can read. Parameters `limit` (max 200), `actor_filter`, `action_filter`, `model_type`, `search`, `date_from`, `date_to`, `ownership`, `active_projects_only`. |
| `GET /api/private/import/lookup/`, `POST /api/private/import/validate/`, `POST /api/private/import/run/` | Creating many records from the rows of a table; see [Batch import](/api/batch-import/). |
| `GET/POST .../stem/project/<id>/export/`, `.../stem/session/<id>/export/` | Project and session exports; see [Exports](/api/export/). |
| `POST .../<resource>/<id>/set_visibility/` (projects, setups, inventories, behavioral assays, data storages, licenses and protocols) | Make a record public or private with `{"is_public": true}` or `false`; needs **Full access** (see [Access levels](#access-levels)). |
| `GET .../taxonomies/anatomicalregion/<id>/descendants/` | The regions below a region in its atlas. |
| `GET/PUT .../procedure/<id>/materials/` (also specimen procedures and interfaces) | Read or replace the ordered material usage rows of a record. |
| `POST /api/auth/device/`, `POST /api/auth/device/token/`, `GET /api/auth/token/info/` | Device authorization flow and token information. |
| `GET /reference/`, `GET /schemas/` | The [agent reference](/api/reference/) and the [public schemas](/api/public-schemas/); no token needed. |
| `POST /mcp/` | The [MCP server](/api/mcp/). |

## Error handling

| Status | Meaning | What to do |
|---|---|---|
| `200` / `201` / `204` | success / created / deleted | |
| `400` `{"field": [...]}` | validation failed | fix the named fields |
| `400` `["Invalid nested filter field: x"]` | a filter followed a relation that is not nestable | filter by ids instead |
| `400` `{"detail": "\"x\" is not a valid field name ..."}` | `include[]` or `exclude[]` names a field the resource does not have (`links` is none) | check the field name |
| `401` | token missing, invalid, expired or revoked | sign in again or create a new token |
| `403` | no permission for this record or action, or the token's [access level](#access-levels) does not cover it | the message says which: ask a project manager for the role you need, or use a token with the access level the request needs |
| `404` | no such record, or not visible to you | the record may exist in a project you cannot read |
| `409` on a write | conflict, or the material list changed since you read it | read the record again, check what changed, then decide; do not resend unchanged |
| `409` on an export job | the job is not ready | wait, then ask again |
| `429` | rate limited | wait and retry; do not loop |

## Rate limits

| Scope | Limit |
|---|---|
| Anonymous requests (public portal) | 60 per minute per IP |
| [Agent reference](/api/reference/) (`/reference/`) and [public schemas](/api/public-schemas/) (`/schemas/`) | 600 per minute per IP, each |
| Authenticated requests | 300 per minute per user |
| Device flow | 10 session starts and 30 polls per minute |
| Exports (direct and background jobs together) | 30 per hour per user |
| [Batch import](/api/batch-import/) | 120 requests per minute and 300 started rows per minute, per user |
| MCP messages | 300 per minute |

Requests over the limit receive `429` with a `Retry-After` header.
