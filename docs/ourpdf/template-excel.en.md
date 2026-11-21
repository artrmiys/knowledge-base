# Template and Excel A:G, A:F

This page covers the Template panel with ready measuring tools, how measurements write themselves into a DFL workbook of the A:G or A:F layout and stay linked, the XL strip and the W and OP dots, which names go where, how A:F differs from A:G, and DFL Tools. The panel, the A:G workbook and DFL Tools came in version 1.1, the A:F workbook in 1.1.0.

This is not the same as [Excel link](excel-link.md): there the number of one legend row sits in one cell you choose, in any workbook. Here the app spreads all measurements over the template cells by itself. The same in OurPlanCore is described on the page [Workbooks A:G, A:F, A:H](../reference/ourplancore-excel-ag.md).

<figure markdown>
  ![A measurement goes into a cell of an A:G or A:F workbook](../assets/images/ourpdf/ag-af-cells.svg)
  <figcaption markdown="span">The app recognises the layout by the workbook cells. In A:F everything sits in the same rows as in A:G, one column to the left; new openings go to M, N, O.</figcaption>
</figure>

## Which workbooks fit { #layouts }

| Layout | Which workbook | What OurPDF does |
| --- | --- | --- |
| A:G | the `0.Template 05.23.xlsm` file, `Detailed Frame List` sheet | fills and links |
| A:F | the old `1.Template.xls`: the same rows one column to the left | fills and links, since 1.1.0 |
| A:H (COM) | `TemplateCom.xlsm` | recognises it but does not fill it: OurPlanCore fills this workbook |
| other DFL workbooks | | does not fill |

The layout is recognised by the workbook cells, not by the file name. Fill a copy of the template, not the template itself.

## The Template panel { #template }

Ready measuring tools with name, color and folder, like the takeoff tree in OurPlanCore. The `Template` button is on the right rail, next to the legend and takeoffs.

| What | What it does |
| --- | --- |
| library (list at the top) | `Residential` or `Existing / Reconstruction` |
| `Floor` | the floor of the current sheet, once per sheet. It decides the folder of new measurements and the Excel block. Without Floor, tools that need a floor do not start drawing |
| tree and search | click a tool or search by words; the cross clears the search |
| `...` next to `Start` | color, type and folder of the tool |
| quick input line at the bottom | the measurement name: `x` is replaced with a height or pitch, then ++enter++ or `Start` |
| line under the input | the folder the measurement goes to, and the Excel link: `Linked`, `Not linked` (the template has no cell for this name) or `Reference only` (existing and demo) |

### How to measure with the panel { #measure }

Why: a measurement with the right name, color and folder that reaches the right workbook cell by itself.

1. Press `Template` on the right rail and pick a library, for example `Residential`.
2. Pick `Floor` for this sheet, for example `second`.
3. Click a tool in the tree or find it with the search: `ext 2x6 x`, `gable x`.
4. In the line at the bottom replace `x` with the number: `ext 2x6 x` becomes `ext 2x6 9`, `gable x` becomes `gable 12`. Until `x` is replaced the measurement does not start.
5. Press ++enter++ or `Start` and measure as usual. Space stops and continues the same takeoff.

Result: the measurement went to its folder, the line under the input shows `Linked` if the template has a cell for this name.

`Existing / Reconstruction` repeats Residential and adds the phase new, existing, demo. Only new quantities go to Excel, existing and demo stay as reference (`Reference only`).

### Context / Excel { #context }

| Field | What it does |
| --- | --- |
| `Building / structure` | the root folder of new measurements; empty means the common root |
| `Current sheet category` | walls, framing, units, shear or empty: takes part in choosing the folder of new measurements |
| `Excel`, `Auto Excel` | `Excel` finds open A:G and A:F workbooks and links the chosen one. `Auto Excel` writes every new measurement into the workbook by itself |
| `DFL: Sheathing / Frame Only` | the DFL Tools window ([below](#dfl-tools)) |

??? note "Edit templates"
    The `Edit templates` section of the same panel: folders and tools (Line, Area, Count, Joists), edit, delete, order with arrows, a new set, color and folder rules with Reset, import and export, `From OurPlanCore...` (read only). The `Edit only this PDF` checkbox keeps the edits in this file, `Use global defaults` returns the shared settings. Editing the library does not move measurements already drawn. The fixed `bft` color beats the other rules; repeating names get contrasting colors, a color chosen by hand is kept.

## How to fill an A:G or A:F workbook { #fill }

Why: the numbers of all measurements in the template cells, and they follow the measurements by themselves.
You need: a copy of an A:G or A:F template open in Excel; sheets with a scale; measurements named as in the Residential library.

1. **Workbook.** Open a copy of the template in Excel and press `XL` on the strip to the left of the legend. The app finds the open template and binds it to this PDF. If several templates are open, it asks which one to take; if the PDF is already linked to one of them, there is no question. The `Excel` button in the Template panel does the same.
2. **Check the status bar**: `Excel: A:G | <file>` or `Excel: A:F | <file>`. This shows which layout the app recognised.
3. **Floors.** Give the sheet its floor with the W dots at the bottom of the legend. Windows: select them or press `All openings`, then the OP dot of the right floor. `Existing` moves the selected openings into the existing blocks (A:G only).
4. **Writing.** With `Auto Excel` on, every new measurement goes to its block by itself. By hand, use the strip buttons ([below](#strip)).
5. **Saving.** Save Excel yourself, in OurPDF ++ctrl+s++. The links are kept inside both files; after a rename or a move to other folders they are found again when both files are open.

Result: the numbers sit in the template cells and are linked to the measurements. Change a measurement and the number in the workbook updates. Writing again does not double the quantity.

### The XL strip { #strip }

The strip sits to the left of the legend, the W and OP dots under the legend.

| Button | What it does |
| --- | --- |
| `XL` | finds and binds the open template, opens the workbook window: cell preview, `Fill and link`, `Rules and cells...` |
| `ALL` | every section from every sheet of the current building |
| `PG` | every section from the current sheet only; the share of other sheets stays |
| `SEL` | only the selected takeoffs; without a selection nothing is written |
| `SF`, `WL`, `OP`, `RF`, `GB` | one section: areas, walls, openings, roof, gables |
| `UP` | update the cells already linked |

The W and OP dots and the XL strip can be hidden: Settings, the "Measure and comments" section, the checkboxes `A:G / A:F: show W / OP routing` and `A:G / A:F: show vertical Excel toolbar`. Links and routes are kept.

### Measurement names { #names }

| Name | Where it goes |
| --- | --- |
| `1st`, `2nd`, `1st ply`, `2nd ply` | floor area, plywood separately |
| `base finished`, `grge`, `attic ply`, `attic finished`, `deck`, `blcny`, `porch` | their own area rows; `deck` and `blcny` add up in one row |
| `ext 2x6 9`, `2x4 9`, `ext grge 9`, `int grge 2x4 9` | walls of the floor from the W dot, height in feet |
| `3x5`, `3x5 d`, `9x7 gd` | opening width x height in feet, floor from the OP dot |
| `rf 7`, `rf mtl 8`, `overframe 8`, `flat` | roof area in plan and pitch per 12; Excel computes the slope |
| `hip 6 6`, `valley 7 8`, `ridge`, `roof to wall` | a line in plan; hip and valley have two pitches |
| `eve 24 main`, `rake 12 main`, `return 12 main` | length in feet, width in inches; `main` ties the zones |
| `gable 12`, `shed`, `shed top`, `shed btm`, `dormer 2x6 6` | gable: one bottom line and the pitch; shed: area and the top and bottom lines; dormer: length, pitch, two sides |

- A linked number edited by hand in Excel: this is a conflict, the app does not write over it.
- A measurement renamed or moved to another floor: write the section again, the old share is removed after a check.
- 27 library tools have no cell in the template yet (for example `pergola`, `3rd`, `2x8`, `beam`, `header`, `post`): they stay ordinary measurements, `Not linked`.
- In the template itself cell I357 adds the Eve length to the roof area: check the roof total.

## A:F: how it differs from A:G { #af }

Since version 1.1.0 the app fills the old A:F template too. After `XL` the status bar shows `Excel: A:F | <file>`.

| What | A:G | A:F |
| --- | --- | --- |
| delivered list | columns A:G | columns A:F |
| areas, walls, roof, gables | the template cells | the same rows, one column to the left |
| new openings: width, height, count | columns I, J, K | columns M, N, O (H:J in A:F are formulas, the app leaves them alone) |
| opening type | column L | none |
| existing openings block (`Existing`) | yes | none |
| joist table, framing LFT cells | yes | none |
| DFL Tools | work | refused: `DFL Tools work with A:G only, not with A:F.` |

What A:F does not have, the app does not write: such measurements stay ordinary, and the XL window lists them as skipped with the note `A:F has no cell for ...: skipped`.

## DFL Tools: sheathing and Frame Only { #dfl-tools }

Template, `Context / Excel`, the `DFL: Sheathing / Frame Only` button. The same button is in the XL window and in the export menu. It works only with a linked A:G workbook.

| Section | What it does |
| --- | --- |
| Sheathing | the OSB/Ply or ZIP system. Quantities of the inactive system are zeroed through a formula and come back if the system is changed |
| Materials | walls, roof, overframe, metal and flat base, subfloor |
| Frame Only | hides the finish rows 641:916; unchecking returns the previous visibility |

Before writing, the window shows what will change. The workbook is copied with SaveCopyAs, and on an error everything is rolled back. Addresses and ranges are edited in Excel Rules: shared, for this PDF, Reset.

!!! warning "Frame Only only hides rows"
    It does not delete zero rows and does not replace preparing the DFL for delivery.

## Common messages { #errors }

`This is a different template or its block changed: ... A:G or A:F is required.`
:   the active workbook is neither A:G nor A:F, or a template block in it was changed; open your copy of the template.

`OurPDF does not fill COM`
:   an A:H workbook (`TemplateCom.xlsm`) was found; OurPlanCore fills it ([Workbooks A:G, A:F, A:H](../reference/ourplancore-excel-ag.md)).

`DFL Tools work with A:G only, not with A:F.`
:   an A:F workbook is linked; DFL Tools work with A:G only.

`A:F has no cell for ...: skipped`
:   A:F has no such block (existing openings, opening type, joists, framing LFT); the measurement stays ordinary.

The line under the input says `Not linked`
:   the template has no cell for this name; the measurement stays ordinary.

The measurement does not start
:   an `x` is left in the quick input line, or no `Floor` is chosen for the sheet.

## See also

- [Excel link](excel-link.md): the number of one legend row in a chosen cell, Auto Link
- [Measurements](measure.md): the ordinary export of measurements to Excel
- [Workbooks A:G, A:F, A:H in OurPlanCore](../reference/ourplancore-excel-ag.md)
- [How the DFL workbook works](../reference/dfl-overview.md)
