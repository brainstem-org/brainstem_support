---
layout: default
title: Dashboard
parent: Web interface
nav_order: 1
---

# Dashboard
{: .no_toc}

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Overview

The dashboard is the landing page of each portal. It is made of widgets: cards that show your newest records, statistics and activity. You choose which widgets are shown and how they are arranged, and many widgets can be focused on one project, cohort, subject or other entry. Click any item in a widget to open its details page.

Each portal has its own dashboard: the private portal shows the projects you can read and the public portal shows public projects. The index page of each app section (for example the Subjects section) also has its own dashboard with widgets for the models in that section. Each dashboard layout is saved separately.

## Default layout

The private dashboard starts with three columns:

| Column | Widgets |
|--------|---------|
| Left | **Getting started**, **Projects**, **Data storage**, **Consumable statistics** |
| Middle | **Latest changes**, **Subjects**, **Inventories**, **Hardware device statistics** |
| Right | **Subject status**, **Sessions**, **Setups**, **Strain statistics** |

![The dashboard: Getting started, Latest changes and Subject status at the top, then widgets for projects, sessions, subjects, data storage, setups and consumable statistics.]({{site.baseurl}}/assets/images/screenshots/dashboard-overview.png){: width="1440" }
{: .screenshot }
*The dashboard: Getting started, Latest changes and Subject status at the top, then widgets for projects, sessions, subjects, data storage, setups and consumable statistics.*

The public dashboard uses the same layout without **Getting started** and **Latest changes**. When the active projects filter is on, the **Projects** card is titled **Active projects**.

## Managing widgets

The dashboard tools sit in the header, to the right of the page title (on a narrow screen, click the gear icon to show them):

- **Manage widgets** opens a dialog of the same name: "New widgets are added at the top. Widgets with settings can be added more than once." Use **Search widgets…** to find a widget, tick the widgets you want and click **Save**. The dialog counts "N widgets shown." At least one widget must stay selected.
- A widget with settings has an **Add** button in place of a tick box. Each click adds another copy ("New. Its settings open after saving, to choose what it shows."), and the copies already on the dashboard are listed below it; untick one to remove it.
- **Reset layout**, at the bottom of the same dialog, restores the default layout after a confirmation: "Restore the default widget layout? This will replace your current dashboard widgets."
- The active projects switch and **Manage active projects** are also in the tools of the private main dashboard. See [active projects]({{"webinterface/list-view/#active-projects"|absolute_url}}).

To rearrange widgets, drag a widget by its handle to a new position or to another column. Click the **x** of a widget to remove it. Widgets cannot be collapsed. Anonymous visitors to the public portal cannot customise the dashboard.

Printing the dashboard from the browser adds a header with your name, the date and, when the filter is on, "active projects only".

### Widget catalogue
{: .no_toc}

The **Manage widgets** dialog groups the widgets of the main dashboard as follows. Each widget is listed with a line that says what it shows.

| Group | Widgets |
|-------|---------|
| Activity | **Getting started** and **Latest changes** (private portal only), **Most active projects**, **Records per month**, **Recent subject logs**, **Planned sessions and procedures**, **Incomplete records**, **Pending approvals**, **Your pending invitations** |
| Records | The record cards **Projects**, **Subjects**, **Sessions**, **Data storage**, **Inventories** and **Setups** (each shows the count and the five newest entries, with a **View all** link); **Overview**, **Cohort subjects**, **Subject log trend**; **Subject status**, **Records by type**, **Data acquisition types**, **Procedure types**, **Behaviors per setup**, **Inventory status**, **Expiring stock** (stock expiring in the next 30 days), **Publication coverage**, **Your templates** |
| Extra fields | **Processing and QC fields** (how far your entries have come for each yes/no or choice extra field of the categories Processing status and Quality control), **Extra field values** (the distribution of the values of one extra field) and **Due soon** (equipment and consumable stock whose date extra field falls in the coming days); see [Extra fields]({{"webinterface/extra-fields/#dashboard-widgets"|absolute_url}}) |
| Catalog statistics | **Strain statistics**, **Consumable statistics**, **Hardware device statistics** |

**Records by type** and **Behaviors per setup** were called **Module mix** and **Setup utilization** in earlier versions. The widgets of the Extra fields group, and **Overview**, **Cohort subjects**, **Planned sessions and procedures**, **Incomplete records** and **Subject log trend**, are offered on the private portal only.

App dashboards add record cards and statistics for their own models, such as **Collections**, **Procedures**, **Behaviors**, **Data acquisition**, **Equipment**, **Manipulations**, **Procedure log**, **Subject logs**, **Publications**, **Behavioral assays**, **Setup types statistics**, **Anatomical regions statistics** and **Journal statistics**.

## Widget settings and focus

A cog in a widget's header opens its settings. Most statistics and activity widgets, and on the private portal the record cards of subjects, sessions and the other entries of a project, have two settings in common:

| Setting | What it does |
|---------|--------------|
| **Focus on** | "Show only the entries of one of these." Choose one project, cohort, subject, collection, specimen set, inventory or setup; the list offers the kinds that suit the widget, and you can type to search it. The widget then counts only the records of that entry, and its title names it, for example **Subject status · Sleep and memory**. A focused record card lists that entry's newest records, and its **View all** link opens the list filtered to it. **Everything you can see** removes the focus. |
| **Name** | "Shown as the title of this widget. Leave empty for a title that says what it shows." Useful to tell two copies of one widget apart. |

![The settings of the Subject status widget: Focus on and Name.]({{site.baseurl}}/assets/images/screenshots/dashboard-widget-settings.png){: width="1440" }
{: .screenshot }
*The settings of the Subject status widget: Focus on and Name.*

What a focus covers follows from the entry: a project's sessions, subjects and their procedures, a cohort's subjects and what belongs to them, and so on. Records you cannot read are still left out. A focus was chosen on purpose, so your [active projects](#active-projects) do not narrow a focused widget.

Because a widget with settings can be on the dashboard more than once, you can keep, for example, one **Planned sessions and procedures** widget per subject you are working with.

If the entry a widget is focused on is deleted, or you lose access to it, the widget says "The entry this widget was focused on is no longer there for you." and offers **Choose another** and **Remove widget**.

The **Projects**, **Data storage**, **Inventories** and **Setups** cards, the catalog statistics, **Getting started**, **Most active projects**, **Publication coverage**, **Your templates** and the approval and invitation widgets have no settings.

### Widgets about one project, cohort or subject
{: .no_toc}

| Widget | Shows | Settings besides the focus |
|--------|-------|----------------------------|
| **Overview** | What one project, cohort, subject, collection or specimen set holds: tiles with the number of subjects, sessions, procedures and more, what is planned as outlined tiles, and the latest change. It needs a focus: until you choose one it asks you to. | None |
| **Cohort subjects** | Each subject of a cohort or project: its status, how many procedures are done and planned, and its latest session. It needs a focus too. | None |
| **Planned sessions and procedures** | Planned procedures and sessions, and subject checks that fall due, in the coming days. Plans whose date has passed come first, marked **Overdue**. | **Look ahead**: **One week**, **Two weeks** (the default) or **30 days** |
| **Incomplete records** | "Records that may still need something": sessions without a data acquisition, sessions without a subject or specimen set, subjects without a procedure, and data acquisitions without an interface, each with a count and the newest entries. | None |
| **Subject log trend** | One value of the subject logs over time, as a chart with a line per subject (up to six; the legend names each subject with its latest value). | **Value**: Weight, Body condition score, Pain score, Condition and demeanour score, Food amount or Water amount. **Period**: **30 days**, **90 days** (the default), **One year** or **All entries**. **Horizontal axis**: **Time** or **Entry order**, which spaces the values evenly |

Without a focus, the last three show every record you can read, narrowed to your active projects.

### Add to dashboard
{: .no_toc}

The details pages of projects, cohorts, subjects, collections, specimen sets, inventories and setups have an **Add to dashboard** button on the private portal; where the header has no room for it, it sits under **More**. It opens a dialog with the widgets that can focus on that entry: "Widgets about this {kind}, added at the top of your dashboard. Their settings can change later."

- The widgets under **Suggested** start ticked, for example **Overview**, **Planned sessions and procedures**, **Subject status** and **Processing and QC fields** for a project, or **Cohort subjects**, **Planned sessions and procedures** and **Subject log trend** for a cohort.
- The other widgets that can focus on the entry follow in the groups of the widget catalogue.
- A widget that is on your dashboard with this focus already is marked "Already on your dashboard".

Click **Add N widgets**: the chosen widgets are placed at the top of your dashboard, focused on the entry.

![Add to dashboard on a project's page: the suggested widgets are ticked, and the other widgets that can focus on a project follow by group.]({{site.baseurl}}/assets/images/screenshots/dashboard-add-to-dashboard.png){: width="1440" }
{: .screenshot }
*Add to dashboard on a project's page: the suggested widgets are ticked, and the other widgets that can focus on a project follow by group.*

## Getting started checklist

The **Getting started** widget tracks the first steps of a new user under the heading **Complete the lab basics**, with a progress counter (for example "3/9 done"):

1. **Collaborate**: join or create a group, and invite your first teammate.
2. **Prepare your environment**: add your first setup, behavioral assay, inventory and data storage.
3. **Structure your work**: create your first project, add your first subject and create your first session.

Each step links to the page where it is done and is ticked off automatically. Remove the widget once you no longer need it.

## Latest changes

The **Latest changes** widget lists recent changes across the projects you can read, up to 30 rows. Switch between **All** and **Other** to hide your own changes. For a longer, filterable feed use the Recent Activity view described below.

## Recent activity

Click the clock icon in the header (on mobile: **Tools** → **Recent activity**) to open the **Recent Activity** dialog. It lists the changes you are allowed to see, 50 at a time, with a **Load More** button. Each card shows the record type and a link to the entry, when it was created or updated, who made the change, a **New** or **Changed** tag and a **Changes:** summary of up to six fields.

![Recent Activity, here showing My Changes: changes across your projects, filtered by who, when, kind of record and kind of change.]({{site.baseurl}}/assets/images/screenshots/dashboard-recent-activity.png){: width="1440" }
{: .screenshot }
*Recent Activity, here showing My Changes: changes across your projects, filtered by who, when, kind of record and kind of change.*

Filters at the top of the dialog:

| Control | Options |
|---------|---------|
| Search | Free text search of the activities (**Reset all filters** clears everything) |
| **Show:** | **All**, **My Changes**, **Others** |
| Period | **All Time**, **Today**, **7 Days**, **30 Days** |
| **Active Projects Only** | Limit the feed to your active projects |
| **Activity:** | **All**, **Created**, **Changed** |
| Record type | **All**, **Projects**, **Subjects**, **Specimen sets**, **Sessions**, **Personal attributes**, **Shared resources**, **Templates**, each with tags for the individual models |
| **View:** | List or grid |

## Statistics and caching

Statistics widgets count the records you can read: in the private portal the projects you have access to (narrowed by your active projects), in the public portal the public projects. Hover over a widget title to see how fresh it is; most widgets show "cached, updates every 5 min", "10 min" or "30 min". There is no manual refresh button. The record cards and **Subject status** are always live.

Statistics count performed records only; planned records are left out (see [Planning]({{"webinterface/planning/"|absolute_url}})). Planned work has its own places: the outlined tiles of **Overview**, the planned procedures in **Cohort subjects**, and **Planned sessions and procedures**.

## Active projects

When you turn on the active projects filter, the dashboard widgets, list views, form choices and the recent activity feed are narrowed to the projects you marked as active. The switch and the **Manage active projects** dialog are described on the [list view page]({{"webinterface/list-view/#active-projects"|absolute_url}}).

## Related

- [List view]({{"webinterface/list-view/#active-projects"|absolute_url}}): the active projects switch and dialog that also narrow the dashboard
- [Single entry view]({{"webinterface/single-entry-view/"|absolute_url}}): the details page a widget item opens
- [Extra fields]({{"webinterface/extra-fields/#dashboard-widgets"|absolute_url}}): the widgets that follow processing status, quality control and due dates
- [Planning]({{"webinterface/planning/"|absolute_url}}): why planned records are left out of the statistics
- [Projects]({{"datamodel/stem/project/"|absolute_url}}): the entries behind the **Projects** widget and the active projects filter
- [Get started]({{"tutorials/get_started/"|absolute_url}}): the steps the **Getting started** checklist tracks
