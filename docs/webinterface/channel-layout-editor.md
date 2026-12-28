---
layout: default
title: Channel layout editor
parent: Import and export
grand_parent: Web interface
nav_order: 4
---

# Channel layout editor and import from file
{: .no_toc}

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Overview

A recording made on many channels is described by more than its file name and sampling rate: which channels sit on which shank or probe, and which channels are bad, a reference or the ones you use for a ripple or theta signal. BrainSTEM stores this as **Electrode groups** and **Channel tags** in the details of a data acquisition.

Two tools on the data acquisition form keep you from typing these by hand:

- **Import from file** fills the details from a metadata file your acquisition or analysis software already wrote: a CellExplorer session file, a Neuroscope parameter file or an Open Ephys recording.
- The **channel layout editor** shows electrode groups as rows of channels and channel tags as colored pills, and lets you edit both by clicking, typing or pasting lists such as `0-31, 40, 42`.

Both work on the form only. Nothing is saved until you save the form, and the usual validation of the form applies.

![The Details section of an extracellular recording: Import from file and Clear at the top, four electrode groups with their channels, and four channel tags whose colors mark their channels.]({{site.baseurl}}/assets/images/screenshots/channel-layout-editor.png){: width="971" }
{: .screenshot }
*The Details section of an extracellular recording: Import from file and Clear at the top, four electrode groups with their channels, and four channel tags whose colors mark their channels.*

## Where it appears

The tools are offered for the four data acquisition types that describe a recording by its channels: **Extracellular Electrophysiology**, **Electroencephalography (EEG)**, **Electroneurogram (ENG)** and **General time-series**. They appear in the **Details** section:

| Place | What you get |
|:------|:-------------|
| The form of a saved data acquisition (**Edit**) | **Import from file**, **Clear** and the editor |
| A data acquisition on a session's **Data acquisition** tab | The same, once one of the four types is selected |
| A data acquisition template | The same |
| The details page of a data acquisition or of its session | The layout, read-only (see [On details pages](#on-details-pages)) |

The short first step of a new data acquisition asks only for the required fields. The tools appear after **Create and continue**, on the full form.

{: .note }
> Channels are numbered from 0 in BrainSTEM, as in Neuroscope and Open Ephys. Electrode groups are numbered from 1, by their position in the list.

## Import from file

1. In the **Details** section click **Import from file**. A menu lists the formats.
2. Choose the format of your file. The file dialog then offers files of that format only.
3. Choose the file. The button reads *Reading file…* while it is read.
4. Check the filled fields, complete the rest and save the form.

![Import from file lists the three formats.]({{site.baseurl}}/assets/images/screenshots/channel-layout-import-menu.png){: width="1010" }
{: .screenshot }
*Import from file lists the three formats.*

You choose the format yourself because a `.mat` or `.xml` file can hold other things. A file that is not in the chosen format is refused.

The file is read and then discarded: BrainSTEM keeps the values, not the file.

### Formats and the fields they fill

| Format in the menu | File | Fields filled |
|:-------------------|:-----|:--------------|
| **Cell Explorer session (.session.mat)** | `basename.session.mat`, saved in any MATLAB format, including `-v7.3` | **File name**, **Format**, **Data-type**, **Number of channels**, **Number of samples**, **Sampling rate**, **Least significant bit**, **Electrode groups** with their labels, **Channel tags** |
| **Neuroscope parameters (.xml)** | `basename.xml` | **Data-type**, **Number of channels**, **Sampling rate**, **Least significant bit**, **Electrode groups**, and the channel tag *Bad* |
| **Open Ephys recording (structure.oebin)** | `structure.oebin` of a recording in the binary format | **File name**, **Format**, **Data-type**, **Number of channels**, **Sampling rate**, **Least significant bit** |

Only the fields a file actually holds are filled. Details per format:

**CellExplorer.** The values come from `session.extracellular` and `session.channelTags`.

- CellExplorer numbers channels from 1 and BrainSTEM from 0, so every channel is imported one lower than in the file. A message says so. Electrode group numbers are from 1 on both sides and stay as they are.
- A session that names no raw data file gets the name CellExplorer itself reads: the session name with the extension `.dat`. A note under **File name** says so.
- A number CellExplorer did not know, such as the samples of a session whose data file it did not find, is left empty.
- Electrode group labels are filled when the file has them.

**Neuroscope.** The values come from `acquisitionSystem` and `anatomicalDescription`.

- Channel numbers are kept as stored. The groups have no names in the file, so their labels stay empty.
- Channels marked to be skipped become the channel tag *Bad*.
- **Data-type** is `int16` or `int32`, from the number of bits. Other bit depths are ignored.
- **Least significant bit** is computed as voltage range / 2^bits / amplification. Many files keep template values, so the note under the field shows the calculation and asks you to check it against your acquisition system.
- An Open Ephys `settings.xml` is not a Neuroscope file: upload the recording's `structure.oebin` instead.

**Open Ephys.** The values come from the `continuous` streams.

- The format fixes three values the file does not list: every stream is a flat binary file named `continuous.dat` with `int16` samples. Notes under the fields say so, and name the folder of the stream.
- **Least significant bit** is taken from the neural channels, when they are in microvolts and share one value. Auxiliary and analog input channels (ADC, AUX, AI) are left out.
- Electrode groups, channel tags and the number of samples are not in this file and are not filled.
- A recording with several streams, one per probe or device, holds several recordings. See [Files with several recordings](#files-with-several-recordings).

### What happens to values already in the form

- A field the file holds is replaced. A field the file does not hold keeps its value.
- When the file would change a value that is already filled in, you are asked first. The question **Replace the current values?** lists the fields that will be replaced and the filled fields the file leaves as they are. **Replace** fills the form; cancelling changes nothing.
- Each filled field gets a small upload mark beside its name. Its tooltip names the file ("Imported from …"). The mark disappears when you edit the field.
- A note under a field explains a value that was derived and not read, such as a computed least significant bit.
- A message about the file as a whole shows as an exclamation mark beside the buttons, with its text open until your next click. Hover or click the mark to read it again.

### Files with several recordings

A data acquisition describes one data file. When an Open Ephys file describes several streams, the menu opens again with *This file has N recordings. Import:* and one line per recording, with its name, number of channels and sampling rate. Choose the one this data acquisition describes. Add a data acquisition for each of the others and import the same file there.

### Clear

**Clear** empties every field of the **Details** section back to a blank form, after the confirmation **Clear the fields**. Defaults such as the data type and the units return. Like the import, it changes the form only.

### Limits and messages

| Limit | Value |
|:------|:------|
| File size | 5 MB |
| Uploads | 30 per minute for each user |
| Electrode groups in a file | 1,000 |
| Channel tags in a file | 1,000 |
| Channels in one group or tag | 10,000 |
| Recordings in an Open Ephys file | 100 |

| Message | What to do |
|:--------|:-----------|
| The file does not match the chosen format: … | Choose the format the file is in, or the right file |
| The file must be 5 MB or smaller. | A metadata file is small. Check that you did not choose the data file |
| Too many uploads. Please wait a minute and try again. | Wait a minute |
| The file does not contain a 'session' variable. | The `.mat` file is not a CellExplorer session file |
| No extracellular metadata was found in this Cell Explorer file. | The session has no `extracellular` values and no channel tags yet. Fill them in CellExplorer first |
| … lists channel 0, but Cell Explorer numbers channels from 1. | Correct the channel in the session file |
| This MATLAB v7.3 file is stored in a way that cannot be read. Re-save the file in MATLAB with save(..., '-v7'). | Save the session file again as the message says |
| The MATLAB file contains too much data to be a metadata file. | The file holds more than session metadata. Use the `basename.session.mat` file |
| The MATLAB file could not be read. It may be corrupted. | Save the file again from MATLAB |
| This is an Open Ephys settings.xml file. Upload the recording's structure.oebin instead. | Choose **Open Ephys recording (structure.oebin)** and that file |
| This XML file is not a Neuroscope parameters file. | Choose the `basename.xml` file of the recording |
| The XML file uses a text encoding that cannot be read. Save it as UTF-8 and try again. | Save the file as UTF-8 |
| No continuous recordings were found in this Open Ephys file. | The recording has no continuous streams to describe |
| Ignored '…': … | A warning: one value of the file was not usable and its field was left as it was. The other fields are filled |
| The file gives N channels, but its electrode groups list … Check the number of channels. | A warning: the groups and the channel count of the file disagree. Correct the one that is wrong before you save |
| The data acquisition type changed. Please choose the file again. | The type was changed while the file was read. Import again |

## Electrode groups

An electrode group is a set of channels that belong together, such as the sites of one shank. Each group is a row: its number, an optional label and its channels as round chips. The heading shows the number of groups, and its **?** explains the field.

| To | Do this |
|:---|:--------|
| Add a group | Click **+ Add electrode group** and type its first channel or a list |
| Add channels | Click the **+** at the end of the group's channels |
| Change a channel | Click its chip and type the new number |
| Remove a channel | Click its chip and empty it |
| Name a group | Click its label ("Click to add a label") |
| Delete a group | Click the **×** at the end of its row and confirm **Delete electrode group N?** with **Delete** |

A chip takes one channel or a list. A list is numbers and ranges separated by commas, spaces, semicolons or new lines: `0-31, 40, 42`. Ranges can also be written `0:31` or `0..31`, a descending range counts down, and brackets are ignored, so a list copied from MATLAB or Python works as it is. A repeated channel is kept once. **Enter** saves and keeps the input open for the next channel, **Tab** and **Shift+Tab** step through the group's channels, and **Esc** cancels.

- Channel numbers have at most four digits, and one list adds at most 4,096 channels.
- A channel the group already has is not added twice ("Channel N is already in this group.").
- The group number is the row's position. Channel tags refer to groups by that number, so deleting a group renumbers the groups of every tag.
- A group shows up to two lines of channels. A longer group starts collapsed to one line with a **+N** chip; click it to show all channels, and the channel count of the group ("384 channels") to show one line again.

## Channel tags

A channel tag names a set of channels and electrode groups by their role: *Bad*, *Ripple*, *Theta*, a reference. Each tag is a colored pill, and every channel chip takes the colors of its tags.

| To | Do this |
|:---|:--------|
| Add a tag | Click **+ Add channel tag**. The tag opens, named *Tag 1*, ready to rename |
| Open a tag | Click its pencil, or double-click the pill |
| Rename it | Edit the name in the open pill |
| Set its channels | Type or paste a list under **Channels**, such as `0-31, 40, 42` |
| Set its electrode groups | Type the group numbers under **Electrode groups**, such as `1-4` |
| Save and close it | Click the check or the pencil, or press **Enter** |
| Delete it | Open it and click the trash can |

A tag needs a name, and no two tags may share one. Electrode groups are numbered from 1 and must exist.

### Tagging channels by clicking

1. Click one or more pills to select the tags. Their channels are marked and the others dimmed.
2. Click a channel, or a group's number, to add it to every selected tag. Clicking one that all selected tags already have removes it from them.
3. Press **Esc** to finish.

While tags are selected the hint beside **+ Add electrode group** reads "Click channels or group numbers to tag them · Esc to finish".

Tag colors are not stored. Each tag takes a color by its position in the list, so a record shows its tags the same way every time.

A channel that is tagged but belongs to no electrode group is shown in a last row, **Not in a group**, so no stored channel is hidden.

## The List tab

Once there are groups, two tabs appear beside the **Electrode groups** heading: **Visual** and **List**. The tab you used last is remembered in your browser.

![The List tab: each group's channels as text, ready to copy or replace.]({{site.baseurl}}/assets/images/screenshots/channel-layout-editor-list.png){: width="971" }
{: .screenshot }
*The List tab: each group's channels as text, ready to copy or replace.*

**List** shows the same groups with their channels as text, in ranges where channels follow each other (`0-31, 40`). Use it to read or copy a group's channels, or to replace them: type or paste a list and save it with the check or **Enter**. **Esc** undoes what you typed. Groups are added, labelled and deleted as in the **Visual** tab. Channel tags look the same in both tabs, but tagging by clicking is done in **Visual**.

## Checks

The editor says under the groups what cannot be right and marks the channels concerned:

- A channel that is in two electrode groups: "A channel belongs to one group."
- A channel numbered beyond the **Number of channels** of the recording: "Check the number of channels." With 64 channels, the channels are 0 to 63.

Fewer channels in the groups than the recording has is normal: auxiliary channels belong to no group.

## On details pages

The details page of a data acquisition, and the **Data acquisition** tab of its session's page, show the same layout read-only. You can switch between **Visual** and **List**, expand and collapse long groups, and click tags to mark their channels. In the **List** tab each tag's channels show as text under its pill.

![The layout on the details page of a recording, read-only.]({{site.baseurl}}/assets/images/screenshots/channel-layout-details.png){: width="971" }
{: .screenshot }
*The layout on the details page of a recording, read-only.*

## Related

- [Data acquisition]({{"datamodel/modules/dataacquisition/"|absolute_url}}): the entry these fields belong to
- [Data acquisition types]({{"datamodel/schemas/dataacquisition/"|absolute_url}}): every field of the channel-based types
- [CellExplorer]({{"tools/cellexplorer/"|absolute_url}}): synchronizing a whole session, with its channel tags and electrode groups, from MATLAB
- [Ephys Workflow]({{"tutorials/electrophysiology-workflow/"|absolute_url}}): a recording session from the first animal to the export
- [Probe catalog]({{"webinterface/probe-catalog/"|absolute_url}}): the probe designs and their site layouts
- [Submission forms]({{"webinterface/forms/"|absolute_url}}): type-specific fields, templates and autosave
