---
layout: default
title: CellExplorer
parent: Tools
nav_order: 7
---
# CellExplorer integration
{: .no_toc}

[CellExplorer](https://cellexplorer.org) is an open-source MATLAB framework for processing and exploring extracellular recordings: a session metadata struct, a processing pipeline for cell metrics, and graphical interfaces for single cells (CellExplorer) and raw traces (NeuroScope2). It can exchange session metadata with BrainSTEM, so a recording is described once and both sides stay the same.

- **Send** what CellExplorer knows about a recording to BrainSTEM, and create the session there if it does not exist yet.
- **Get** what is recorded in BrainSTEM into the session metadata struct: the animal, the projects, the date and time, the notes, the data storages, the channel tags and the epochs.
- **Merge** lists that both sides hold, such as channel tags and data storages.
- **Update automatically** once a session is linked: what you change in the session file is sent when the file is saved, and the processing pipeline takes what changed in BrainSTEM before it starts.

The integration is part of CellExplorer and is maintained in its repository. This page says what it does with your BrainSTEM records and what it needs; the commands and windows are described in CellExplorer's own tutorial.

> **Repository:** [petersenpeter/CellExplorer](https://github.com/petersenpeter/CellExplorer). **Tutorial:** [BrainSTEM tutorial](https://cellexplorer.org/tutorials/brainstem-tutorial/) on cellexplorer.org.

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Requirements

- **CellExplorer** with the BrainSTEM integration (the `ce.brainstem` package).
- The **[MATLAB API tool](/tools/matlab-api-tool/)** on the MATLAB path. CellExplorer uses it for every request and stores no credentials itself. Without it, the BrainSTEM menu is a single entry, **Set up BrainSTEM...**, and CellExplorer works as before.
- A **BrainSTEM account** and a **project you can add sessions to**. Create the project in BrainSTEM first: CellExplorer does not create projects.

The lists of probe designs, optic fiber designs, species and strains in CellExplorer's session editor need none of these: a copy of BrainSTEM's public catalog comes with CellExplorer.

## Installation

Download the MATLAB API tool and add its root folder to the path, next to CellExplorer:

```matlab
addpath('/your/path/to/brainstem_matlab_api_tools')
```

## Authentication

Choose **BrainSTEM** → **Sign in to BrainSTEM...** in the session editor, NeuroScope2 or CellExplorer. Your browser opens the BrainSTEM sign-in, with two-factor authentication. Choose the [access level](/api/#access-levels) **Read and write**: the integration creates and changes sessions, data acquisitions and epochs, creates the animal and its probe record when BrainSTEM has none, and never deletes records, changes visibility or changes who has access. The login is stored by the MATLAB API tool on your computer, so you sign in once. The approval creates a token that is listed on your [token page](https://www.brainstem.org/private/users/tokens/); deleting it there revokes the login.

On a server or cluster without a browser, set a Personal Access Token instead:

```matlab
setenv('BRAINSTEM_API_TOKEN','<your personal access token>')
```

The token is sent only to the server it belongs to: the one in `BRAINSTEM_API_URL`, or www.brainstem.org when that is not set.

## Synchronizing from the menus

The **BrainSTEM** menu is the same in the session editor (`gui_session`), NeuroScope2 and CellExplorer. Its first two lines say whether you are signed in and how the session is linked, for example *This session: Linked (2026-12-26)*.

**BrainSTEM** → **Synchronize with BrainSTEM...** compares the session with BrainSTEM and lists every field that differs, with the value on each side and a proposed action: *Send to BrainSTEM*, *Get from BrainSTEM*, *Merge* or *Skip*. You can change the action of each row. Nothing is written until you press **Apply**, which writes BrainSTEM and saves the session file with the link.

For a recording BrainSTEM does not have yet, every field is proposed to be sent, and the window says which records will be created. You are asked only for what the session file does not settle: which BrainSTEM session the recording is, which project, whether to create the animal, and which probe the recording used.

## Synchronizing from a script

The same steps without a window. The first argument is a basepath, a `*.session.mat` file or a session struct. Every call is a dry run until you pass `'dryRun',false`.

```matlab
% What would change, in either direction? Reads both sides and writes nothing
ce.brainstem.sync(basepath);

% Create or update the BrainSTEM session from a recording folder
ce.brainstem.push(basepath,'project','My project','dryRun',false);

% Fill the session file from BrainSTEM
ce.brainstem.pull(basepath,'dryRun',false);
```

Around your own processing steps, two calls keep a linked session and BrainSTEM the same without a question:

```matlab
session = ce.brainstem.loadSession(basepath);   % before: take what changed only in BrainSTEM
% ... your processing ...
ce.brainstem.update(basepath);                  % after: send what was measured and changed
```

`ProcessCellMetrics` makes both calls itself. `help ce.brainstem` lists every function; the ones meant for scripts are `sync`, `push`, `pull`, `planSync`, `applyPlan`, `loadSession`, `update`, `linkStatus`, `catalog`, `connect` and `autoSyncSetting`.

## What is synchronized

Each side keeps what it knows best. Recording details come from the data files and are never replaced from BrainSTEM. The animal and the projects are managed in BrainSTEM and are not changed from CellExplorer once they exist.

| CellExplorer session struct | BrainSTEM | Direction |
|:----------------------------|:----------|:----------|
| `general.name` | [Session](/datamodel/stem/session/) **Session name in data storage**, or its name | Used to find the session; not changed |
| `general.notes` | Session description | Both |
| `general.date`, `general.time` | Session date and time | Both |
| `general.projects` | Projects of the session | To CellExplorer. Sent only when the session is created |
| `general.repositories` | [Data storages](/datamodel/personal_attributes/datastorage/) of the session | Both. Sending adds links and never removes one |
| `animal.name` | [Subject](/datamodel/stem/subject/) name | Used to find the animal; not changed |
| `animal.sex`, `species`, `strain`, `geneticLine`, `birthDate` | Subject sex, species, strain, genetic line, birth date | To CellExplorer. Sent only when the animal is created |
| `extracellular.fileName`, `fileFormat`, `precision`, `nChannels`, `nSamples`, `sr`, `leastSignificantBit` | The details of the session's Extracellular Electrophysiology [data acquisition](/datamodel/modules/dataacquisition/) | To BrainSTEM |
| `extracellular.electrodeGroups` | **Electrode groups** of that data acquisition | To BrainSTEM |
| `channelTags` | **Channel tags** of that data acquisition | Both |
| Number of units of the session | The standard [extra field](/webinterface/extra-fields/) **Number of units** (`nUnits`) of that data acquisition | To BrainSTEM, when the run asks for it |
| `epochs{}.name` | [Epoch](/datamodel/stem/epoch/) name | Both |
| `epochs{}.startTime`, `stopTime` | Epoch start and end | To BrainSTEM |

Other parts of the session struct, such as brain regions, spike sorting and behavioral tracking, are not synchronized.

After the first synchronization the session file holds the link in `session.general.brainstem`: the server, the ids of the linked session, animal, projects and recording, the address of the session in BrainSTEM and the values both sides held. Later synchronizations use it to tell which side changed.

## Rules that protect your records

- **Names identify records.** Until a session is linked it is found by its name: first as the session's **Session name in data storage**, then as its name. The animal is found by its name. When several sessions match, nothing is guessed: you choose.
- **Nothing is deleted.** An epoch removed on one side stays on the other, and an empty value never replaces a known one.
- **Projects, data storages, species and strains must exist in BrainSTEM.** They are matched by name and never created from CellExplorer. A missing species or strain is [requested in BrainSTEM](/tutorials/submit-resource-and-taxonomies/).
- **A recording needs a probe in BrainSTEM.** A data acquisition names the [experimental interface](/datamodel/modules/experimentalinterface/) it was recorded through. If the animal has one electrophysiology probe, it is used; with several you choose; with none, a probe record is created of the design of the session file's probe implant, which the session editor offers from BrainSTEM's [probe catalog](/webinterface/probe-catalog/).
- **Channel numbers are converted.** Channels are counted from 1 in CellExplorer and from 0 in BrainSTEM. Electrode group numbers are counted from 1 on both sides.
- **A link belongs to one server.** A session linked on one BrainSTEM server is refused on another until you relink it.
- **Records you cannot read are left out.** A project, data storage or animal your login may not read is not compared, and a note says so.
- **Automatic updates touch linked sessions only**, send a value only where one side alone changed it, and create or delete no record. What both sides changed waits for a synchronization you review.

## The number of units

The number of units is the outcome of processing, so it is sent only when you ask for it:

```matlab
cell_metrics = ProcessCellMetrics('session',session,'submitToBrainSTEM',true);
```

It is stored in the BrainSTEM standard field **Number of units** (`nUnits`) of the extracellular data acquisition. A project uses a standard field once it has been added to it: open the project's extra fields in BrainSTEM and choose **Add standard field** (see [Extra fields](/webinterface/extra-fields/)). Until then the count is skipped and you are told why; everything else is sent.

## Without MATLAB

A CellExplorer session file can also be read in the browser: **Import from file** on a data acquisition form fills the recording details, electrode groups and channel tags from `basename.session.mat`. It fills one form and keeps no link to the file. See [Channel layout editor](/webinterface/channel-layout-editor/#import-from-file).

## Troubleshooting

| Message | What to do |
|:--------|:-----------|
| The BrainSTEM menu shows only **Set up BrainSTEM...** | Add the folder of the MATLAB API tool to the MATLAB path |
| Nothing was sent. Still needed: ... | BrainSTEM requires something the session file does not say. Answer the question in the window, or pass the option the message names, such as `'project'` or `'createSubject'` |
| BrainSTEM has no data storage named ... | The name in **Repositories** of the session editor is not the name of a data storage you can read in BrainSTEM. Correct the name |
| This session is linked to another BrainSTEM server | Connect to the server the session was linked on, or relink the session |
| The BrainSTEM project does not use the standard field "Number of units" | Add the standard field to the project in BrainSTEM, then synchronize again |
| BrainSTEM was not updated: ... you are not signed in | Sign in once from a BrainSTEM menu |

The full list of messages is in the [BrainSTEM tutorial](https://cellexplorer.org/tutorials/brainstem-tutorial/#if-something-goes-wrong) of CellExplorer.

## Related

- [MATLAB API tool](/tools/matlab-api-tool/): the client CellExplorer uses, and its sign-in
- [Channel layout editor](/webinterface/channel-layout-editor/): electrode groups, channel tags and **Import from file** in the browser
- [Data acquisition](/datamodel/modules/dataacquisition/), [Sessions](/datamodel/stem/session/) and [Epochs](/datamodel/stem/epoch/): the records a synchronization writes
- [Ephys Workflow](/tutorials/electrophysiology-workflow/): the same records entered by hand
- [Token access levels](/api/#access-levels): what a Read and write login may do
