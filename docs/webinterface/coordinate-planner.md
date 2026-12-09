---
layout: default
title: Coordinate planner
parent: Assistants and references
grand_parent: Web interface
nav_order: 3
---

# Coordinate planner
{: .no_toc}

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## Overview

The coordinate planner is a scratch pad for a surgery that has not happened yet. You enter coordinates, or click where the tip should end, and the planner draws the track in the atlas and names the region the tip lands in. Change a value and the picture follows, so you can try entry points and angles until the track passes where you want it.

"Nothing on this page is saved." When a plan is right, you copy its coordinates or open the procedure form with the plan filled in as a planned procedure.

The planner uses the same atlases and the same drawing as the coordinate viewer of a saved procedure (see [Atlases and coordinates]({{"webinterface/atlases-and-coordinates/#view-coordinates"|absolute_url}})). It is available where the site has the coordinate viewer enabled.

![The coordinate planner with a silicon probe planned in the mouse atlas: the position entered on the left, the track in the three planes, the regions along the track on the right, and the region the tip lands in (Field CA1) above Copy coordinates and Create planned procedure.]({{site.baseurl}}/assets/images/screenshots/coordinate-planner.png){: width="1440" }
{: .screenshot }
*The coordinate planner with a silicon probe planned in the mouse atlas: the position entered on the left, the track in the three planes, the regions along the track on the right, and the region the tip lands in (Field CA1) above Copy coordinates and Create planned procedure.*

## Opening the planner

- **Tools** menu → **Coordinate planner** opens the planner in a dialog over the page you are on. **Open full page** in the dialog's header opens it in a new tab and carries over what you entered. On a narrow screen the menu entry opens the full page directly.
- **Plan a new implant**, in the coordinate viewer of a subject's procedures, opens the planner for that subject, full screen in a new tab.

Opened for a subject, the planner is headed **Planning for** with the subject's name, uses the subject's species, and lists the subject's **Recorded procedures** so you can plan next to what is already implanted (see [Planning for a subject](#planning-for-a-subject)).

## Entering a plan

The form beside the atlas is filled in from top to bottom. The atlas redraws shortly after each change.

| Field | What to choose or enter |
|-------|-------------------------|
| **Species** | The species to plan for. A first visit starts on mouse; afterwards the planner opens on the species you used last. Fixed when you plan for a subject. |
| **Atlas** | One of the atlases with a viewer for that species. Shown as plain text when there is only one. |
| **Coordinates entered as** | The coordinate system of the values you type, limited to the systems this atlas can place. For a system that depends on a skull landmark, a line below names the landmark the values are measured from. |
| **Go to brain region** | Type a region's name or acronym, "e.g. CA1", to move the crosshair to that region in the atlas. **Put the tip here** then places the plan at the crosshair. A region that exists on both sides is found on the side the crosshair is on. |
| **Position** | The position fields of the chosen system, with the same help as on the procedure form: AP, ML and DV for an absolute system, AP, ML and depth for a surface system, X, Y and Z for an atlas system. |
| **Angles** | The angle fields of the chosen system, when it has any. |
| **Draw as** | What to draw along the track: **Track only**, **Silicon probe**, **Optic fiber**, **Virus injection** or **Burr hole**. |

Once the position is complete, **Tip lands in** names the region at the tip, with its colour in the atlas, or says "Outside annotated regions". When the atlas has a warning about how the position was placed, it is shown below.

The coordinate systems and their fields are described on the [Coordinates]({{"datamodel/schemas/coordinates/"|absolute_url}}) page.

### Place by clicking
{: .no_toc}

**Place by clicking** lets you point at the target instead of typing it. Click the button (it reads "Placing: click a slice"), then "Click a slice where the tip should end. The angles stay as entered." The position fields are filled in from the click. The button is off until you switch it on, so looking around in the atlas never moves a plan by accident, and it is available once the atlas is shown.

A click the tip cannot reach, outside the brain or the atlas, leaves the plan where it was.

### Sizing the device
{: .no_toc}

For three of the **Draw as** choices you can give the device its real size, so the picture shows what it occupies:

| Draw as | Fields |
|---------|--------|
| **Silicon probe** | **Probe from the catalogue** (type at least two letters of a design's name), **Shanks** (1 to 32) and **Shank spacing** in µm. Choosing a catalogue probe fills in the shanks and spacing, which stay editable. The entered position is the middle of the row of shanks. |
| **Optic fiber** | **Fiber from the catalogue** and **Diameter** in µm. |
| **Virus injection** | **Volume** in nL or µL. |

The sizes are used for the drawing only. They are not saved and are not carried over to a procedure.

### Atlases without a coordinate system of their own
{: .no_toc}

Some atlases, such as the developmental atlases, have no stereotaxic system yet. The planner offers them with **Atlas XYZ in millimetres from the atlas origin**. A plan made this way can be copied but not turned into a procedure: "Positions in this atlas's own XYZ cannot be saved to a procedure yet. Copy the coordinates instead."

## The atlas view

The atlas beside the form is the coordinate viewer, with the same views (**3D**, **All planes**, **Coronal**, **Sagittal**, **Horizontal**), overlays and readouts as for a saved procedure. The planner opens on the three plane views. Useful while planning:

- **Track regions**: the regions along the track as a coloured bar beside the atlas, with millimetre marks for depth below the brain surface. Click a region to move the crosshair to that stretch of the track.
- **Highlight regions**: draw only the regions you pick, each in its atlas colour, as see-through surfaces in 3D.
- **Landmarks**: mark the skull landmarks the coordinates are measured from.
- **Save the picture**: download the view as an image or a PDF, for a surgery sheet or a lab meeting.

The controls shared with the viewer are listed under [The coordinate viewer]({{"webinterface/atlases-and-coordinates/#the-coordinate-viewer"|absolute_url}}).

## Planning for a subject

Opened for a subject, the planner shows what the subject already carries:

- **Recorded procedures** lists the subject's recorded procedures. Those the atlas can place are drawn together with the plan: recorded items that are not in focus are drawn fainter, the plan never is.
- **Start the new plan from these coordinates**, on a recorded procedure, copies its coordinate system, values and device into the plan: "Change the values to try another position." Use it to plan the second hemisphere, or a second probe beside the first.
- The plan starts in the coordinate system of the subject's latest recorded procedure that the atlas can place.
- **Centre on plan**, beside **New plan**, moves the view back to the plan.

You see only the procedures you may read.

## Using a plan

| Button | What it does |
|--------|--------------|
| **Copy coordinates** | Copies one line with the coordinate system, each value with its unit and the atlas with its version, to paste into a protocol or a message. |
| **Create planned procedure** | "Opens the procedure form in a new tab with this plan filled in": the coordinate system, the values, the procedure type chosen under **Draw as**, the status *Planned* and, when you planned for a subject, the subject. Without a subject, "choose the subject there". |

Both are available once a position is entered. The procedure is created only when you save that form; until then nothing is recorded. "The probe, fiber or volume chosen here is not carried over; add it on that form", on its **Materials** tab.

After the surgery, open the planned procedure, correct the coordinates to what was done and click **Mark as performed** (see [Planning]({{"webinterface/planning/"|absolute_url}})). For an implant, that is the moment its experimental interface is created.

## What the planner does not do

- It saves nothing: closing the dialog or the tab discards the plan. Copy the coordinates or create the planned procedure first.
- It does not measure your animal. The atlas is an average brain, so a placement is an estimate (see [How stereotaxic coordinates are placed in an atlas]({{"webinterface/atlases-and-coordinates/#how-stereotaxic-coordinates-are-placed-in-an-atlas"|absolute_url}})).
- It does not reserve stock or record materials.

## Related

- [Atlases and coordinates]({{"webinterface/atlases-and-coordinates/"|absolute_url}}): the atlases with a viewer, how stereotaxic coordinates are placed in an atlas, and the coordinate viewer
- [Coordinates]({{"datamodel/schemas/coordinates/"|absolute_url}}): every coordinate system with its fields and conventions
- [Planning]({{"webinterface/planning/"|absolute_url}}): planned procedures and **Mark as performed**
- [Probe catalog]({{"webinterface/probe-catalog/"|absolute_url}}): the probe and fiber designs the planner looks up
- [Procedures]({{"datamodel/modules/procedure/"|absolute_url}}): what a procedure records
