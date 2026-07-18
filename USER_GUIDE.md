# Automatic Dimensions — User Guide

A pyRevit extension that places construction-document dimension strings
automatically: stacked exterior strings around the building, and
room-by-room interior dimensions. Rule-based and deterministic — no AI
decides where a dimension goes, and every skipped or failed string is
reported by name.

---

## 1. Requirements

| | |
|---|---|
| Revit | 2026 / 2027 (targets; pyRevit supports 2019+) |
| pyRevit | 6.5.x |
| Engine | IronPython — pyRevit's default. No setup needed. |
| Views | Floor plans (2D) |

## 2. Installation

1. Put the repo folder anywhere on disk (keep `SwichDesign.extension`
   intact — the `lib` folder inside it is required, not optional).
2. In Revit: **pyRevit tab → Settings → Custom Extension Directories →
   Add** the folder that *contains* `SwichDesign.extension` → **Save
   Settings & Reload**.
3. The **Automatic Dimensions** button appears in the
   **pyRevit tab → Drawing Set** panel (it merges into pyRevit's own
   Drawing Set panel rather than adding a new tab).

## 3. Quick start

### Exterior dimensions (3-tier strings around the building)

1. Open a floor plan.
2. **Select the perimeter walls** of the level (crossing selection is
   fine — walls from levels below are filtered out automatically and
   reported). Selection is required: the tool deliberately ignores the
   wall type's Interior/Exterior *Function* parameter, because real
   models rarely set it reliably.
3. Click **Automatic Dimensions**, pick **Exterior**.
4. Leave **Dry run** checked and click **Dimension** — read the report
   (nothing is placed yet).
5. If the report looks right, run again with Dry run unchecked.

You get, per building side (per facing direction):

- **Tier 1** (closest to the wall): wall jogs + door/window openings
- **Tier 2**: wall jogs only
- **Tier 3** (outermost): the overall building length on that side —
  automatically omitted when it would just repeat tier 2

### Interior dimensions (room-driven)

1. The view must have **placed Rooms** — interior mode is driven
   entirely by room boundaries. No selection needed (it is ignored).
2. Click **Automatic Dimensions**, pick **Interior**, dry-run first.

You get, per room:

- **Room lengths** east-west and north-south, placed a quarter of the
  room's depth off a wall (the less cluttered of the two quarter
  lines) — strings never cross a wall of the room.
- **Opening strings** — one per room wall that hosts doors/windows,
  placed just inside the room.
- **Object dimensions** — plumbing fixtures and casework get one
  dimension from their center to the nearest room wall; columns get
  both axes. Duplicate measurements (e.g. stacked shelves sharing one
  position) collapse to a single string.

## 4. The dialog, option by option

| Option | What it does |
|---|---|
| **Dimension: Exterior / Interior** | Picks the mode (see above). |
| **Measure walls to: Face of finish / Face of core (stud)** | What witness lines land on. Core faces are found by *measuring each wall at placement time* (not by guessing layer indices); any wall that cannot be calibrated falls back to its finish face and is named in the notes. |
| **Openings: Centreline / Rough opening (jambs)** | Centreline = classic exterior practice. Rough opening = both sides of the opening, measured to the host wall's actual cut faces (jambs) — the R.O. as built. Applies to both modes. |
| **Exterior strings: First offset** | Distance from the wall face to the *first* dimension line, in paper inches. **Auto (by view scale)** picks a per-scale preset — 1/2" at 1/8"=1'-0", 3/4" at 1/4"=1'-0", up to 1" at 1"=1'-0" — so one saved setting works across sheets. Or type any value (`5/8"`, `0.75`, `1 1/2"`). |
| **Exterior strings: Spacing** | Distance between stacked tiers (default 3/8" paper). |
| **Split sides** | For large plans with several masses/wings. `0` = automatic: a wall joins a farther dimension string only when its witness lines would not cross another selected wall — separate masses get their own strings on their own sides. Enter a distance in feet to *also* split anything dragged farther than that. Single-mass buildings are unaffected either way. |
| **Dry run** | Full report in the pyRevit output window, no model changes. **Always dry-run a new view first.** |
| **Report which wall face each dimension picked** | Diagnostic: lists every candidate face per anchor point and marks the chosen one. Use it when a witness line lands on an unexpected layer. |

All paper distances are multiplied by the view scale, so strings sit at
the same printed distance at any scale.

Choices are remembered between runs in a per-user file
(`%APPDATA%\SwichDesign\autodim_settings.json`) — independent of
pyRevit's own configuration, so they persist even if pyRevit's config
file is broken or relocated.

## 5. Angled buildings

Fully supported. Walls are clustered by direction (long walls decide),
and each direction is dimensioned in its own rotated frame, so an
angled wing gets correctly *measured* strings (not cosine-shortened
projections). A wall that lies on none of the building's directions is
skipped **with a note** — it is never forced onto a wrong axis.

## 6. Reading the report and notes

Every run ends with notes. The important ones:

| Note | Meaning |
|---|---|
| `N selected wall(s) IGNORED - based below this view's level...` | Your crossing selection caught walls from the level below; they were filtered so they cannot hijack witness lines. |
| `Building direction(s): ...` | The detected frame angle(s). An orthogonal building shows `0.0 deg`. |
| `Exterior offsets at 1:N ...` | The resolved first-offset / spacing values for this view — check these in the dry run. |
| `...base snapped X ft outward, location line -> outermost finish face` | The dimension line position was corrected from the wall's location line to its real face. |
| `Core calibration: N wall(s) OK, N fell back to finish faces (ids ...)` | Which walls could not expose a core face; their witness lines use the finish face. |
| `N wall(s) lie on none of the building's directions...` | Genuinely skewed walls, skipped by design. |
| `REVIT SILENTLY DELETED N string(s) at commit` | Revit's failure resolution removed a dimension without raising an error; the affected strings are named. |
| `Settings could not be saved (...)` | The run worked, but your dialog choices could not be written to disk. |
| Dialog status line: `pyRevit's own config file is unreadable...` | Unrelated to this tool (it saves separately) — but pyRevit-wide settings will not persist until pyRevit's `pyRevit_config.ini` is deleted and recreated. |

Cluster labels in the report (`South`, `South 2`, ...) show how a large
plan was split into separate string sets — verify them in the dry run
before placing.

## 7. Limits (v1 scope, stated plainly)

- Floor plans only; basic (straight) walls — curved walls are skipped
  with a note.
- Exterior mode requires manual wall selection (by design — see §3).
- Interior mode requires placed, bounded Rooms.
- Fixture/casework dimensions need the family to expose a
  `Center (Left/Right)` or `Center (Front/Back)` reference; families
  without one are skipped and named in the notes.
- Dimension *style* (tick marks, text size) comes from your active
  DimensionType — the tool places strings, it does not restyle them.

## 8. Running the tests (no Revit needed)

```
python -m unittest discover -s tests -v
```

The geometry rule engine is pure Python and fully unit-tested; the
Revit API layer is exercised through dry runs and live placement.
