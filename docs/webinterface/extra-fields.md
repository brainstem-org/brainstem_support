---
layout: default
title: Extra fields
parent: Managing entries
grand_parent: Web interface
nav_order: 3
---

# Extra fields
{: .no_toc}

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Overview

An extra field is something your lab keeps track of for every entry of one kind, and that BrainSTEM has no field for: the number of trials of a session, how far the spike sorting of a recording has come, the number of units it gave, the serial number of a piece of equipment. You set it up once for a project. From then on everyone in the project fills it in the same way, and it can be shown as a column, sorted by and filtered on in the list.

An entry holds three sorts of extra field. Forms, lists and help dialogs name them the same way everywhere:

| Sort | What it is |
|:-----|:-----------|
| **Standard field** | Set by BrainSTEM, with the same key, type, unit and description in every lab that uses it, so entries from different projects line up in one column. Marked with the standard icon. |
| **Project-defined field** | Set up by your lab for its own projects, with a label, a key, a type and a description. |
| **Free-form field** | A key and a value noted on one entry, defined nowhere. Saved and exported, but not checked, and without a column or a filter of its own. |

The first two are defined beforehand and checked when a value is entered. A value is one simple fact: a number, an integer, a short text, yes or no, one option from a fixed list, or a date. It does not say when the value was produced, with which software or where the result is kept.

Extra fields replace the **Extra content** and **Custom fields** key-value editors of earlier versions. What an entry held there is now under its **Free-form fields**.

### Which entries carry extra fields
{: .no_toc}

| Entry | Extra fields come from | Can be limited to types |
|:------|:-----------------------|:------------------------|
| Projects | The project itself | No |
| Sessions, subjects, specimen sets | The entry's projects | No |
| Behaviors, data acquisitions | The projects of their session | Data acquisitions |
| Procedures | The projects of their subject | Yes |
| Specimens, specimen procedures | The projects of their specimen set | Yes |
| Experimental interfaces | The projects of the subject or specimen set they are placed on | Yes |
| Consumable stocks | Their inventory | Yes |
| Equipment | Its setup | Yes |

Consumable stocks and equipment belong to no project, so an extra field of consumable stocks is set up for an inventory and an extra field of equipment for a setup. Everything else works the same.

### When to use an extra field
{: .no_toc}

Use an extra field for one fact that your lab wants to note the same way every time. Do not use one for what BrainSTEM already describes: what was done to an animal belongs in the fields of its procedures, what was recorded in those of its data acquisitions, and the batch or concentration of a stock in the stock's own fields. A key that the type of a procedure, recording, stock or equipment already has as a field is refused. Use tags for labels that need no value, and a [subject log]({{"datamodel/modules/subjectlog/"|absolute_url}}) for a value that is repeated over time, such as a daily welfare score.

Look at the standard fields first. Set up a project-defined field for what only your lab keeps track of. For a note on a single entry a free-form field is enough, and you can make it an extra field later.

## Where extra fields are managed

| Place | What you do there |
|:------|:------------------|
| **Tools** menu → **Extra fields** | The list of the extra fields you can see: add, edit, share, merge, rename and delete them. |
| A project's page, **Extra fields** table | See the extra fields of that project, with **Add extra field**, **Standard fields** and **Add from another project**. Inventory and setup pages have the same table for their stocks and equipment, with **Add from another inventory** or **Add from another setup**. |
| The **Extra fields** section of an entry's form | Fill in the values, and add a field without leaving the form. |
| **Columns** and **Filters** of a list | Show an extra field as a column, change values in the list and filter on them. |

![The Extra fields list of a project that uses seven standard fields: what each applies to, its type and category, and how many entries hold a value.]({{site.baseurl}}/assets/images/screenshots/extra-fields-list.png){: width="1440" }
{: .screenshot }
*The Extra fields list of a project that uses seven standard fields: what each applies to, its type and category, and how many entries hold a value.*

The Extra fields list shows for each extra field its **Label**, **Key**, **Applies to**, **Type**, **Unit**, **Category**, whether it is **Standard**, what it **Belongs to**, how many entries it is **Used by** and its **Description**. The page of an extra field lists the entries that hold a value for it, with **Show in the list**.

## Setting up an extra field

Add an extra field from the Extra fields list, with **Add extra field** on a project's page, with **Define a project field** in the Extra fields section of a form (**Define an inventory field** on a consumable stock, **Define a setup field** on equipment), or with **New extra field** in the **Columns** dialog of a list, which then shows the field as a column. On a form the new input appears right away.

| Field | Description |
|:------|:------------|
| **Label** | The name shown on forms and as the column heading (**required**). Example: "Number of trials" |
| **Key** | A short name without spaces that import files and analysis scripts find the value by (**required**; fixed once saved). Start with a small letter and begin each further word with a capital; letters, numbers and underscores only. Example: `nTrials` |
| **Applies to** | The kind of entry the value is noted on (**required**; fixed once saved): sessions, behaviors, data acquisitions, subjects, procedures, experimental interfaces, specimen sets, specimens, specimen procedures, the project itself, consumable stocks or equipment. Choose the entry the value belongs to: a unit count per probe is noted on the data acquisition, not on the session. |
| **Types** | For entries that have types: the types the extra field applies to, for example only extracellular recordings or only viral injections. Entries of other types do not show its input. Leave empty for every type. Can be changed later; values already stored are kept. |
| **Type** | The kind of value (**required**; fixed once saved): **Number** for a measurement, **Integer** for a count, **Text** for a short note, **Yes / No** for a plain fact, **Choice** for one value from your own list, **Date** for a day. |
| **Unit** | The unit of a number or an integer, chosen from a list (fixed once saved). Leave empty for a count. All values of the extra field are in this one unit. |
| **Minimum** and **Maximum** | The lowest and the highest value a number or an integer can take, for example 1 and 5 for a score. Fill in one, both or neither. A value outside them is refused on forms, in the list, in import files and over the API. Can be changed later: values already stored are kept, and you are told how many fall outside. |
| **Options** | The values a choice can take, one per line, at least two (**required** for a choice). Lists sort in the order you write them. You can add, remove and reorder options later; entries that hold a reworded option keep the old wording. |
| **Category** | Groups the extra fields under **Columns** and **Filters** (**required**): Experiment, Processing status, Analysis result, Quality control or Other. For consumable stocks and equipment: Identification, Ordering, Storage and handling, Maintenance, Quality control or Other. |
| **Description** | What the value means and how it is counted or measured, so that two people fill it in the same way (**required**). Shown beside the input. |
| **Projects**, **Inventories** or **Setups** | Where the extra field is used (**required**). The form shows the one that fits **Applies to**. You can pick those where you are at least a Contributor. |

A yes/no value can stay **Not set**, which is not the same as No. A processing step is better a choice than a yes/no: the standard ones take Planned, In progress, Done, Failed or Not applicable. A score on a scale is an integer with a minimum and a maximum; use a choice when the levels have names, such as Low, Medium and High.

## Standard fields

BrainSTEM keeps a list of standard fields for things many labs note, such as **Number of trials** (`nTrials`) on sessions and behaviors, **Spike sorting** (`spikeSorting`) and **Number of units** (`nUnits`) on data acquisitions, **Histology** on subjects, **Serial number** and **Last calibrated** on equipment, or **Excluded** with **Exclusion reason** on sessions, subjects, behaviors, data acquisitions and specimens. A standard field means the same in every project that uses it, so analysis scripts and tools find the value under one name.

- **Standard fields**, at the top of the Extra fields list and on the page of a project, an inventory or a setup, shows them all, grouped by the kind of entry. Tick the ones to use and choose where to add them. On a form, **Add standard field** offers the standard fields for that kind of entry.
- On a standard field you choose only the projects, inventories or setups. Its label, description, type, unit, limits, options and types are set by the standard, and its key cannot be renamed.
- The key of a standard field cannot be used for a project-defined field on the same kind of entry. If your project already has an extra field with that key and the same type and unit, the dialog offers to make it the standard one and says what changes, such as its label or limits; the stored values stay as they are. **Select all** leaves these out, so tick them yourself.
- **Suggest as standard**, in the row menu and on the page of a project-defined field, proposes it for the list. The BrainSTEM team receives its definition and your name by email, not the values.

![The Standard fields dialog: the standard fields by kind of entry, with the ones the project already uses marked "Already added".]({{site.baseurl}}/assets/images/screenshots/extra-fields-standard-fields.png){: width="1440" }
{: .screenshot }
*The Standard fields dialog: the standard fields by kind of entry, with the ones the project already uses marked "Already added".*

{: .note }
> Tools that write to BrainSTEM use standard fields. A project uses a standard field only once it has been added to it; until then a tool that sends, for example, the number of units has nowhere to store it.

## Filling in values

### On a form
{: .no_toc}

The form of an entry has an **Extra fields** section with two parts:

- **Project fields** (**Inventory fields** on a consumable stock, **Setup fields** on equipment): one input per extra field that applies to the entry, labelled with its label and key, a standard one marked with the standard icon. A number shows its limits, a yes/no and a choice offer **Not set**, and a date is written as `YYYY-MM-DD`. **Add standard field** and **Define a project field** sit beside the heading.
- **Free-form fields**: rows of a key and a value, added with **Add free-form field**. A key starts with a letter and holds letters, numbers and underscores only; a value is text, a number or yes/no.

![The Extra fields section of an extracellular recording: three standard fields under Project fields, and two free-form fields.]({{site.baseurl}}/assets/images/screenshots/extra-fields-form-section.png){: width="971" }
{: .screenshot }
*The Extra fields section of an extracellular recording: three standard fields under Project fields, and two free-form fields.*

Rules you run into:

- Behaviors, data acquisitions, procedures, specimens, specimen procedures and experimental interfaces take the extra fields of their parent's projects and of their type. On an add form the inputs appear once the session, subject or specimen set and the type are chosen. These entries also show their extra fields in their row on the session, subject or specimen set page.
- An entry that is in two projects shows the fields of both, each with its project's name. Where both projects set up the same key, each field keeps its own value. A field of a project you cannot open shows its value and cannot be changed.
- A value whose extra field no longer applies to the entry, for example after its type changed, is kept and shown as recorded earlier; it cannot be changed there.
- An extra field that one project alone uses has a small cross beside its input, for one added there by mistake. It deletes the extra field for every entry; to clear only this value, empty the input.

On the entry's page the values are listed under **Extra fields**, the defined ones linked to the page of their extra field.

### In the list
{: .no_toc}

Switch the extra field on under **Columns**. The pencil in a cell changes the value without opening the entry. The **Extra fields** column shows everything an entry holds, and its pencil opens it all in one dialog.

### For many entries at once
{: .no_toc}

Tick the entries in the list and choose **Set an extra field for the selected {entries}** in the action menu, for example to set Spike sorting to Done after a batch run. Choose the extra field, then the value, or tick **Clear the value instead**. Before anything is changed, the page says how many of the selected entries will take the value, how many hold a value now that is replaced, and how many are left as they are because the extra field does not apply to them (another project or type) or because you cannot edit them.

## Columns and filters

Each extra field has its own column, filter and export column. The heading is the label with the unit.

| In the list | What it shows |
|:------------|:--------------|
| A column per extra field | The value, with a pencil to change it. Grouped by category under **Extra fields** in the **Columns** dialog. |
| **Extra fields** | Everything the entry holds under Extra fields, the defined ones tinted and the standard ones marked. |
| **Extra fields #** | How many extra fields and free-form fields the entry holds; rest the pointer on the number to list them. |
| **Free-form fields** | The free-form fields alone. |

Filters follow the type: a number or an integer has the comparison and range filter, a date a date filter, a yes/no offers Yes, No and **Not set**, a choice its options and **Not set**, and a text the texts stored. **Has a value for** finds the entries that hold a value for one extra field.

An extra field can also be used one level up. The sessions list offers the extra fields of its behaviors and data acquisitions under **Columns** and **Filters**, the subjects list those of its procedures and experimental interfaces, and the specimen sets list those of its specimens, specimen procedures and experimental interfaces. A filter finds the sessions where at least one behavior matches, for example **Behavior: Number of trials** greater than 100. A column lists one value per behavior that has one; to change a value, open the behavior.

See [List view]({{"webinterface/list-view/#columns"|absolute_url}}) for the dialogs themselves.

## From free-form field to extra field

Make a free-form field an extra field when you note it often or want to compare entries by it.

- On an entry's page, click the small plus beside the free-form field, **Make this an extra field**. The form opens with the key filled in and a type suggested from the values already entered. Existing values are kept, and you are told how many do not fit the type. If the key is that of a standard field, you are offered that one.
- On the edit form, the list button on the row under **Free-form fields** does the same in place, and the value moves into the new input.
- Where other entries noted the same key, the dialog asks whether to **promote** those too: they become values of the extra field, with its column and filter. If you choose not to, they stay free-form fields.
- Later, **Promote free-form values**, in the row menu and on the page of the extra field, promotes them for all entries. On one entry, the arrow beside a free-form field that has the key of an extra field moves its value into that field.

A free-form field under the key of an extra field stays a free-form field until it is promoted. Promoting never overwrites a value: one that clashes or does not fit the type stays where it was.

## Using the same extra fields in several projects

When two projects use the same extra field, their entries can be compared in one column and found with one filter.

- **Add existing extra fields**, in the Extra fields list, and **Add from another project**, on a project's page, bring extra fields from a project you can see into one you can edit. **Share** makes both projects use one extra field, so a later change to its label or options shows in both; you need to be able to edit the extra field. **Copy** gives your project its own extra field with the same key, type and unit, which you can then change freely. An inventory takes extra fields from another inventory, and a setup from another setup, in the same way.
- **Add selected extra fields to a project**, in the action menu of the Extra fields list, shares the extra fields you ticked.
- **Duplicate**, in a row's menu, starts the same extra field for something else, for example subjects instead of sessions.

If two projects set up the same key separately, for example weight in g and in kg, these are two extra fields: each has its own column, filter and export column, named with its unit or its project. Share an extra field with the other project instead to keep one column.

## Merging, renaming and deleting

| Action | Where | What happens |
|:-------|:------|:-------------|
| **Merge into another extra field** | Row menu of the extra field to give up | The values move to the extra field you keep and the other one is removed. Where an entry already has a different value for the one you keep, both stay: the other becomes a free-form field. Extra fields with different units cannot be merged. |
| **Rename key** | Row menu | The key changes and the values stay with the extra field. Import files and scripts need the new key afterwards. Not offered for a standard field. |
| **Delete** | Row menu, or the small cross at the end of its row on the project's page | The column, the filter and the input are removed. The values stay on the entries as free-form fields under the key, and promoting brings them back if you define the field again. On a project's page an extra field that other projects also use is only taken off that project. |

Merge, rename and promote show what will happen before you confirm. Merge and rename need edit access to every project, inventory or setup the extra field belongs to; a merge also needs edit access to the extra field you keep.

## Duplicates, history and recovery

- A duplicate of a session, subject or specimen set starts without what the original holds under Extra fields, values and free-form fields alike, because most of it is a result or status of the original. Tick **Extra fields** on the duplicate page to copy them. A copy made as a plan never takes them. See [Duplication]({{"webinterface/forms/#duplication"|absolute_url}}).
- The values are part of an entry's history. The recent activity feed names the extra fields a change touched, the recover page lists the values a deleted entry held, and recovering the entry restores them. See [Deleted entries]({{"webinterface/deleted-entries/"|absolute_url}}).

## Dashboard widgets

The **Extra fields** group of the **Manage widgets** dialog on the private dashboard offers:

| Widget | Shows |
|:-------|:------|
| **Processing and QC fields** | How far your entries have come, for each yes/no or choice extra field of the categories Processing status and Quality control. Its settings choose the categories. |
| **Extra field values** | The distribution of the values of one extra field. **Add to dashboard** on the page of an extra field adds it for that field. |
| **Due soon** | Equipment and consumable stock whose date extra field, such as Calibration due, falls in the coming week, 30 days or 90 days. |

An entry marked with the standard field **Excluded**, and the recordings and behaviors of an excluded session, are left out of the to-do counts of **Processing and QC fields**. A count in a widget opens the list with the entries it counted.

## Import and export

- **Import tool:** a CSV column named `<entry>__extra_field__<key>` fills that extra field, for example `session__extra_field__nTrials`, and `<entry>__free_form_fields` takes the free-form fields. The downloadable templates list a column for each of your extra fields. In batch entry the **Extra fields** cell opens the same inputs as the form. See [Import tool]({{"webinterface/import-tool/#extra-fields"|absolute_url}}).
- **Exports:** list exports and the project workbook have one column per extra field, and the project data export includes the extra fields themselves with their values. See [Exports and reports]({{"webinterface/exports-and-reports/"|absolute_url}}).

## Permissions

An extra field belongs to its projects (or its inventories or setups) and follows their access.

| You are | You can |
|:--------|:--------|
| Member of one of its projects | See the extra field, its description and the values on the entries you can read. |
| Contributor in one of its projects | Add and edit extra fields, and take your project off a shared one. |
| Contributor in all of its projects | Delete, merge and rename it. |

Filling in a value needs the same access as editing the entry it is on. Everyone who can see an entry sees the labels, units and values of all its extra fields, including those of a project they cannot open. A standard field can be read by everyone who is signed in. On the public portal the Extra fields list shows the extra fields of public projects, inventories and setups, read-only. See [Permissions]({{"datamodel/permissions/"|absolute_url}}).

## API access

Extra fields are read and written through the [`extrafield` endpoint]({{"api/stem/extrafield/"|absolute_url}}). Each entry returns its values in `extra_fields`, by key, and its free-form fields in `free_form_fields`; see the [API documentation]({{"api/"|absolute_url}}) for writing and filtering on them.

## Related

- [Submission forms]({{"webinterface/forms/#extra-fields"|absolute_url}}): the Extra fields section among the other parts of a form
- [List view]({{"webinterface/list-view/"|absolute_url}}): columns, filters and bulk actions
- [Dashboard]({{"webinterface/dashboard/"|absolute_url}}): adding and arranging widgets
- [Expandability]({{"datamodel/expandability/"|absolute_url}}): the other ways the data model grows
- [Projects]({{"datamodel/stem/project/"|absolute_url}}): the entries most extra fields belong to
