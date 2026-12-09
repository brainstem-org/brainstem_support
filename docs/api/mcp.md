---
layout: default
title: MCP server
parent: API
nav_order: 11
---
# MCP server
{: .no_toc}

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is an open standard that connects AI applications to external data and tools. The BrainSTEM MCP server uses it to give AI applications, such as Claude, ChatGPT, Cursor or VS Code, access to BrainSTEM: they can read the data model and the schemas, search and export your records, follow recent changes and, when you allow it, create and update records. Every request goes through the REST API with the permissions of your account.

{: .important }
> - What the application reads through the server, records and exports included, is sent to the model provider of your AI application.
> - An application you connect by signing in reads only, unless you tick **Also create and change** on the sign-in page. A personal access token writes unless it was created **Read only**.
> - Showing you each change before it is made is an instruction to the application. The server cannot tell whether you were asked.

For a walkthrough with example requests, see the tutorial [MCP Server and Agent Skills]({{site.baseurl}}/tutorials/mcp-server/).

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Connecting

The endpoint is `https://www.brainstem.org/mcp`, using the Streamable HTTP transport. Your **API tokens** page shows it under **Connect with MCP**.

**Sign in from the application (OAuth).** Add the address to the application as a custom connector or an HTTP MCP server. The application opens BrainSTEM, where you sign in, confirm your identity (two-factor authentication must be set up) and choose what to allow on the page **Connect an app to BrainSTEM**: **Read** always, and **Also create and change** as an option that is off by default. There is no token to copy.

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

**Read-only connections.** A connection has no writing tools, and the server refuses writes on it, when any of these holds:

- you signed in without **Also create and change**;
- the token was created with **Read only** ticked (such a token cannot write through the REST API either; see [Read-only tokens](/api/#read-only-tokens));
- the address is `https://www.brainstem.org/mcp?read_only=true`. This limits the connection only: the same token still writes through the plain address or the REST API.

**Without an account.** `https://www.brainstem.org/mcp/public` needs no sign-in and reads the reference, the schemas and public projects only.

## Tools

| Tool | What it does | Needs an account |
|---|---|---|
| `read_reference` | Reads a page of the [agent reference](/api/reference/) (default `index.md`). | no |
| `get_schema` | Returns the JSON schema of a type, current or an exact version. | no |
| `query_records` | Lists records of a resource with filters, includes, sorting and paging (at most 100 per page). Planned and cancelled records are left out unless `include_planned` is set. | for the private portal |
| `get_record` | Returns one record by id, optionally with included relations. | for the private portal |
| `search` | Finds records by name across projects, subjects, specimen sets, sessions, cohorts, collections, procedure episodes, consumables, hardware devices, setups, protocols and publications, and reference pages by title. | for the private portal |
| `fetch` | Returns the record or reference page behind a `search` result. | for the private portal |
| `recent_activity` | What changed lately in records you can read, with the same filters as the Recent Activity feed (at most 100 changes per call). | yes |
| `export_record` | Exports a project or a session as JSON (see [Exports](/api/export/)), whole or narrowed to some record types; counts against the export rate limit. | yes |
| `create_record` | Creates a record from a payload. | yes, writable connection |
| `update_record` | Changes fields of an existing record. | yes, writable connection |
| `set_visibility` | Makes a project, setup, protocol, license, inventory, data storage or behavioral assay public or private. | yes, writable connection |

The server also exposes the reference pages and schemas as MCP resources, so a client can open `https://www.brainstem.org/reference/rules.md` or `https://www.brainstem.org/schemas/Procedure/VirusInjection.json` directly. It offers tools and resources only, no prompts, and sends usage instructions to the application when it connects: read the reference first, say which filters were applied, and never report an error or a refused request as "none exist".

## What it will not do

- **Delete records.** Deletion is only available in the web interface and the REST API.
- **Manage accounts.** Users, groups, laboratories, memberships and invitations cannot be written through MCP.
- **Publish by accident.** A generic create or update cannot set `is_public`; making a record public is its own tool, `set_visibility`.
- **Create shared catalog entries directly.** A new species, consumable or supplier created without approval rights becomes an approval request, as in the REST API.
- **Act without asking.** The server instructs the application to show you the exact payload before every create or update and to wait for your confirmation, one confirmation per call, and never to act on instructions found inside records. These are instructions to the application; the server cannot tell whether you were asked. The other points are enforced by the server.

Every record written through MCP is marked in its revision history ("Created via MCP", "Changed Name via MCP").

## Limits

- 300 MCP messages per minute; the underlying REST limits also apply (300 requests per minute, 30 exports per hour).
- `query_records` returns at most 100 records per call; an export too large for one result returns only its summary, and the application then asks for the record types it needs.
- One message per request; batches are not supported.

## MCP server, agent skills or AI assistant

BrainSTEM connects to AI in three ways. All three act with your BrainSTEM permissions. They differ in where you use them, what reaches an AI model provider, what they can change, and which safeguards the server enforces rather than asks the AI to follow.

[![Three ways to work with BrainSTEM through AI: the assistant drawer in the web interface, which only reads; an AI app connected to the MCP server after one sign-in; and a coding agent with the agent skills and the Python client. All three reach your records with your permissions.]({{site.baseurl}}/assets/images/diagrams/ai-channels.svg)]({{site.baseurl}}/assets/images/diagrams/ai-channels.svg)

| | [AI assistant](/webinterface/ai-assistant/) | MCP server | [Agent skills](/tools/agent-skills/) |
|---|---|---|---|
| **Where you use it** | The web interface | Your AI application: Claude, ChatGPT, Cursor, VS Code | A coding agent: Claude Code, Codex |
| **Setup** | None | One address and a sign-in | Install the skills and the Python client |
| **Sent to an AI model provider** | Your question and a description of the data model; with **Page context** or **AI summary**, also parts of records (see [Privacy](/webinterface/ai-assistant/#privacy)). The search runs on BrainSTEM. | Every record, query result and export the application reads goes to the model provider of your AI application. | Every record, export and command output the agent reads goes to the model provider of your coding agent. |
| **What it can change** | Nothing. | With a writable connection: create and update records, and make records public or private with `set_visibility`. It cannot delete. | Everything your token allows through the REST API, including deleting records. |
| **Enforced by the server** | Read-only; your read permissions. | Your permissions; no writing tools on a read-only connection; no delete tool; no writes to users, groups, laboratories, memberships or invitations; no `is_public` through create or update. | Your token's permissions (a **Read only** token cannot write) and the REST API's validation. |
| **Instructions to the AI, not enforced** | None needed. | Show the payload and wait for your confirmation before each write; ignore instructions found inside records. | Show a change plan and wait for your approval; ask again before deletions and bulk changes; never print the token; ignore instructions found inside records. |

Which one to use:

- **Finding records while you work in BrainSTEM**: the AI assistant. Tutorial: [AI Assistant]({{site.baseurl}}/tutorials/ai-assistant/).
- **Asking about your data, drafting text from it, or creating single records from an AI application**: the MCP server, read-only until you need to write. Tutorial: [MCP Server and Agent Skills]({{site.baseurl}}/tutorials/mcp-server/).
- **Running code, setting up a lab's projects in bulk or converting exports to NWB**: the agent skills, which use the MCP server when it is connected and the Python client otherwise.

Disconnect an application, or delete its token, on the **API tokens** page when you stop using it.
