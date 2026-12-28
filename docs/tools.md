---
layout: default
title: Tools
nav_order: 6
has_children: true
has_toc: false
---
# Tools
{: .no_toc}

BrainSTEM comes with tools for reaching your data from the environments researchers already work in: Python and MATLAB clients, a command line, a browser-based API explorer, agent skills and an MCP server for AI assistants, a converter that writes Neurodata Without Borders (NWB) files from BrainSTEM exports, and an integration with CellExplorer for extracellular electrophysiology.

## Available tools

| Tool | What it is for | Page |
|---|---|---|
| **Python API tool** (`brainstem_python_api_tools`) | Load, create, change and delete records, export projects and sessions, read the agent reference. Includes the `brainstem` command line. | [Python API tool](/tools/python-api-tool/) |
| **MATLAB API tool** (`brainstem_matlab_api_tools`) | The same operations from MATLAB, with convenience loaders that return structs. | [MATLAB API tool](/tools/matlab-api-tool/) |
| **Web API tool** | Browse any endpoint in your browser with your existing login; no code needed. | [Web API tool](/tools/web-api-tool/) |
| **Agent skills** (`brainstem-agent-skills`) | Let Claude Code, Codex and other agents search, create, update, set up and export BrainSTEM data from plain-language requests, with every write shown for approval. | [Agent skills](/tools/agent-skills/) |
| **MCP server** | Give AI applications such as Claude, ChatGPT and Cursor access to the data model and your records, with one address and a sign-in. | [MCP server](/api/mcp/) |
| **brainstem-nwb** | Convert a project or session export to NWB files, one per session and subject, with a manifest and a validation report. | [brainstem-nwb](/tools/brainstem-nwb/) |
| **ndx-brainstem** | The NWB extension that stores the complete BrainSTEM records inside an NWB file. | [ndx-brainstem](/tools/ndx-brainstem/) |
| **CellExplorer** | Exchange session metadata between BrainSTEM and CellExplorer's session files from MATLAB: sessions, recording details, electrode groups, channel tags and epochs, with every change shown for review. | [CellExplorer](/tools/cellexplorer/) |

## Which tool should I use?

- **You analyse in Python, or want a command line for scripts**: the Python API tool.
- **You analyse in MATLAB**: the MATLAB API tool.
- **You want to look at what an endpoint returns, or try a query, without writing code**: the Web API tool.
- **Another language, or a pipeline that sends plain HTTP requests**: the [REST API](/api/) directly with a token.
- **You want an AI application to answer questions about your records, draft text from them or create single records**: the MCP server, read-only until you allow it to write.
- **You want a coding agent to run code against BrainSTEM, set up projects in bulk or convert exports**: the agent skills. See [MCP server](/api/mcp/#mcp-server-agent-skills-or-ai-assistant) for what each AI channel can see and change, and the [MCP Server and Agent Skills](/tutorials/mcp-server/) tutorial for both in use.
- **You need NWB files for analysis or a DANDI upload**: brainstem-nwb, with ndx-brainstem to keep the complete records.
- **You process extracellular recordings with CellExplorer or NeuroScope2**: the CellExplorer integration, which keeps the session file and the BrainSTEM session the same. It needs the MATLAB API tool.

## Shared conventions

All tools follow the same conventions, so what you learn in one carries over:

- **Environment variables**: `BRAINSTEM_API_TOKEN` holds your Personal Access Token and `BRAINSTEM_API_URL` the server (default `https://www.brainstem.org`). Set them once; no tool needs the token on its command line.
- **Authentication**: a browser-based device sign-in that always enforces two-factor authentication, or a token created on your [token page](https://www.brainstem.org/private/users/tokens/), with the [access level](/api/#access-levels) the script needs: read only, read and write, or full access. See [API authentication](/api/#authentication).
- **Model names**: bare lower-case resource names such as `session`, `specimenset`, `experimentalinterface` or `anatomicalregion`; the clients add the app prefix themselves.
- **Paging**: 100 records per page by default and at most 500; `load_all` follows every page.
- **Lists replace**: sending a list field replaces the whole list (see the warning below).
- **Updates**: Python `save` with an `id` sends `PATCH`, so only the fields you send change. MATLAB `save` sends `PUT` by default, which expects the complete record; pass `'method', 'patch'` to send only the fields you change.
- **Versions**: the current clients (Python 2.1 or newer, MATLAB 2.1) address every resource of the current data model, including specimens, interfaces and materials, and add exports and anonymous public reads. Python 2.3 adds batch import, `set_visibility` and the `extrafield` model. Older clients still read the classic models but answer "Unknown model" for the new ones.

{: .warning }
> A list loaded with `include` holds only the linked records you can read. Saving that list back removes the links to records you cannot see. Load the record without `include` before you change one of its lists.

All tools use the same [API endpoints](/api/), and the server's own [agent reference](/api/reference/) is the authoritative description of what each endpoint accepts.
