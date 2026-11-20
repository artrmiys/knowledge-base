# Takeoff templates: Residential and Reconstruction

This page covers the `Templates` tab with ready takeoffs that already have a name, color, measurement type and folder; the built-in `Residential` and `Existing / Reconstruction` sets; how a template takeoff goes into the floor folder of the sheet dot by itself; how to bring takeoffs that landed in the general folder back into floor folders. You need it when a building is measured with a standard set of takeoffs (residential, an A:G workbook) and you do not want to type the names by hand. Since version 3.2, the same in Lite.

<figure markdown>
  ![A template takeoff follows the sheet dot](../assets/images/ourplanecore/template-routing.svg)
  <figcaption markdown="span">The preset knows its folder, the sheet dot gives the floor. `ext 2x6 x` on a sheet with dot W 2 goes to `walls/2nd floor walls`, `joists x` with dot F 3 to `framing/3rd floor framing/joists`.</figcaption>
</figure>

## The Templates tab: reference { #panel }

The tab sits next to `Takeoffs` and `Estimating`. The `Takeoff Templates` module shows it; the module is on by default.

| What | Where | What it does |
| --- | --- | --- |
| `Template:` | top of the tab | picks the set: `Default`, `Residential`, `Existing / Reconstruction` and your own sets |
| `Create` | next to `Template:` | creates a takeoff from the selected preset |
| double-click a preset, right-click `Create New Takeoff` | preset tree | same as `Create` |
| `Phase:` `New`, `Existing`, `Demo` | row under `Template:`, only in the `Existing / Reconstruction` set | where new takeoffs go: the usual folders, the `existing` or the `demo` folder ([below](#phase)) |
| right-click `Destination Folder...` | preset | the preset's own folder ([below](#destination)) |
| right-click `Joist Area` | Area preset | the new takeoff will be a J Area with the usual joist settings |
| preset tooltip | hover over the preset | `Destination:` the preset folder or `template folder` |
| `Edit` | expandable block at the bottom | `New`, `Rename`, `Delete` for sets; `Folder`, `Line`, `Area`, `Count`, `Edit`, `Dup`, `Del`, `Reset` for presets; `Global`, `Job`, `Clear` for saving ([editing presets](ourplancore-extras-other.md#templates)) |

## Sets { #sets }

| Set | What is inside | When to use it |
| --- | --- | --- |
| `Default` | the app's previous set | as before |
| `Residential` | 77 takeoffs from OurPDF with OurPlanCore folders: areas in `sqfts`, walls in `walls/<floor>`, gables in `gables/...`, eaves in `eves rakes`, roof lines in `roof lines`, `parapets`, `trussheel`, framing in `framing/<floor>/details`, `beams`, `headers`, `posts`, `joists` | a residential building, an A:G workbook ([Excel A:G, A:F, A:H](ourplancore-excel-ag.md)) |
| `Existing / Reconstruction` | the same set plus the `Phase:` row | reconstruction: what stands, what is demolished, what is new |

A deleted `Residential` does not come back by itself. `Reset` in the `Edit` block restores the built-in tree of the selected set.

??? note "All Residential takeoffs"
    | Folder | Takeoffs |
    | --- | --- |
    | `sqfts` | `1st`, `1st ply`, `2nd`, `2nd ply`, `3rd`, `3rd ply`, `base`, `base finished`, `grge`, `attic finished`, `attic ply`, `deck`, `porch`, `blcny`, `pergola`, `carport`, `clubhouse`, `pool house`, `open to below`, `dead attic`, `rf x`, `rf mtl x`, `overframe x`, `flat` |
    | `walls/<floor>` | `ext 2x6 x`, `ext 2x4 x`, `ext 2x8 x`, `ext 2x10 x`, `ext grge 2x6 x`, `ext grge 2x4 x`, `int grge 2x6 x`, `int grge 2x4 x`, `2x4 x`, `2x6 x`, `2x8 x`, `2x10 x`, `2x4 half`, `2x6 half`, `furring 2x6 x`, `furring 2x4 x`, `dem 2x6 x`, `dem 2x4 x`, `cor 2x6 x`, `cor 2x4 x`, `shaft x`, `corners` points |
    | `gables/...` | `gable x`, `gable 2x4 x`, `dormer 2x6 x`, `dormer 2x4 x` in `gable stick`; `gable truss` in `gable trusses`; `shed`, `shed top`, `shed btm` in `shed irregular` |
    | `eves rakes` | `eve x main` in `eves`, `rake x main` in `rakes`, `return x main` |
    | `roof lines` | `ridge`, `hip x x`, `valley x x`, `roof to wall` |
    | `parapets`, `trussheel` | `prpt x x x`; `eve heel x`, `truss heel x` |
    | `framing/<floor>/...` | in `details`: `Blocking`, `Blocking for Drywall`, `Blocking for Trusses`, `Ribbon Board`, `Rim Board`, `Ledger`, `1x3 Cross Blocking`, `Plate`, `Frame`; `beam x` in `beams`, `header x` in `headers`, `post x` points in `posts`, J Area `joists x` in `joists` |

## How to create a takeoff from a template { #create }

Why: a takeoff with the right name, color and folder in two clicks.
You need: a scale on the sheet; for walls and framing a W, F or S dot of the right floor; with several buildings, the green dot on the right building.

1. Open the sheet and check the status bar: `Route: W 2nd floor`.
2. Open the `Templates` tab and pick a set in `Template:`, for example `Residential`.
3. Double-click a preset, for example `ext 2x6 x`. Or select it and press `Create`.
4. In the `Create Takeoff From Template` window replace `x` in the name with the number from the drawing: `ext 2x6 x` becomes `ext 2x6 9`, `rf x` becomes `rf 6`. Under the name you can see where the takeoff will go.
5. Press OK and draw: the tool is already on (Line for walls, J Area for `joists x`, Count for points).

Result: the status bar shows `Template created: ext 2x6 9. Target: Takeoffs/walls/2nd floor walls.`, the takeoff is active, `Space` (Record) continues it.

If the sheet has no scale, the takeoff is created but the tool does not start (except Count): set the scale with `S`, select the takeoff and press `Space`.

## Where a template takeoff goes { #routing }

Checked top to bottom, the first rule that fits wins:

1. **Sheet with a U dot.** Any takeoff goes to the building's `units`, like a normal measurement.
2. **The preset's own folder** (`Destination Folder...`), if it is set. The floor in it comes from the sheet dot.
3. **Name rules** (`Settings > Takeoff Name Routing`), as for a normal takeoff: `eve`, `rake`, `gable`, `prpt`.
4. **W, F or S dot.** A preset from the `walls`, `framing` and `shear walls` folders goes to the dot's floor folder. Presets from other folders (`sqfts`, `gables`, `eves rakes`, `roof lines`) stay in their folder, inside the building. The app creates missing folders.
5. **Sheet without a dot.** A preset without a floor (areas, roof) goes, as before, to its folder if it exists in the tree, otherwise to the Takeoffs root. A preset with a floor folder (walls, framing) is not created: the app asks you to set the dot.

| Preset | Sheet dot | Where it goes |
| --- | --- | --- |
| `ext 2x6 x` | W 2 | `walls/2nd floor walls` |
| `joists x` | F 3 | `framing/3rd floor framing/joists` |
| `beam x` | F 1 | `framing/1st floor framing/beams` |
| `rf x` | W 2 | `sqfts` |
| `eve x main` | any but U | `eves rakes/eves` |
| any | U | `units` |
| `ext 2x6 x` | no floor dot | not created, the app asks for the dot |

The folder counts from the building with the green dot; without it, from the Takeoffs root. The usual dot and name rules: [Names and auto-routing](takeoff-naming.md).

## A preset's own folder: Destination Folder { #destination }

Why: a preset always goes to the folder you want, for example siding to `roof misc/siding`.

1. Right-click the preset and choose `Destination Folder...`. The `Template Destination: <preset>` window opens.
2. Type a folder inside the building: `walls/{wallsFloor}`, `framing/{framingFloor}/beams`, `roof misc/siding`. The floor placeholders `{wallsFloor}`, `{framingFloor}`, `{shearFloor}`, `{openingsFloor}`, `{level}` take the floor from the sheet's W, F or S dot.
3. Press OK. An empty field returns the template folder.

Result: the preset tooltip shows `Destination: Takeoffs/roof misc/siding`. The edit is saved right away: into this job's set if it was saved with the `Job` button, otherwise for every job.

## Existing / Reconstruction: what stands, what is demolished { #phase }

Why: in a reconstruction, keep the existing work and the demolition apart from the new work ([Reconstruction](../work-types/reconstruction.md)).

1. Pick the `Existing / Reconstruction` set in `Template:`. The `Phase:` row appears under it.
2. Press `Existing` (what already stands) or `Demo` (what is demolished). `New` means new work.
3. Create takeoffs as usual.

Result: with `Existing` a wall with dot W 1 goes to the building's `existing/walls/1st floor walls`, with `Demo` to `demo/walls/1st floor walls`, with `New` to the usual `walls/1st floor walls`. Status `Template phase: Existing.`

!!! warning "The phase goes back to New"
    When a job is opened the phase is `New` again. Before a new takeoff, check which button is pressed in the `Phase:` row.

In an A:G workbook, takeoffs from the `existing` and `demo` folders are reference only: they are not part of the new work, existing openings go to the Existing openings block ([Excel A:G](ourplancore-excel-ag.md#names)).

## Forgot the dot: paste by route { #paste-route }

Why: the sheet dot was not set, and the takeoffs landed in the general folder (the Takeoffs root or directly in the building folder). A paste puts them back into floor folders. Since version 3.2.

1. Select those measurements on the sheet (`E`, a box) and press ++ctrl+c++.
2. Give the sheet the W, F or S dot of the right floor.
3. Press ++ctrl+v++, check `Paste in place (same position as copied)` and choose **New takeoffs**.
4. Check the tree: the new takeoffs sit in the floor folders, as if they had been drawn on this sheet. Name rules first, then the sheet dot.
5. Delete the old takeoffs from the general folder, otherwise the number is doubled.

Result: the takeoffs are in the floor folders. Copies from ordinary folders are pasted by the previous rule: subfolders are kept, the floor changes ([copying](ourplancore-takeoffs.md#copy)).

## Common messages { #errors }

`'<preset>' goes to a floor folder. Set this sheet's W, F or S routing dot first.`
:   the sheet has no floor dot and the preset goes to a floor folder; set the dot ([sheet dots](ourplancore-pages.md#set-dot)).

`Select a template preset item first.`, `Select a template preset item, not a folder.`
:   a template folder or nothing is selected; select a preset.

`Open or create a job before creating a takeoff from a template.`
:   no job is open.

The takeoff landed in the Takeoffs root
:   the sheet has no dot and the template folder is not in the tree; set the dot or give the preset a `Destination Folder...`.

After OK the tool did not start
:   the sheet has no scale; set it with `S`, select the takeoff and press `Space`.

The takeoff landed in `existing` or `demo`
:   the wrong button is pressed in the `Phase:` row; drag the takeoff to the right folder and press `New`.

## See also

- [Takeoffs tree](ourplancore-takeoffs.md): new takeoff, Record, copying
- [Names and auto-routing](takeoff-naming.md), [Routing and rules](ourplancore-routing.md)
- [Excel: workbooks A:G, A:F and A:H](ourplancore-excel-ag.md): which names an A:G workbook reads
- [Multiple buildings](ourplancore-buildings.md): the green dot
- [Other: editing presets](ourplancore-extras-other.md#templates)
