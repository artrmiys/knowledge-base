# Excel: workbooks A:G, A:F and A:H

This page covers the Excel block in the upper right corner of the window and the `Connect` button, the three DFL workbook layouts and who writes into which, the XL strip for A:G and A:F workbooks, the A:G panel, how the app finds the floor and what it reads from the name, what happens when rows are inserted into the workbook, and the chain on takeoffs. You need it when the app fills a residential (A:G) or an old (A:F) workbook by itself, and when you need to see which workbook a building is connected to. Since version 3.3, the XL strip by layout since 3.4.

<figure markdown>
  ![The Excel block and the XL strip by workbook layout](../assets/images/ourplanecore/excel-connection.svg)
  <figcaption markdown="span">The chain in the block is grey, amber or green; when some links need a check, orange or red. The XL strip changes its buttons by itself: its own buttons for A:G and A:F workbooks, the COM buttons for A:H, the new `RL` among them.</figcaption>
</figure>

## Three DFL layouts { #layouts }

The app recognises the workbook by the width of the delivered list on the `Detailed Frame List` sheet.

| Layout | Which workbook and where it is | Who writes the numbers |
| --- | --- | --- |
| A:G | the `0.Template 05.23.xlsm` file in the shared Dropbox folder `Office Folder` | the app itself, cell by cell, no macros |
| A:F | the old `1.Template.xls` in the same place: the same rows, one column to the left | the app itself, like A:G |
| A:H (COM) | `TemplateCom.xlsm` in the `programs\templates` folder | the COM buttons of the XL strip and the workbook macros ([Export to Excel](ourplancore-excel.md#xl)) |

Fill a copy of the template saved as a file, not the template itself. Each building has its own workbook. A:F has no existing openings block, no joist table, no framing LFT cells and no opening type column: the app skips those numbers with a note.

## The Excel block in the upper right corner { #block }

The block shows which DFL workbook is open, its layout and whether it is connected to the active building. It reads Excel when you come back to the app window, open a job or click the block. It does not poll Excel on its own.

What the block says:

- `Excel: click to check`: the block has not read Excel yet, click it;
- `Excel: no DFL workbook open`: no workbook is open in Excel;
- `Excel: no DFL workbook recognised`: workbooks are open, but none is a DFL;
- `Excel: Bldng A.xlsm | A:G (not connected)` and the `Connect` button: a workbook is found, not connected to the building;
- `Excel: Bldng A.xlsm | A:G`: the workbook is connected to the active building;
- `... | 12 links`: this many cells are linked to takeoffs;
- `... | 12 links, 1 to check`: one link is waiting to be written, in conflict or broken.

| Chain | What it means | What to do |
| --- | --- | --- |
| grey | no DFL workbook, or it is not recognised | open a copy of the template in Excel, click the block |
| amber | a workbook is found but not connected; or links are waiting to be written (`Pending`) | `Connect`; a closed workbook gets the numbers on ++ctrl+s++ or with `UP` |
| green | the workbook is connected, every linked cell matches its takeoff | nothing |
| orange, red | a cell was edited by hand (`Conflict`) or a link broke (`Broken`); the chain takes the worst state | hover over the block: the workbook path and how many links are in which state. What to do with each: [link states](ourplancore-excel.md#link-states) |

## How to connect a workbook to a building: Connect { #connect }

Why: the app has to know which workbook gets this building's numbers.
You need: a copy of the template open in Excel and saved as a file; the job is not open read-only.

1. Open the building's workbook in Excel and make it active.
2. In OurPlanCore put the [green dot](ourplancore-buildings.md#root) on the building folder. Without a green dot the workbook is connected to the whole job.
3. Click the Excel block: the workbook name, its layout and `(not connected)` appear.
4. Press `Connect`.
5. Read the status: `Excel connected for <building>: Bldng A.xlsm | A:G`. The chain turned green, the `Connect` button is gone.

Result: the building is connected to the workbook, the XL strip shows the buttons for its layout ([below](#strip)). For the next building put the green dot on it, make its workbook active and press `Connect` again.

!!! tip "An A:H workbook connects too"
    `Connect` also works for `TemplateCom.xlsm`: the COM buttons of the XL strip write into the building's connected workbook. Once one building is connected this way, connect the others too: each has its own workbook.

If `Connect` did not work, the status says why:

`Activate the DFL workbook in Excel, then press Connect.`
:   the workbook is not active or several DFL workbooks are open; click in the right workbook and press `Connect` again.

`This building is linked to another workbook (ID). Use Choose moved workbook in the A:G panel.`
:   the building has already written into another workbook. If that workbook was moved or renamed: `XL`, then `Choose moved workbook...`.

`The workbook belongs to another building or PDF.`
:   the workbook already belongs to another building or to a PDF in OurPDF. One workbook, one owner: take your own copy of the template.

## The XL strip by layout { #strip }

By default the XL strip shows the COM buttons (`ALL`, `LG`, `SF`, `WL` ... `ST`) for `TemplateCom.xlsm`. When an A:G or A:F workbook is connected to the active building, the strip shows only its buttons: `XL`, `ALL`, `PG`, `SEL`, `SF`, `WL`, `OP`, `RF`, `GB`, `UP`. Move the green dot to another building and the strip changes with it.

!!! info "In Lite"
    The XL strip, the A:G buttons and `RL` appear after the `Settings > Modules > Excel Strip (XL)` checkbox ([Lite vs full version](ourplancore-lite.md#differences)). The Excel block and `Connect`, the ++ctrl+f++ search and the templates are there right away.

| Button | What it does |
| --- | --- |
| `XL` | opens the A:G panel on the right: workbook, cell preview, rules ([below](#panel)) |
| `ALL` | writes every recognised takeoff of the building and links it to its cell |
| `PG` | writes every section, but only from the open sheet; cells linked from other sheets stay as they were |
| `SEL` | writes only the selection: measurements on the sheet and takeoffs in the tree; the other links stay |
| `SF` | Actual and Plywood areas |
| `WL` | walls by floor and height |
| `OP` | new and existing (Existing) openings by floor |
| `RF` | roof, Hip and Valley, Eve and Rake, pitches |
| `GB` | Gables and Truss heel |
| `UP` | updates the numbers in every linked cell |

The same commands are in the palette ++ctrl+shift+p++: `A:G` opens the panel, `A:G: ALL`, `A:G: PG`, `A:G: SEL` and so on up to `A:G: UP` repeat the buttons. The app does not save the workbook: save it in Excel yourself.

## How to fill an A:G workbook { #fill }

Why: the building's numbers in the workbook in one run, cells linked to takeoffs.
You need: the building is connected (`Connect`), takeoffs are named as in the [Residential template](ourplancore-templates.md), sheets have a scale and floor dots.

1. Put the green dot on the building and look at the block: workbook `A:G`, green chain.
2. Press `ALL` on the XL strip. Fixed one sheet: `PG`. Fixed a couple of takeoffs: select them and press `SEL`.
3. Read the status. If nothing was written, the status names the first reason: `A:G: nothing ready to write: ... (more in the A:G panel)`. The full list is in the A:G panel (`XL`).
4. Check the workbook and save it in Excel.

Result: the building's cells are filled and linked to takeoffs. A linked cell follows its measurement, as with [Link to Excel](ourplancore-excel.md#link). New measurements reach the workbook with the next `ALL`, `PG`, `SEL` or section button; the `Auto Excel` checkbox in the A:G panel writes them right after drawing.

!!! warning "A number typed by hand is not overwritten"
    If you edit a linked cell in Excel by hand, the link becomes `Conflict` (orange) and the app does not write over it. How to decide which number stays: [link states](ourplancore-excel.md#link-states).

## The A:G panel { #panel }

The `XL` button opens the `A:G` tab in the right panel; the cross on the tab closes it.

| What | What it does |
| --- | --- |
| `Building:` | the building the panel works for: the green dot or the whole job |
| `Auto Excel: new / edited measurements` | after drawing, writes the changed sections into the connected workbook; numbers typed by hand are left alone |
| `Soffit frame (eaves)`, `Soffit vent (eaves)` | checkboxes for eaves |
| `Gable:` | size and branch for gable top and btm |
| `Basement main wall height, ft (I22)` | height of the main basement wall |
| `Use active Excel workbook` | connect the open A:G workbook; if there are several, the `Excel: detected templates` window: pick the workbook and press `Link` |
| `Open selected workbook in Excel` | open the connected workbook |
| `Choose moved workbook...` | the workbook was moved or renamed: the app recognises it by its ID |
| `Preview cells` | a `Cell`, `Before`, `After`, `Source` table: what will be written, before writing |
| `Fill and link` | write the previewed cells (a copy of the workbook first) and link them to takeoffs |
| `Update links` | same as `UP` |
| `All Excel links...` | the job's common links window ([All Excel Links](ourplancore-excel.md#link-list)) |
| `DFL: Sheathing / Frame Only...` | a separate window: the wall sheathing system, materials and Frame Only in the connected workbook, with a copy of the workbook first |
| `Rules and cells...` | the `A:G - Rules` window: rules and cell addresses, global or for the job; the `existing` and `demo` folder names are here too |

The window of the `DFL: Sheathing / Frame Only...` button is called `DFL | A:G`.

## Floor and name: what the app reads { #names }

The floor of a measurement is looked up in this order, the first found wins:

1. the end of the name: `2nd ply`, `1st`;
2. the floor folder: `walls/2nd floor walls`, `framing/2nd floor framing`, `shear walls/2nd floor`, `openings/2`;
3. the sheet's W, F or S dot;
4. the sheet name.

Floors the workbook has no block for (3rd, 4th) are skipped with a note and the rest is written. A recognised takeoff without a floor or without a scale stops the write: the app names it. Takeoffs A:G does not read (trims, siding, beams) are listed as skipped and do not stop the write.

Take the names from the Residential template, replacing `x` with the number. This is how A:G recognises them:

| Section | What the name holds | Example |
| --- | --- | --- |
| `SF` | floor area, ply, garage, deck, porch | `1st`, `1st ply`, `2nd`, `2nd ply`, `grge`, `base finished`, `attic ply`, `deck`, `porch`, `open to below` |
| `WL` | wall kind, size, height; without a kind the wall counts as `int` | `ext 2x6 9`, `int 2x4 8`, `ext grge 2x6 9`, `furring 2x4 8` |
| `WL` | storey height and the wall height in brackets | `ext 2x6 10.67 (10.48)`: the bracket height, 10.48, goes to the workbook |
| `OP` | Count points with a size and the type `d`, `gd`, `lv` | `3x6.8`, `3x6.8 d`, `16x7 gd` |
| `RF` | roof by pitch, eaves, lines | `rf 6`, `rf mtl 4`, `overframe 6`, `flat`, `eve 24 main`, `rake 12 main`, `ridge`, `roof to wall`, `hip 6 8`, `valley 6 6` |
| `GB` | gables and truss heel | `gable truss`, `shed`, `truss heel 1.5` |

The bracket height came in 3.4.1: before, such walls were skipped and `SEL` on them wrote nothing. A wall without brackets writes its own number, as before: `ext 2x6 9` writes 9.

Takeoffs from the `existing` and `demo` folders (the phases of the [Existing / Reconstruction](ourplancore-templates.md#phase) template) are reference only: they are not part of the new work, existing openings go to the Existing openings block (A:G only).

## Linked cells and inserted rows { #rows }

- Written cells are linked to takeoffs. A takeoff renamed or moved in the tree: the link follows it.
- Rows inserted or deleted in the workbook: a cell that is already linked moves with its row. A new cell is found by comparing the workbook rows with the clean template.
- If a cell's place is unclear (the rows around it changed), the app does not write that cell and names it in the message. The rest is written.
- `Preview cells` and `Fill and link` check again before writing that the cells have not moved.

!!! note "DFL: Sheathing / Frame Only"
    This command looks for the rows at their places in the clean template. In a workbook with inserted rows, check the result by eye.

## The chain on takeoffs { #chain }

A takeoff whose number sits in an A:G or A:F cell shows a chain icon in the Takeoffs tree, as with `Link to Excel`: grey `Linked`, yellow `Pending`, orange `Conflict`, red `Broken`. Right-click the takeoff, `Excel Link > Go to Cell` shows the cell in Excel. These links are also listed in the `All Excel Links...` window together with the usual ones. What each state means: [Link to Excel](ourplancore-excel.md#link-states).

## Common messages { #errors }

`A:G: nothing ready to write: ...`
:   the status shows the first reason: no floor, no scale, nothing to write. The full list: `XL`, the A:G panel.

`N selected measurement(s) are outside Takeoffs/<building>, the building of this workbook...`
:   for `SEL`, measurements of another building are selected; put the green dot on their building or clear it to take the whole job.

A cell is named in the message and not written
:   the rows around it in the workbook changed, its place is unclear; check the rows or type the number by hand.

A wall did not reach the workbook
:   the name does not follow the pattern (`ext 2x6 9`, `ext 2x6 10.67 (10.48)`) or the size is neither `2x4` nor `2x6`.

3rd floor takeoffs were skipped
:   the A:G workbook has no block for that floor; this is a note, the rest was written.

The strip shows COM buttons, but the workbook is A:G
:   the workbook is not connected to the active building: green dot on the building, then `Connect`.

`Connect` messages about another workbook
:   [see Connect](#connect).

## See also

- [Export to Excel](ourplancore-excel.md): `Excel`, `Value`, `Link to Excel`, `Auto Link`, the XL strip for `TemplateCom.xlsm`, the `RL` button
- [Takeoff templates](ourplancore-templates.md): Residential and Existing / Reconstruction
- [Multiple buildings](ourplancore-buildings.md#excel): a workbook per building
- [How the DFL workbook works](dfl-overview.md), [E-Wood tab in Excel](ewood-tab.md)
