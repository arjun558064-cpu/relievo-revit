# Relievo for Revit

**An AI agent that works inside Revit.** You say what you need ("make the sheet set for these panels", "tag every door
on level 2", "why is this model slow") and it does the work in the model you have open, through 430+ purpose-built
tools, one undo per change.

Revit 2022 · 2024 · 2025 · 2026 · 2027 &nbsp;|&nbsp; latest release **1.0.3** &nbsp;|&nbsp;
[download](https://relievo-site.relievo.workers.dev/) &nbsp;|&nbsp; closed source

<!-- HERO GIF: "make sheet A-501 for this panel" → views placed, dimensioned, titled, 15 s, anonymised model -->

---

## A real job, start to finish

A GRC shop-drawing sheet, built from the live model until it matches the client's PDF:

| Step | What the agent does | Tools it reaches for |
|---|---|---|
| 1 | reads the PDF sheet and lists every part on it | `capture_sheet`, `sheet_report` |
| 2 | makes the sheet on the right title block | `create_sheet`, `fill_title_block` |
| 3 | builds the views: sections through the panel, a locked 3D detail, a callout | `create_section_through`, `create_3d_view`, `create_callout`, `set_crop` |
| 4 | places and aligns them at the scale the sheet needs | `choose_scale`, `place_view_on_sheet`, `align_viewports` |
| 5 | dimensions real model faces, tags the parts | `create_dimension`, `tag_elements` |
| 6 | compares its sheet with the PDF, side by side | `capture_before_after`, `check_sheet` |
| 7 | where the model is wrong, fixes the family, not the drawing | `make_fabrication_family`, `reload_family` |
| 8 | revision cloud, save, report what changed | `create_revision_cloud`, `save_document`, `get_changes` |

Used this way on the H2 GRC Canopy, H2 GRC Columns and D1 All-Day-Dining packages, and on the Wynn Al Marjan Island GRC façade in the UAE.

## What's inside (431 tools in the newest build; areas below counted on the 426-tool November build)

| Area | Tools | Examples |
|---|---:|---|
| Views and navigation | 68 | sections through anything, locked 3D, callouts, filters, isolate, view templates, crop outlines |
| Query and measure | 62 | find by parameter / name / box / room, nearest elements, line of sight, MEP and structural lists |
| Modelling | 51 | walls from an outline, floors, roofs, stairs, curtain walls, ducts, pipes, openings, panels along a curve |
| Agent, safety and memory | 48 | dry runs, verified batches, undo / redo, progress, lessons, a saved-tool library, C# scripting with API search |
| Sheets and documentation | 40 | sheet sets in bulk, title blocks, viewport alignment, schedules, legends, keynotes, sheet rule checks |
| Annotation and dimensions | 26 | tag all in view, dimension grids and levels, spot elevations, fill patterns, text and dimension types |
| Families | 26 | load / reload, types in bulk, sweeps, blends, revolves, fabrication families |
| Coordination and multi-model | 25 | clashes, gap checks, shared coordinates, links, compare two models, sync with central, run over many files |
| Editing | 24 | move, copy, align, trim / extend, mirror, phase, and delete only what the agent itself created |
| CAD and PDF to Revit | 15 | DWG layers to walls, floors, columns and family instances; PDF underlays |
| Model health | 10 | warnings by type, duplicates, unjoined walls, unenclosed rooms, purgeable count, one-page health report |
| Output | 10 | PDF, DWG, IFC, NWC, images, sheet sets |
| Data | 8 | parameters to and from CSV / Excel with a preview first, shared and project parameters |
| Seeing | 7 | captures with element ids, before / after, orbit, fly-through, so the agent checks its own work |
| Dynamo | 6 | open a graph, set inputs, run it, read the outputs |

<details>
<summary><b>Built to be trusted on a live model</b></summary>

- **One undo per change.** Every write runs in one Revit transaction; one Ctrl+Z takes it back.
- **Preview first.** `dry_run` and `verified_batch` show what would change before anything does.
- **It only deletes what it made.** Deletes go through a ledger of elements the agent created; it never deletes by guessing.
- **A crash guard.** Before a script runs, its compiled code is read; a whole-model scan that would take Revit down is refused, with the safe way to write it.
- **It knows which model it's in.** Two open models with the same name are refused instead of guessed.
- **It says why it's stuck.** If a Revit dialog is blocking the call, the agent is told which one.
- **Crash evidence.** Each risky call is written down before it starts; if Revit ever dies, the cause is on disk.
- **It learns.** When a step fails and then works, it writes a lesson and reads it next time.
- **A backup before anything big.** A call judged big first copies the open model (kept on its own ledger, restorable beside the model).
- **Teach.** It reads Revit's own journal of what *you* did and turns that stretch of work into steps it can run again.
</details>

<details>
<summary><b>Releases</b></summary>

| Version | Date | What changed |
|---|---|---|
| 1.0.3 | 2026-10-28 | crash guard for whole-model scripts; Revit crash reported within seconds; the panel recovers itself if its browser fails |
| 1.0.2 | 2026-10-28 | pictures pasted into the panel chat reach the agent |
| 1.0.1 | 2026-10-28 | field data uploads fixed; the panel chat is bound to its own Revit |
| 1.0.0 | 2026-10-27 | first public release |
</details>

## Part of Relievo

Relievo also runs inside [AutoCAD](https://github.com/arjun558064-cpu/relievo-autocad),
[Rhino](https://github.com/arjun558064-cpu/relievo-rhino) and [Tekla](https://github.com/arjun558064-cpu/relievo-tekla),
on one shared platform, and can be followed from a phone with [Relievo Remote](https://github.com/arjun558064-cpu/relievo-remote-app).

---

© 2026 T.D. Arjun. All rights reserved. This repository holds documentation only; the source is private.
Built by [T.D. Arjun](https://github.com/arjun558064-cpu).
