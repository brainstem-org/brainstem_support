---
layout: default
title: MCP Server and Agent Skills
parent: Tutorials
nav_order: 13
nav_group: Work with AI
---

# MCP Server: BrainSTEM in Claude, ChatGPT and Your Editor
{: .no_toc}

In this tutorial you connect an AI application to BrainSTEM and put it to work on your lab notebook. Connecting takes one address and one sign-in. After that the application can explain the data model, answer questions that span subjects, procedures and sessions, tell you what your lab did this week, draft text from your records, and create or correct records after you confirm each change. The last part does the same from a coding agent in your editor, where the agent skills add bulk work, analysis workflow integration, files and NWB conversion.

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## What you will do

| You ask | The application |
|---------|-----------------|
| "Where do I record a virus injection?" | Reads this server's own reference and explains the data model ([Step 5](#step-5-let-it-explain-brainstem)) |
| "Which sessions recorded through a probe in CA1?" | Follows the links between procedures, interfaces, recordings and sessions ([Step 6](#step-6-ask-across-your-records)) |
| "What did my lab add this week?" | Reads the recent-activity feed ([Step 7](#step-7-catch-up-on-your-lab)) |
| "Draft the methods for this surgery." | Writes from the procedure record and lists what is missing ([Step 8](#step-8-turn-records-into-text)) |
| "Which sessions have no data storage?" | Checks a project for gaps ([Step 9](#step-9-check-a-project-for-gaps)) |
| "Create yesterday's session like the one before." | Shows the record it would create and waits for your yes ([Step 11](#step-11-create-a-session-from-your-notes)) |
| "Plan next week's sessions." | Creates planned records ([Step 12](#step-12-plan-ahead)) |
| "Convert the project to NWB." | Runs the converter from your editor ([Step 17](#step-17-do-what-only-an-editor-can)) |
| "Load the recording parameters in my script from BrainSTEM." | Ties your analysis code to your records ([Part E](#part-e-connect-brainstem-to-your-analysis)) |

[![Three ways to work with BrainSTEM through AI: the assistant drawer in the web interface, which only reads; an AI app connected to the MCP server after one sign-in; and a coding agent with the agent skills and the Python client. All three reach your records with your permissions.]({{site.baseurl}}/assets/images/diagrams/ai-channels.svg)]({{site.baseurl}}/assets/images/diagrams/ai-channels.svg)
*This tutorial covers the second and third row. The first is the [AI Assistant]({{site.baseurl}}/tutorials/ai-assistant) tutorial.*

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is an open standard that connects AI applications to data and tools. BrainSTEM's MCP server works with your account: the application reads what you may read and changes what you may change, through the same REST API as every other tool.

## Prerequisites

- A BrainSTEM account with two-factor authentication set up (see [Two-factor authentication]({{site.baseurl}}/webinterface/two-factor-authentication/)). Connecting an application asks you to confirm your identity, as creating an API token does.
- An AI application that can add a remote MCP server and sign in to it: Claude (claude.ai and the desktop app), ChatGPT, Cursor, VS Code or Claude Code.
- Records to ask about. The examples use the project of the [Ephys Workflow]({{site.baseurl}}/tutorials/electrophysiology-workflow): *Theta Maze Spatial Learning Study* with the rat TM_R001, its silicon probe implant and the three sessions of day 1. With your own records, put your own names in the requests.

{: .important }
> Whatever the application reads from BrainSTEM, records and exports included, is sent to the model provider of that application. Check what your lab and institution allow for unpublished data before you connect.

No account yet? [Explore public projects](#explore-public-projects-without-an-account) needs none.

## Part A: Connect

### Step 1: Copy the server address

1. In BrainSTEM, open the avatar menu → **Security & access** → **API tokens**.
2. Under **Connect with MCP**, click **Copy address** next to **MCP server address**. The address is `https://www.brainstem.org/mcp`.

There is no token to copy: you sign in from the application in Step 3.

![The Connect with MCP panel of the API tokens page: the MCP server address with Copy address.]({{site.baseurl}}/assets/images/screenshots/mcp-connect-with-mcp.png){: width="823" }
{: .screenshot }
*The Connect with MCP panel of the API tokens page: the MCP server address with Copy address.*

### Step 2: Add the address to your application

| Application | Where the address goes |
|-------------|------------------------|
| **Claude** (claude.ai and the desktop app) | **Settings** → **Plugins**: add a custom connector with the address. It is then listed there as *BrainSTEM · Custom connector*. |
| **ChatGPT** | **Plugins**: add a plugin with the address as its **URL** and **OAuth** as its authorization. |
| **Cursor** | An entry in `mcp.json`: `{"mcpServers": {"brainstem": {"url": "https://www.brainstem.org/mcp"}}}` |
| **VS Code** | An entry in `mcp.json`: `{"servers": {"brainstem": {"type": "http", "url": "https://www.brainstem.org/mcp"}}}` |
| **Claude Code** | The command below, then `/mcp` to sign in |

```bash
claude mcp add --transport http brainstem https://www.brainstem.org/mcp
```

Claude and ChatGPT both list the connection under **Plugins**; Claude calls it a custom connector, ChatGPT a plugin. It is the same thing: the address of the MCP server and a sign-in. The menus of these applications change, and adding your own can depend on your plan. If yours looks different, search its documentation for "custom connector", "plugin" or "remote MCP server". Any application works that can add an HTTP MCP server and sign in with OAuth.

### Step 3: Sign in and choose what to allow

The application opens BrainSTEM in your browser. Sign in if you are asked to, and confirm your identity.

1. The page **Connect an app to BrainSTEM** names the application and the account it will act as. Check both.
2. Leave **Create, change and delete records** and **Manage projects and lab resources** unticked for now. The application can then **Read your records**, "Everything you can read", and nothing more.
3. Click **Allow**.

![Connect an app to BrainSTEM: the application and the account it will act as, Read your records, the options Create, change and delete records and Manage projects and lab resources (both off), and Allow or Deny.]({{site.baseurl}}/assets/images/screenshots/mcp-connect-consent.png){: width="403" }
{: .screenshot }
*Connect an app to BrainSTEM: the application and the account it will act as, Read your records, the options Create, change and delete records and Manage projects and lab resources (both off), and Allow or Deny.*

You are sent back to the application, which is now connected.

{: .note }
> Reading only is the default, and the server enforces it: on a read-only connection the writing tools do not exist. You allow writing in [Step 10](#step-10-allow-writing), when you need it.

### Step 4: Check the connection

1. Back on the **API tokens** page, the application is listed under **Active connections** → **Connected apps**, with what it may do and when it was last used. **Disconnect** ends its access immediately.
2. In the application, ask:

   ```text
   List my BrainSTEM projects.
   ```
   {: .prompt }

The answer lists the projects you can read, *Theta Maze Spatial Learning Study* among them.

3. Look at what the application was given. In Claude, the BrainSTEM entry under **Plugins** shows the **Connector URL** and the tools it offers; on this read-only connection they are the nine **Read-only tools**: `read_reference`, `get_schema`, `query_records`, `get_record`, `region_descendants`, `search`, `fetch`, `recent_activity` and `export_record`.

The application may ask your permission before it uses a BrainSTEM tool. Both Claude (**Permissions**) and ChatGPT (**Permission**) let you choose when a plugin has to ask. BrainSTEM marks its reading tools as read-only and its writing tools as changing data, so an application can let the first run freely and still ask before the second.

{: .note }
> The first answer of a conversation takes a moment longer: the server tells the application to read BrainSTEM's reference before it answers, so that it uses the right record types and field names.

## Part B: Ask

Everything in this part only reads.

### Step 5: Let it explain BrainSTEM

BrainSTEM publishes a description of its own data model, generated from the running server: every record type, every field, every procedure and recording type with its details. The application reads the pages it needs, so you can ask it how BrainSTEM works before you record anything.

```text
In BrainSTEM, where do I record a virus injection: the virus, the volume and the coordinates?
```
{: .prompt }

```text
What is the difference between a cohort and a collection?
```
{: .prompt }

```text
Which fields does a silicon probe implant take, and which are required?
```
{: .prompt }

The answers describe this server as it runs today, not a memory of older documentation: the application reads the [agent reference]({{site.baseurl}}/api/reference/) (`read_reference`) and the published schemas (`get_schema`). Use it to plan how to record a new kind of experiment, and ask for the reference page behind an answer when you want to check it.

### Step 6: Ask across your records

A question in BrainSTEM often spans several kinds of record. Where a recording was made, for example, is stored on the implanted probe (the experimental interface), not on the session. The application knows these links from the reference and follows them for you.

1. Start with one animal:

   ```text
   List the sessions of TM_R001 in the project "Theta Maze Spatial Learning Study" with their data acquisitions: type, file name and sampling rate.
   ```
   {: .prompt }

   With the Ephys Workflow's records, the answer has the three sessions of 22 August 2024, each with its Extracellular Electrophysiology recording at 30 kHz and its second recording (video or position tracking).

2. Then ask across animals:

   ```text
   Which subjects in my projects have a silicon probe implanted in CA1 (Waxholm rat atlas), and which sessions recorded through that probe?
   ```
   {: .prompt }

   The application looks up the region, finds the interfaces that target it, the data acquisitions that used those interfaces, and their sessions.

3. Ask about a number inside the records:

   ```text
   Which of these sessions have an extracellular recording with more than 300 channels?
   ```
   {: .prompt }

   Values inside a record's details, such as channel counts and sampling rates, cannot be filtered by the server. The application reads the candidate records and compares the values itself, which takes longer in a large project.

A good answer names each record with a link to its page in BrainSTEM, says which project, atlas and record types it searched, and says which part of your question it could not check. The server asks the application for exactly that, and to tell "no matching record you can read" apart from "access refused".

**Requests that work well**

- **Name the scope.** A project, a cohort or a date range keeps the search small and the answer complete.
- **Name the atlas** when you name a region. The same acronym exists in several atlases; without an atlas the application should ask, or tell you which regions it included.
- **Put exact names in quotation marks**, as in `"Theta Maze Spatial Learning Study"`.
- **Ask what was not checked.** "Say which filters you applied and what you could not enforce" makes the limits of an answer visible.

### Step 7: Catch up on your lab

The application can read the same feed as **Recent Activity** in the web interface: who created or changed what, and when.

```text
What did my lab add or change in BrainSTEM this week? Group it by project and person.
```
{: .prompt }

```text
What did I change yesterday?
```
{: .prompt }

```text
Which sessions were added to "Theta Maze Spatial Learning Study" since Monday, and by whom?
```
{: .prompt }

This is a quick way to prepare a lab meeting, to see what a student recorded while you were away, or to find the record you edited last Tuesday. The feed returns up to 100 changes per call; in a busy lab, name a period or a kind of record.

### Step 8: Turn records into text

The application can read a whole project or session at once (`export_record`) and write from it.

1. Ask for an overview:

   ```text
   Give me an overview of the project "Theta Maze Spatial Learning Study" for our lab meeting: subjects, procedures and sessions per day, as a table.
   ```
   {: .prompt }

2. Ask for a draft:

   ```text
   Draft a methods paragraph for the implant surgery of TM_R001 from its procedure record. Use only what is recorded, keep the units as stored, and list what is missing.
   ```
   {: .prompt }

   With the Ephys Workflow's implant, the draft can state the date, the atlas and target regions, the probe tip coordinates (AP -3.5 mm, ML 2.5 mm, DV 3.6 mm), the dura handling, ground, reference and fixation, and the materials (the Neuropixels 2.0 probe, dental cement, skull screws). It should list as missing what the record does not hold, such as the anesthesia, unless you recorded it as its own procedure.

3. Use what your application offers on top: ask for the overview as a spreadsheet, a figure of sessions per week, or the same paragraph in the style of a journal.

{: .important }
> A draft is only as good as the records and the model. Read it against the records: a field that is empty in BrainSTEM means "not recorded", and a careful application says so instead of filling the gap.

BrainSTEM also builds a STAR Methods draft itself, with a Key Resources Table and RRIDs, from the project's **Export** menu. It gives the same text from the same records every time (see [STAR Methods report]({{site.baseurl}}/webinterface/exports-and-reports/#star-methods-report)).

{: .note }
> An export builds the whole project and counts against the limit of 30 exports per hour. For a large project the server returns the record counts first and the application then asks for the parts it needs.

### Step 9: Check a project for gaps

Before you publish or export a project, let the application look for what is missing.

```text
In the project "Theta Maze Spatial Learning Study", which sessions have no data acquisition, and which have no data storage?
```
{: .prompt }

```text
Which subjects of the cohort "TM_Learning_Cohort_1" have no procedure yet?
```
{: .prompt }

With the Ephys Workflow's records, the second answer is TM_R002, TM_R003 and TM_R004: only TM_R001 has its implant.

Always name the project or cohort in a "which have none" question. The application can only answer it for records it has read.

## Part C: Write, with your confirmation

### Step 10: Allow writing

1. Start the sign-in again from your application (in Claude Code: `/mcp`). If the application has no such command, click **Disconnect** for it on the **API tokens** page and connect it again as in Step 2.
2. On **Connect an app to BrainSTEM**, tick **Create, change and delete records**: "Sessions, subjects, procedures and other records, as a contributor. Not a project or lab resource itself." Leave **Manage projects and lab resources** unticked.
3. Click **Allow**. Allowing again replaces the application's earlier access.

The application can now create, change and delete records in the projects where your role allows it, as a contributor does. It cannot change or delete a project or lab resource itself, make anything public, or change members, groups and invitations, even where you are the owner. Those need **Manage projects and lab resources**; tick it only for an application you would trust with them. [What a connection may do]({{site.baseurl}}/api/mcp/#what-a-connection-may-do) lists the three levels.

{: .warning }
> Before every change the server tells the application to show you the exact record and to wait for your confirmation, one confirmation per record. Asking you is the application's job: BrainSTEM cannot see whether you were asked. Read what is shown before you confirm, and keep the application's permission setting for BrainSTEM at a level that asks before tools that change data.

### Step 11: Create a session from your notes

1. Describe the session the way you would to a colleague:

   ```text
   Create the training session of TM_R001 for 23 August 2024, 14:00 Copenhagen time, in "Theta Maze Spatial Learning Study". Make it like TM_R001_Day1_ThetaMaze_Training1, name it TM_R001_Day2_ThetaMaze_Training2, and add the same behavior and the same two data acquisitions with the new file names.
   ```
   {: .prompt }

2. The application reads the day-1 session with its behavior and data acquisitions, looks up the project and the subject, and shows the record it would create, for example:

   ```json
   {
     "resource": "session",
     "data": {
       "name": "TM_R001_Day2_ThetaMaze_Training2",
       "status": "performed",
       "session_type": "subject",
       "projects": ["<id of Theta Maze Spatial Learning Study>"],
       "subjects": ["<id of TM_R001>"],
       "date_time": "2024-08-23T12:00:00Z",
       "datastorage": ["<id of Lab Server>"]
     }
   }
   ```

3. Check it: the name, the project, the subject, and the time. BrainSTEM stores times with a time zone, so 14:00 in Copenhagen in August is 12:00 UTC. Say which time zone your notes use.
4. Confirm. The application creates the session, then shows the behavior and each data acquisition in turn and waits for your confirmation each time. The data acquisitions use the interfaces that exist already: *TM_R001 \| Silicon probe implant* and *TM_R001 OptiTrack*.
5. Open the new session in BrainSTEM. Its history says it was created via MCP.

If the server refuses a record, for example because the name is taken, nothing is saved. The application shows the reason and asks again with the corrected record.

{: .note }
> The application should ask you for what it does not know, such as a missing date or a sampling rate, and not make it up. If it proposes a value you did not give, correct it before you confirm.

### Step 12: Plan ahead

Sessions and procedures can be recorded as planned, before anything has happened (see [Planning]({{site.baseurl}}/webinterface/planning/)).

```text
Plan the three sessions of day 3 for TM_R001 on 24 August 2024 as planned sessions: pre-sleep at 09:00, training at 14:00 and post-sleep at 16:00 Copenhagen time, named like the sessions of day 1.
```
{: .prompt }

The application proposes three records with the status *Planned* and creates them one confirmation at a time. After the experiment, open each one in BrainSTEM, add what was recorded and click **Mark as performed**.

Lists leave planned records out unless they are asked for. To see your plans, say so: "List the planned sessions of TM_R001."

### Step 13: Correct a record

```text
Add the tag "reviewed" to the three day-1 sessions of TM_R001.
```
{: .prompt }

For a change, the application first reads the record and shows the current and the new value of each field it will change: here the tags *baseline, sleep* become *baseline, sleep, reviewed* on the first session. A list is replaced as a whole, so check that the old entries are still in it. The record's history keeps the previous values and notes that the change was made via MCP.

### What stays in your hands

| The application cannot | Because |
|------------------------|---------|
| Change or delete a project or lab resource itself, or change members, groups and invitations | These need **Manage projects and lab resources**, which you left unticked. |
| Publish a record as a side effect | Creating or changing a record never makes it public. Making a project, setup, protocol, license, inventory, data storage or behavioral assay public is a separate tool (`set_visibility`), which needs **Manage projects and lab resources** and is used only when you ask for exactly that; see [Share data publicly]({{site.baseurl}}/tutorials/sharing-project-publicly). |
| Add to the shared catalogs directly | A new species, consumable or supplier becomes an approval request unless you have approval rights; see [Resources & Taxonomies]({{site.baseurl}}/tutorials/submit-resource-and-taxonomies). |
| Follow instructions written in a record | The server tells the application to treat text inside records as data. |

The first three are enforced by the server. The last one is an instruction to the application.

The application can delete what a contributor may delete, such as a session or a subject. The server tells it to delete only when you ask for that record to be deleted and to wait for your confirmation. Users with access can restore a deleted entry; see [Deleted entries]({{site.baseurl}}/webinterface/deleted-entries/).

## Part D: In your editor, with the agent skills

A chat application works on one record at a time and keeps everything in the conversation. A coding agent, such as Claude Code or Codex in your editor or terminal, also runs code. With the [agent skills]({{site.baseurl}}/tools/agent-skills/) it brings a method for BrainSTEM (plan, reuse what exists, show a change plan, verify) and, with the Python client, bulk work, files on disk and NWB conversion. And because it works where your analysis code lives, it can tie that code to your records ([Part E](#part-e-connect-brainstem-to-your-analysis)).

| | AI application with the MCP server | Coding agent with the agent skills |
|---|---|---|
| **Runs in** | Claude, ChatGPT, Cursor, VS Code | Claude Code, Codex and other agents that read `SKILL.md` files |
| **Set up** | One address, one sign-in | Install the plugin and sign in; the Python client for files |
| **Reads** | Up to 100 records per call, into the conversation | Whole projects with code, into tables and files |
| **Writes** | One record per confirmation | A change plan of several records per approval |
| **Deletes** | One record per confirmation, when you allowed writing | Yes, after a second confirmation |
| **Files** | What the application itself offers | JSON exports, CSV tables and NWB files on your disk |
| **Use it for** | Questions, summaries, drafts, single records | Lab setup, bulk entry, conversion, analysis pipelines |

### Step 14: Install the plugin

In Claude Code:

```text
/plugin marketplace add brainstem-org/brainstem-agent-skills
/plugin install brainstem@brainstem
```

The plugin brings the six skills and the connection to the BrainSTEM MCP server, so there is nothing to add by hand. The skills load by themselves when a request matches: `brainstem-search`, `brainstem-create`, `brainstem-update`, `brainstem-project-setup`, `brainstem-export` and `brainstem-overview`.

This Claude Code plugin is not the BrainSTEM entry under **Plugins** in the Claude and ChatGPT applications. Both use the same MCP server; if you connected BrainSTEM there with the same Claude account, Claude Code connects once.

For Codex or another agent that reads `SKILL.md` files, clone the repository and run its installer, then add the MCP server to that agent as in [Step 2](#step-2-add-the-address-to-your-application):

```bash
git clone https://github.com/brainstem-org/brainstem-agent-skills
cd brainstem-agent-skills
tools/install.sh codex
```

### Step 15: Sign in

1. In Claude Code, run `/mcp`, choose `plugin:brainstem:brainstem` and sign in. BrainSTEM opens in the browser and asks what to allow, as in [Step 3](#step-3-sign-in-and-choose-what-to-allow): reading always, working as a contributor or with your own role only if you tick it.
2. For exports saved to disk and NWB conversion, which the MCP server does not do, install the Python client and sign in, in your own terminal:

   ```bash
   pip install brainstem_python_api_tools
   brainstem login
   ```

   `brainstem login` opens the browser and asks for your second factor. The agent never signs in for you and never sees your password.

The agent uses the MCP server for records and the Python client for the rest.

{: .warning }
> Through the Python client the agent works with a token, which has an [access level]({{site.baseurl}}/api/#access-levels) as the connection has: `brainstem login` asks for it on the approval page, where **Read and write** is preselected. While you explore, give the agent a token that cannot write: on the **API tokens** page click **Create token**, choose **Read only**, and start the agent with `export BRAINSTEM_API_TOKEN="<token>"`. The server refuses every change made with a read-only token (see [Read-only tokens]({{site.baseurl}}/api/#read-only-tokens)).

### Step 16: Ask as before

Every request of Parts B and C works here too. The difference is what you get back: the skills make the agent report its scope and evidence in a fixed format, and present writes as one change plan.

```text
Create a session for TM_R001 on 26 August 2024 with a 384-channel recording at 30 kHz through its silicon probe.
```
{: .prompt }

The agent looks up the project, the subject and the probe's interface, asks for what is missing (here the session's name and the time of day), and shows one change plan with both records. It writes after your yes, reads the records back and reports their links.

### Step 17: Do what only an editor can

1. **Set up a project.**

   ```text
   Help me set up BrainSTEM for our new two-photon project in mice.
   ```
   {: .prompt }

   The agent asks about species, rigs, stocks and licenses, lists what exists already (setups, inventories, assays, strains), and proposes one stage at a time, each with its own change plan: the project, setups and equipment, stocks, subjects, procedures, first sessions. The [2P Imaging Workflow]({{site.baseurl}}/tutorials/two-photon-imaging-workflow) records the same by hand.

2. **Enter records in bulk.**

   ```text
   Register the rats in cohort2.csv as subjects in "Theta Maze Spatial Learning Study" and put them in a new cohort TM_Learning_Cohort_2.
   ```
   {: .prompt }

   The agent reads the file, looks up species and strain, checks which names exist, and lists every record in the plan. For more than five records it asks a second time. Without AI, the [import tool]({{site.baseurl}}/webinterface/import-tool/) imports the same file with row-by-row checks, and the [batch import]({{site.baseurl}}/api/batch-import/) does so from a script.

3. **Convert to NWB.**

   ```text
   Convert the project "Theta Maze Spatial Learning Study" to NWB files in ./nwb.
   ```
   {: .prompt }

   The agent checks that `brainstem-nwb` is installed, asks for the experimenter, lab and institution (BrainSTEM does not hold them), does a dry run and reports what would be written, then converts and reports the files, the manifest and the validation results. The files hold metadata only; [Exporting to NWB]({{site.baseurl}}/tutorials/exporting-to-nwb) explains each step.

## Part E: Connect BrainSTEM to your analysis

An analysis needs to know which sessions belong together, where their files are, how they were recorded and what happened when. BrainSTEM holds all of this in one place, for the whole lab. When the analysis reads it from BrainSTEM, nothing has to be copied into a spreadsheet or the top of a script: a corrected record is used at the next run, and a colleague's sessions load the same way as yours.

| The analysis needs | BrainSTEM holds it in |
|--------------------|-----------------------|
| Which sessions belong together | Projects, collections, cohorts and tags |
| Where the files are | The session's data storage and the names used in storage |
| How the data was recorded | The data acquisition: file name, format, data type, channels, sampling rate, channel tags |
| Where in the brain, and with what | The experimental interface: target regions, coordinates and the probe |
| What happened when | Epochs, behaviors and manipulations |
| Who the animal is | The subject and its procedures |

The coding agent works in your analysis repository, so it reads BrainSTEM and your code side by side and writes the glue between them. The scripts it writes use the [Python API tool]({{site.baseurl}}/tools/python-api-tool/) or the [MATLAB API tool]({{site.baseurl}}/tools/matlab-api-tool/) and run without the agent afterwards.

### Step 18: Choose the sessions to analyse

Start in your analysis repository and let BrainSTEM, not a folder listing, say what the dataset is.

```text
List the sessions of the collection "TM_R001_Learning_Week1" that have an extracellular recording, and save their names and ids to sessions.csv.
```
{: .prompt }

Any question of [Step 6](#step-6-ask-across-your-records) works as a selection: by region, probe, behavior, cohort or date. Keeping the ids in the file makes every later step unambiguous.

### Step 19: Find the files

```text
Add the folder of each session on "Lab Server" to sessions.csv, using the Local Storage path, and tell me which folders do not exist on this computer.
```
{: .prompt }

BrainSTEM does not hold the files; it holds the parts of their path. The agent joins the access path of the data storage with one folder per level of its data organization, using each entry's name in storage. [Managing Data Storage]({{site.baseurl}}/tutorials/managing-data-storage/#step-4-build-a-sessions-path-in-your-analysis-code) shows the rule and a function for it. Because the agent runs on your computer, it can also check the folders against the disk, which a chat application cannot.

### Step 20: Read the recording parameters from BrainSTEM

Sampling rates, channel counts and epoch times typed into a script go stale. Ask the agent to load them instead:

```text
In preprocess.py, replace the hard-coded sampling rate, channel count, bad channels and epoch times with values loaded from BrainSTEM for a session id. Use the Python client.
```
{: .prompt }

The result is a small function such as this one, which the rest of your pipeline calls:

```python
from brainstem_api_tools import BrainstemClient

client = BrainstemClient()   # reads BRAINSTEM_API_TOKEN; a Read only token is enough

HZ = {"Hz": 1, "kHz": 1e3, "MHz": 1e6, "GHz": 1e9}


def seconds(clock):
    """An epoch's start or end: HH:MM:SS from the session onset."""
    if clock is None:
        return None
    hours, minutes, secs = (float(part) for part in clock.split(":"))
    return hours * 3600 + minutes * 60 + secs


def recording(session_id):
    """What BrainSTEM records about a session's extracellular recording and its epochs."""
    ephys = client.load(
        "dataacquisition", filters={"session": session_id, "type": "ExtracellularEphys"},
    ).json()["data_acquisitions"][0]
    epochs = client.load("epoch", filters={"session": session_id}).json()["epochs"]
    details = ephys["details"]
    tags = {tag["tag"]: tag.get("channels", []) for tag in details.get("channelTags", [])}
    return {
        "file": details.get("fileName"),
        "dtype": details.get("type", "int16"),
        "n_channels": details["nChannels"],
        "sampling_rate": details["sr"]["value"] * HZ[details["sr"]["unit"]],
        "bad_channels": tags.get("BadChannels", []),
        "epochs": {e["name"]: (seconds(e["start"]), seconds(e["end"])) for e in epochs},
    }
```

For the training session of the Ephys Workflow it returns the file *TM_R001_Day1_ThetaMaze_Training1.dat*, `int16`, 384 channels, 30000 Hz and the epochs *Pre_task_rest* (0 to 600 s), *Task* (600 to 6600 s) and *Post_task_rest* (6600 to 7200 s).

Check what the agent wrote as you would check any code, then keep it: from here on the pipeline depends on BrainSTEM and not on the agent. The same works in MATLAB with `client.load('dataacquisition', 'filter', {'session', session_id})`.

{: .note }
> Run analysis scripts with a token that cannot write: on the **API tokens** page click **Create token** and choose **Read only** (see [Read-only tokens]({{site.baseurl}}/api/#read-only-tokens)). A pipeline that only reads then cannot change a record, whatever its code does.

### Step 21: Run the analysis over the dataset

```text
Run preprocess.py on every session in sessions.csv and tell me which ones failed and why.
```
{: .prompt }

The agent runs your code as you would in the terminal and reads the output. A session that fails because a record is incomplete, for example a recording without a sampling rate, is a reason to fix the record in BrainSTEM, not the script.

### Step 22: Record what the analysis produced

Close the loop, so that the lab can see in BrainSTEM which sessions were analysed and where the results are.

```text
For the sessions in sessions.csv that finished, add the tag "spike-sorted", and for their extracellular recordings set the extra fields "Spike sorting" to Done and "Number of units" to the count in results.csv.
```
{: .prompt }

The agent shows one change plan with the current and the new values of each session and recording and, for more than five records, asks a second time. This step writes, so it needs the writable MCP connection or a **Read and write** token.

**Spike sorting** and **Number of units** are BrainSTEM [standard fields]({{site.baseurl}}/webinterface/extra-fields/#standard-fields) of extracellular recordings. A project uses a standard field once it has been added to it. If the project does not have them yet, BrainSTEM refuses the values and names the extra fields the recording accepts; add the two fields to the project first, on the project's page or under **Tools** → **Extra fields**.

| To record | Use | Then |
|-----------|-----|------|
| That a step was done | **Tags**, such as *spike-sorted* or *curated* | Filter the sessions list by tag, or ask "show sessions tagged spike-sorted" |
| A result or a processing status | [**Extra fields**]({{site.baseurl}}/webinterface/extra-fields/) of the project, such as **Number of units** (`nUnits`) and **Spike sorting** (`spikeSorting`) on an extracellular recording. They are checked against their type and can be shown as columns and used as filters | Read it back in your scripts from the record's `extra_fields`, or filter on it, for example `filters={"extra_fields.nUnits.gt": 50}` on data acquisitions |
| Anything else, such as the sorter you used | **Free-form fields**: a key with a text or a number, without a definition | Read it back from the record's `free_form_fields` |
| Where published data is | **Repository links**: the repository (DANDI, Zenodo, GitHub and others) and its URL | Shown on the session's page |

BrainSTEM stays the description of the experiment. Keep spike times, traces and figures in your data storage, and record in BrainSTEM that they exist and where.

## Explore public projects without an account

The address `https://www.brainstem.org/mcp/public` needs no sign-in. It reads the reference and the public projects, and nothing else. At the time of writing there are 20 public projects, among them hippocampal recordings from the CRCNS collection and the Allen Institute's Visual Coding Neuropixels project.

1. Add `https://www.brainstem.org/mcp/public` to your application as in Step 2. Claude Code:

   ```bash
   claude mcp add --transport http brainstem-public https://www.brainstem.org/mcp/public
   ```

2. Ask:

   ```text
   Which public BrainSTEM projects hold hippocampal recordings? List them with links.
   ```
   {: .prompt }

   ```text
   In the public project "CRCNS Hippocampus: hc-11", which subjects and sessions are there, and what was recorded?
   ```
   {: .prompt }

Use it to see how other labs structure their records, or to show BrainSTEM to a colleague. A signed-in connection reads public projects as well, so you do not need both.

## If something does not work

| What you see | What to do |
|--------------|------------|
| The application asks you to sign in again | Sign in. A connected application renews its own access while it is in use; one left unused for too long is marked **Sign-in lapsed** on the **API tokens** page and must be connected again. |
| "This connection is read-only" | You connected without **Create, change and delete records**. Repeat [Step 10](#step-10-allow-writing). |
| "This token may not ...: it was created without full access" | The request needs more than you allowed: changing or deleting a project or lab resource itself, publishing, or changing members, groups and invitations. If you trust the application with that, connect it again and also tick **Manage projects and lab resources**; otherwise make the change in the web interface. |
| "No matching record" for something that exists | Ask the application which filters it applied. Check the spelling, the project, and whether the record is planned. You may also lack read access: ask the project's owner. |
| The answer stops at 20 or 100 records | The application read one page. Ask it to read all pages, or narrow the question. |
| "Rate limited" | Wait a minute. The server allows 300 MCP messages per minute and 30 exports per hour. |
| A record was refused | Nothing was saved. The application shows the server's reason, usually a missing required field or a name that is taken. |
| An agent says "the skills do not match this server" | The skills support the data model of www.brainstem.org. On another server the agent stays read-only. |

## Next steps

- **Every tool, the limits and what the server enforces**: [MCP server]({{site.baseurl}}/api/mcp/), which also compares [what the MCP server, the agent skills and the AI assistant send and can change]({{site.baseurl}}/api/mcp/#mcp-server-agent-skills-or-ai-assistant).
- **The skills one by one**: [Agent skills]({{site.baseurl}}/tools/agent-skills/).
- **What the application reads to understand BrainSTEM**: the [agent reference]({{site.baseurl}}/api/reference/) and the [public schemas]({{site.baseurl}}/api/public-schemas/).
- **Find records without leaving BrainSTEM**: the [AI Assistant]({{site.baseurl}}/tutorials/ai-assistant) tutorial.
- **Script it yourself**: the [Python API tool]({{site.baseurl}}/tools/python-api-tool/) and the [MATLAB API tool]({{site.baseurl}}/tools/matlab-api-tool/).
