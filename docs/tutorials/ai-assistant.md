---
layout: default
title: AI Assistant
parent: Tutorials
nav_order: 12
nav_group: Work with AI
---

# AI Assistant: Find Entries by Asking
{: .no_toc}

In this tutorial you find entries by asking for them in plain language instead of building filters. You start from an example search, ask with the words you use at the bench, narrow a result with follow-up questions, ask from the entry you have open, and hand a large result to the list view. It takes about ten minutes and nothing has to be installed: the assistant is part of the web interface.

The assistant only reads. It cannot create, change or delete anything, and it shows only entries you may already read.

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Prerequisites

- A BrainSTEM account (see [Get started!]({{site.baseurl}}/tutorials/get_started)).
- Entries to search. The examples use the project of the [Ephys Workflow]({{site.baseurl}}/tutorials/electrophysiology-workflow): *Theta Maze Spatial Learning Study* with the rat TM_R001, its silicon probe implant and the three sessions of day 1. With your own entries, put your own names in the questions.

{: .note }
> A search sends your question to a language model provider, but not your entries: the search itself runs on BrainSTEM. Two switches, **Page context** and **AI summary**, send more; Steps 5 and 6 say what. The full list is under [Privacy]({{site.baseurl}}/webinterface/ai-assistant/#privacy).

## Step 1: Open the assistant

1. Sign in and open any private page, for example **Sessions**.
2. Click the sparkle button in the corner of the page (**Open BrainSTEM assistant**), or choose **AI assistant** from the **Tools** menu.

The assistant opens as a drawer beside the page, on the **Search records** tab. You can keep working on the page behind it. **Minimize** folds the drawer back to the corner button and keeps your search and its results.

![The assistant's question box with a question typed: suggested searches (Try) above, the Page context chip in the box, and Clear result, AI summary and Search below.]({{site.baseurl}}/assets/images/screenshots/ai-assistant-drawer-results.png){: width="444" }
{: .screenshot }
*The assistant's question box with a question typed: suggested searches (Try) above, the Page context chip in the box, and Clear result, AI summary and Search below.*

## Step 2: Start from an example

The chips after **Try** are complete questions. Two of them hold a placeholder that you replace with one of your own names.

1. Click the chip **Sessions: "Example"**. The box now reads `Show ephys sessions from "Example"`.
2. Replace *Example* with the name of your project, keeping the quotation marks:

   ```text
   Show ephys sessions from "Theta Maze Spatial Learning Study"
   ```
   {: .prompt }

3. Press Enter or click **Search**.

The assistant turns the question into a search, runs it on BrainSTEM and answers with one card per matching session. With the entries of the Ephys Workflow you should get the three sessions of 22 August 2024, because each of them holds an Extracellular Electrophysiology data acquisition. Each card links to its entry and names the evidence for the match.

A search returns at most 20 cards and shows the first six; **Show all** reveals the rest.

{: .note }
> Quotation marks mean "exactly this name". Use them for the names of projects, subjects and sessions, and leave them out when you describe something instead of naming it.

## Step 3: Ask with the words you use

You do not have to know how BrainSTEM stores something. Try each of these:

1. **An identifier.** Click the chip **Subject: "EAR-TAG"** and replace the placeholder with an ear tag:

   ```text
   Show the subject with identifier "Red-001"
   ```
   {: .prompt }

   The card is TM_R001, whose **Subject identifier** is *Red-001*.

2. **A brain region, named loosely.** Click the chip **Probe implants**:

   ```text
   Show sessions with silicon probe implants in the hippocampus
   ```
   {: .prompt }

   TM_R001's implant was recorded with the target regions *Cornu ammonis 1* and *Dentate gyrus*, not "hippocampus". The assistant knows the region tree of the atlases, so a region includes its subregions, and approximate names such as "dorsal hippocampus" still reach the right regions.

3. **A product, named loosely.** Catalog entries are found the same way:

   ```text
   List consumables from Addgene
   ```
   {: .prompt }

   An approximate name such as "GCaMP virus" reaches the matching catalog entries without their exact catalog names.

4. **A number inside an entry.** The assistant can also filter on the type-specific details of an entry, such as a sampling rate or an injection volume:

   ```text
   Find data acquisitions with a sampling rate of 30 kHz
   ```
   {: .prompt }

When a question could mean several kinds of entry, name the kind you want back: "find **sessions** with a silicon probe implant **procedure**" asks for sessions, "find **subjects** with a silicon probe implant" for subjects.

## Step 4: Narrow the result with follow-up questions

A follow-up question works on the previous result, so you can start broad and narrow down.

1. Run the search of Step 2 again (the **Recent** dropdown lists your recent searches; they are kept on this device only).
2. Ask for what belongs to the result:

   ```text
   show the collections of these sessions
   ```
   {: .prompt }

   With the Ephys Workflow's entries, the card is the collection *TM_R001_Learning_Week1*.

3. Click **Clear result**, run the search of Step 2 once more, and this time narrow it:

   ```text
   only last month
   ```
   {: .prompt }

   This keeps the sessions of last month: none of the 2024 example sessions, and all of yours if you recorded them last month.

The assistant remembers the last five questions and answers of a conversation, so a follow-up can also point back at an earlier result: "among these sessions".

## Step 5: Ask from the entry you have open

On an entry's own page, the assistant can read your question in the context of that entry.

1. Open the subject TM_R001.
2. Open the assistant and switch on **Page context** in the question box. It is off by default.
3. Ask without naming the subject:

   ```text
   Show the sessions of this subject
   ```
   {: .prompt }

With **Page context** on, a fixed list of fields of the open entry (such as its subject, project and dates) is sent along with the question, with identifiers and links removed. Switch it off again when you ask about something else.

## Step 6: Let the assistant summarize

1. Tick **AI summary** below the question box. It is off by default.
2. Run a search that returns several cards, for example the one of Step 2.

The assistant now grades each card against your question and writes a short summary. This is slower and uses more of your allowance.

{: .important }
> With **AI summary** on, the result cards are sent to the language model provider: each entry's name, a short description and the evidence for the match. Leave it off when the cards alone answer your question, and for entries that should not leave BrainSTEM.

## Step 7: Take a large result to the list view

The assistant is for finding; the list view is for working with what you found.

1. Ask a broad question, for example `Show sessions with silicon probe implants in the hippocampus` in a lab with many implanted animals.
2. When more entries match than the 20 cards, a line under the cards says how many candidates there are and links to all of them (**See all … candidates**): the list view, filtered to the matches.
3. Follow the link. In the list view you can sort, choose columns, select entries for bulk actions and export them (see [List view]({{site.baseurl}}/webinterface/list-view/)).

{: .note }
> A very broad question can give an incomplete result, because the assistant checks a limited number of entries per criterion. Narrow the question (a project, a year, a species), or open the linked list view to work with the full set.

## Step 8: Check your allowance

Searches run on BrainSTEM's shared provider key and are free up to a monthly allowance.

1. Open the avatar menu → **Profile & Settings** → **AI assistant settings**.
2. **Your assistant usage** shows what is left this month and when it resets. Questions with several conditions use more of the allowance than simple ones.
3. To keep searching beyond the allowance, or to use a provider your institution requires, add your own key under **Your own key**, click **Save settings** and turn on **Search with my own key**. Your provider then bills you directly.

The providers, the model field and **Test connection** are described under [Settings page]({{site.baseurl}}/webinterface/ai-assistant/#settings-page).

## Questions to try

Replace the names with your own.

| You want | Ask |
|----------|-----|
| The sessions of one animal | `Show sessions of subject "TM_R001"` |
| Sessions by modality | `Show ephys sessions from "Theta Maze Spatial Learning Study"` |
| Sessions by behavior | `Show sessions with open field behavior` |
| Subjects by strain, procedure and region | `Find Long Evans subjects with virus injections in CA1` |
| Subjects by what was done to them, and when | `Find subjects with optogenetic manipulations this year` |
| An animal by its ear tag | `Show the subject with identifier "Red-001"` |
| What a supplier offers in the catalog | `List consumables from Addgene` |
| Entries by tag | `Show sessions tagged "baseline"` |

## What the assistant does not do

- **It does not write.** It cannot create, change or delete entries, and it does not fill in forms. The one exception is opt-in: on the consumable, hardware device, species, strain and publication forms, the sparkle button next to **Lookup RRID** or **Lookup DOI** suggests values for the empty fields, which you can undo before you save (see [Suggest details with AI]({{site.baseurl}}/webinterface/ai-assistant/#suggest-details-with-ai-on-rrid-and-doi-forms)).
- **It does not analyse or write text.** It finds entries; it does not compare them, count across projects or draft a methods section.
- **It does not answer general questions.** It is limited to BrainSTEM entries and, where the **How to** tab is enabled, to how BrainSTEM works.

For those tasks, connect an AI application of your own to BrainSTEM: the [MCP Server and Agent Skills]({{site.baseurl}}/tutorials/mcp-server) tutorial has it explain the data model, answer questions across your entries, draft text from them and create entries after you confirm.

[![Three ways to work with BrainSTEM through AI: the assistant drawer in the web interface, which only reads; an AI app connected to the MCP server after one sign-in; and a coding agent with the agent skills and the Python client. All three reach your records with your permissions.]({{site.baseurl}}/assets/images/diagrams/ai-channels.svg)]({{site.baseurl}}/assets/images/diagrams/ai-channels.svg)
*The assistant is one of three ways to work with BrainSTEM through AI. All three act with your permissions.*

## If something does not work

| What you see | What to do |
|--------------|------------|
| No cards, although the entries exist | Check the spelling inside quotation marks, or drop the quotation marks. Name the kind of entry you want back. Entries you may not read are never found. |
| Fewer cards than you expected | The search returns at most 20. Use the link to the list view, or narrow the question. |
| "try again shortly" with a wait time | The assistant runs one search at a time and about ten per minute. Wait and ask again. |
| Searching is paused | The monthly allowance is used up. It resets on the date shown under **AI assistant settings**, or add your own key (Step 8). |
| No sparkle button | The assistant is not enabled on this BrainSTEM site, or you are on a public page. |

## Next steps

- **Everything the assistant can find, its limits and what it sends**: [AI assistant]({{site.baseurl}}/webinterface/ai-assistant/).
- **Work with what you found**: [List view]({{site.baseurl}}/webinterface/list-view/) for filters, columns and bulk actions.
- **The region names the assistant understands**: [Anatomical regions]({{site.baseurl}}/datamodel/taxonomies/anatomicalregion/).
- **Questions across entries, summaries and writing**: [MCP Server and Agent Skills]({{site.baseurl}}/tutorials/mcp-server).
