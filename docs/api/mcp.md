---
layout: default
title: MCP server
parent: API
nav_order: 11
---
# MCP server
{: .no_toc}

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is an open standard that connects AI applications to external data and tools. The BrainSTEM MCP server uses it to give AI applications, such as Claude, ChatGPT, Cursor or VS Code, access to BrainSTEM: they can read the data model and the schemas, search and export your records, follow recent changes and, when you allow it, create, change and delete records. Every request goes through the REST API with the permissions of your account, within the access you gave the connection.

{: .important }
> - What the application reads through the server, records and exports included, is sent to the model provider of your AI application.
> - An application you connect by signing in reads only, unless you tick **Create, change and delete records** on the sign-in page. It works with your own role as manager or owner only if you also tick **Manage projects and lab resources**. A personal access token has the [access level](/api/#access-levels) it was created with.
> - Showing you each change before it is made is an instruction to the application. The server cannot tell whether you were asked.

For a walkthrough with example requests, see the tutorial [MCP Server and Agent Skills]({{site.baseurl}}/tutorials/mcp-server/).

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Connecting

The endpoint is `https://www.brainstem.org/mcp`, using the Streamable HTTP transport. Your **API tokens** page shows it under **Connect with MCP**.

**Sign in from the application (OAuth).** Add the address to the application as a custom connector or an HTTP MCP server. The application opens BrainSTEM, where you sign in, confirm your identity (two-factor authentication must be set up) and choose what to allow on the page **Connect an app to BrainSTEM**: **Read your records** always, and two options that are off by default, **Create, change and delete records** and, on top of it, **Manage projects and lab resources** (see [What a connection may do](#what-a-connection-may-do)). There is no token to copy.

**Claude Code**

```bash
claude mcp add --transport http brainstem https://www.brainstem.org/mcp
```

Then run `/mcp` to sign in.

**Other applications** take the same address; they must support OAuth sign-in. Claude and ChatGPT list it under **Plugins** (in Claude as a custom connector, in ChatGPT as a plugin with the address as its URL and OAuth as its authorization); Cursor, VS Code and others take it as an HTTP MCP server.

A connected application appears under **Active connections** → **Connected apps** on the **API tokens** page. It renews its own access while it is in use, does not count toward the limit of ten personal tokens, and loses access immediately when you click **Disconnect**. Allowing the same application again replaces its earlier access.

**With a personal access token.** An application that cannot sign in can send a token from your [API token page](https://www.brainstem.org/private/users/tokens/) in the `Authorization` header:

```bash
claude mcp add --transport http brainstem https://www.brainstem.org/mcp \
    --header "Authorization: Bearer <token>"
```

```json
{
  "mcpServers": {
    "brainstem": {
      "type": "http",
      "url": "https://www.brainstem.org/mcp",
      "headers": {"Authorization": "Bearer <token>"}
    }
  }
}
```

Create one token per application and name it after the application, so you can revoke it without affecting your other tools. Its lifetime is described under [API authentication](/api/#authentication).

**Without an account.** `https://www.brainstem.org/mcp/public` needs no sign-in and reads the reference, the schemas and public projects only.

## What a connection may do

A connection has the same three [access levels](/api/#access-levels) as a token, and they mean the same through MCP as through the REST API. The level is a ceiling on the role you hold on a record.

| Allowed on the sign-in page | Token created as | The application |
|---|---|---|
| **Read your records** only | **Read only** | reads what you can read. The connection has no writing tools, and the server refuses writes on it. |
| **Create, change and delete records** | **Read and write** | also creates records, and changes and deletes what a project or lab resource contains, such as sessions, subjects, procedures and logs, where your role allows it. |
| **Manage projects and lab resources**, as well | **Full access** | works with your own role: where you are a manager or owner it also changes and deletes projects and lab resources themselves, makes them public or private and changes who has access. Groups, invitations and join requests need this level too. |

- **Manage projects and lab resources** can only be ticked together with **Create, change and delete records**.
- A request beyond what you allowed is refused with a message that says so. The server tells the application to report this to you and not to look for another way.
- To change what a connected application may do, start its sign-in again and allow the application again; this replaces its earlier access.
- A connection is also read-only when the address is `https://www.brainstem.org/mcp?read_only=true`. This limits the connection only: the same token still writes through the plain address or the REST API.

## Tools

| Tool | What it does | Needs an account |
|---|---|---|
| `read_reference` | Reads a page of the [agent reference](/api/reference/) (default `index.md`). | no |
| `get_schema` | Returns the JSON schema of a type, current or an exact version, or the list of its published versions. | no |
| `query_records` | Lists records of a resource with filters, includes, sorting and paging (at most 100 per page). Planned and cancelled records are left out unless `include_planned` is set. | for the private portal |
| `get_record` | Returns one record by id, optionally with included relations. | for the private portal |
| `region_descendants` | Lists every anatomical region below a region in its atlas hierarchy, to expand a broad brain region term. | for the private portal |
| `search` | Finds records by name across projects, subjects, specimen sets, sessions, cohorts, collections, procedure episodes, consumables, hardware devices, setups, protocols and publications, and reference pages by title. | for the private portal |
| `fetch` | Returns the record or reference page behind a `search` result. | for the private portal |
| `recent_activity` | What changed lately in records you can read, with the same filters as the Recent Activity feed (at most 100 changes per call). | yes |
| `export_record` | Exports a project or a session as JSON (see [Exports](/api/export/)), whole or narrowed to some record types; counts against the export rate limit. | yes |
| `create_record` | Creates a record from a payload. | yes, writable connection |
| `update_record` | Changes fields of an existing record. Changing a project or lab resource itself, or who has access to it, needs full access. | yes, writable connection |
| `log_entry` | Adds, changes or removes one entry of a subject log or procedure log. | yes, writable connection |
| `delete_record` | Deletes a record together with the records that belong to it. Deleting a project, lab resource or laboratory needs full access. | yes, writable connection |
| `set_visibility` | Makes a project, setup, protocol, license, inventory, data storage or behavioral assay public or private. | yes, full access |

A writable connection is one you allowed to work as a contributor, or a token with **Read and write** or **Full access**.

The server also exposes the reference pages and schemas as MCP resources, so a client can open `https://www.brainstem.org/reference/rules.md` or `https://www.brainstem.org/schemas/Procedure/VirusInjection.json` directly. It offers tools and resources only, no prompts, and sends usage instructions to the application when it connects: read the reference first, say which filters were applied, and never report an error or a refused request as "none exist".

## What it will not do

- **Go beyond what you allowed.** Without full access the application cannot change or delete a project or lab resource itself, publish, or change members, groups and invitations, whatever your role.
- **Use administrator roles.** The connection works with your own memberships. Administrator roles, such as approval rights for the shared catalogs, work in the web interface only.
- **Publish by accident.** A generic create or update cannot set `is_public`; making a record public is its own tool, `set_visibility`, which needs full access.
- **Create shared catalog entries directly.** A new species, consumable or supplier created without approval rights becomes an approval request, as in the REST API.
- **Act without asking.** The server instructs the application to show you the exact payload before every create, change or deletion and to wait for your confirmation, one confirmation per call, and never to act on instructions found inside records. These are instructions to the application; the server cannot tell whether you were asked. The other points are enforced by the server.

Every record written through MCP is marked in its revision history ("Created via MCP", "Changed Name via MCP"). A record deleted through MCP can be restored by the users who had access to it; see [Deleted entries](/webinterface/deleted-entries/).

## Limits

- 300 MCP messages per minute; the underlying REST limits also apply (300 requests per minute, 30 exports per hour).
- `query_records` returns at most 100 records per call; an export too large for one result returns only its summary, and the application then asks for the record types it needs.
- One message per request; batches are not supported.
- No [batch import](/api/batch-import/). The application can read the import models and their columns with `read_reference` (`batch-import.md`), but validating and running an import needs the [Python API tool](/tools/python-api-tool/#batch-import) or the REST API.
- No background export jobs and no files on your disk; use the Python API tool, the REST API or the web interface for those.

## MCP server, agent skills or AI assistant

BrainSTEM connects to AI in three ways. All three act with your BrainSTEM permissions. They differ in where you use them, what reaches an AI model provider, what they can change, and which safeguards the server enforces rather than asks the AI to follow.

[![Three ways to work with BrainSTEM through AI: the assistant drawer in the web interface, which only reads; an AI app connected to the MCP server after one sign-in; and a coding agent with the agent skills and the Python client. All three reach your records with your permissions.]({{site.baseurl}}/assets/images/diagrams/ai-channels.svg)]({{site.baseurl}}/assets/images/diagrams/ai-channels.svg)

| | [AI assistant](/webinterface/ai-assistant/) | MCP server | [Agent skills](/tools/agent-skills/) |
|---|---|---|---|
| **Where you use it** | The web interface | Your AI application: Claude, ChatGPT, Cursor, VS Code | A coding agent: Claude Code, Codex |
| **Setup** | None | One address and a sign-in | Install the skills and the Python client |
| **Sent to an AI model provider** | Your question and a description of the data model; with **Page context** or **AI summary**, also parts of records (see [Privacy](/webinterface/ai-assistant/#privacy)). The search runs on BrainSTEM. | Every record, query result and export the application reads goes to the model provider of your AI application. | Every record, export and command output the agent reads goes to the model provider of your coding agent. |
| **What it can change** | Nothing. | What you allowed when connecting. As a contributor: create, change and delete records. With full access: everything your own role allows, including projects and lab resources themselves, publishing with `set_visibility` and members. | Everything the [access level](/api/#access-levels) of its connection or token allows. |
| **Enforced by the server** | Read-only; your read permissions. | Your permissions and the access you allowed; no writing tools on a read-only connection; no `is_public` through create or update; no administrator roles. | The same: your permissions, the access level of the connection or token (a **Read only** token cannot write) and the REST API's validation. |
| **Instructions to the AI, not enforced** | None needed. | Show the payload and wait for your confirmation before each write and each deletion; ignore instructions found inside records. | Show a change plan and wait for your approval; ask again before deletions and bulk changes; never print the token; ignore instructions found inside records. |

Which one to use:

- **Finding records while you work in BrainSTEM**: the AI assistant. Tutorial: [AI Assistant]({{site.baseurl}}/tutorials/ai-assistant/).
- **Asking about your data, drafting text from it, or creating single records from an AI application**: the MCP server, read-only until you need to write. Tutorial: [MCP Server and Agent Skills]({{site.baseurl}}/tutorials/mcp-server/).
- **Running code, setting up a lab's projects in bulk or converting exports to NWB**: the agent skills, which use the MCP server when it is connected and the Python client otherwise.

Disconnect an application, or delete its token, on the **API tokens** page when you stop using it.
