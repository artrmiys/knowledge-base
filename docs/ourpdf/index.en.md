# OurPDF

OurPDF is an app for viewing and marking up construction drawings in PDF. The window and comments work like Adobe Acrobat, and measurements work like OurPlanCore: the same keys `R`, `L`, `A`, `J`, `X`, Box by two corners, Tab along a drawing line, cutouts from an area, and joists. The current version is 1.1.6 (December 16, 2026). The main sections are checked against OurPDF 1.0.0, what is new in 1.1 is collected separately: [What's new in 1.1](#whats-new-11).

<figure markdown>
  ![OurPDF window with the demo sheet open](../assets/images/ourpdf/window.png)
  <figcaption markdown="span">The OurPDF window: menu, file tab and two toolbar rows at the top, sheet tabs on the left, the tab and tool strip on the right, the status bar at the bottom. Here and below, the pictures are taken on a demo sheet (a made-up plan, not a real job).</figcaption>
</figure>

## What it does and what it doesn't

- Opens PDFs in tabs, pages through them, searches text, shows layers, bookmarks and attachments.
- Measures lengths, polylines, areas with cutouts, joists / rafters and pieces (Count) by the sheet scale; the total shows on the sheet, in the legend, in the list and exports to Excel; a legend row can be [linked to a workbook cell](excel-link.md).
- Fills a DFL workbook of the A:G or A:F layout by itself and keeps the numbers linked to the measurements; ready measuring tools in the Template panel ([Template and Excel A:G, A:F](template-excel.md)).
- Makes a PDF bundle: separate PDFs by section Walls, SQFT, Roof, Framing from one working PDF.
- Adds comments: notes, text, highlight, freehand drawing, shapes, clouds.
- Writes markups and measurements into the PDF itself on ++ctrl+s++, like Acrobat, and before writing puts a copy of the previous file into backups.
- Moves, rotates, deletes and extracts pages, edits sheet content (text, images, objects).
- Puts another sheet over the current one as a colored layer ([Overlay](overlay.md)), moves details from sheet to sheet ([Crop](crop.md)), creates new sheets.
- Shows OurPlanCore jobs (`.ourplan`) and their snapshots, view only.
- Uploads nothing to the internet and does not change OurPlanCore jobs. Takeoffs are still done in OurPlanCore: OurPDF measurements live in the PDF and do not go into the Takeoffs tree.

## How to start { #start }

1. Open the app with the **OurPDF** shortcut on the desktop.
2. Open a PDF in one of these ways:
    - drag the file into the window;
    - `File > Open` (++ctrl+o++);
    - `File > Recent`;
    - double-click a PDF in File Explorer, if OurPDF is the default app.
3. Each file opens in its own tab above the sheet. ++ctrl+w++ closes the tab.

Good to know:

- A missing file in Recent: the app offers to remove it from the list or find it again.
- A password-protected PDF asks for the password; the password is not saved anywhere.
- Make OurPDF the default app: `Help > Make OurPDF the default PDF app`. The app registers only for your user and opens Windows Settings; click "Set default" there (Windows lets only the user do that). Until OurPDF is the default app, it asks about it at start-up: "Yes" opens Windows Settings, "No" stops asking (you can turn it back on in Settings), "Cancel" asks again at the next start.
- Double-clicking a PDF while OurPDF is open opens the file in a new tab in the same window.

## The first five minutes { #first-five-minutes }

1. **Open a PDF**: drag it into the window or ++ctrl+o++.
2. **Set the sheet scale**: the "Scale" block in the second toolbar row: pick `1/8" = 1'-0"` or type your own and press ++enter++. Details: [Scale and calibration](measure.md#scale).
3. **Measure**: the ruler button, pick a type (distance ++r++, line ++l++, area ++a++), click the points. The cursor snaps to drawing lines.
4. **Read the values**: the area is labeled on the sheet, a line's length shows on mouse hover. Totals by type and color: the "Legend" tab on the right strip. All measurements one by one: the "Comments" tab.
5. **Save**: measurements are stored right away, in the app profile. ++ctrl+s++ writes them into the PDF itself; before that, a copy of the previous file goes into the backups folder.

!!! tip "Two keys for everything"
    ++esc++ always cancels what is being drawn, and from any tool returns to "Select". ++ctrl+z++ undoes the last markup action, ++ctrl+y++ redoes it.

## Built-in guide { #built-in-guide }

- ++f1++ or `Help > Keyboard shortcuts`: a panel with all active keys.
- `Help > How everything works`: this same guide as a PDF, opens in a tab. All tabs, with a focus on measurements. The same file is in the shared Dropbox folder: `Office Folder\programs\Instructions\OurPDF - инструкция.pdf` (Russian), DFL workbooks are in the chapter "Excel A:G и A:F: заполнение".
- `Help > For AI agents: driving OurPDF`: a description of the bridge Claude and Codex use to drive an open OurPDF ([AI agent control](ai.md)).
- `Help > Keyboard shortcuts and settings`: the Settings window with a list of all keys.
- `Help > Open logs folder`: the work log, if something went wrong.
- `Help > About OurPDF`: the version number in the status bar.

## Sections

<div class="grid cards" markdown>

-   **Window and measurements**

    ---

    - [The app window](window.md): menu, top toolbar of blocks, lock, tabs on the left, strip on the right, status bar
    - [How to measure step by step](how-to-measure.md): walls, areas, elevations, joists, checking, editing, export
    - [Measurements](measure.md): scale, snapping, distance, line, area, Box, Tab, cutouts, joists, Count, editing points and edges, legend, list and Excel
    - [Excel link](excel-link.md): a legend row number in a workbook cell, updates by itself; Auto Link for the whole DFL, reset all links
    - [Template and Excel A:G, A:F](template-excel.md): ready tools, measurements write themselves into an A:G or A:F workbook, XL strip, DFL Tools

-   **Markups and files**

    ---

    - [Comments and saving](comments-save.md): notes, text, shapes, ++ctrl+s++ into the PDF, backups, "Save As"
    - [Pages, editing, layers](pages-edit.md): pages, editing PDF content, layers, search, OurPlanCore snapshots
    - [Sheet overlay](overlay.md): another sheet over this one, alignment, in batch
    - [Crop to sheet and new sheets](crop.md): a detail onto another sheet, a blank sheet, a sheet from an area

-   **Reference**

    ---

    - [View and settings](view-settings.md): view modes, mouse wheel, the Settings window section by section
    - [Keyboard shortcuts](shortcuts.md): all keys by group and differences from OurPlanCore
    - [AI agent control](ai.md): the bridge for Claude and Codex

</div>

## What's new in 1.1 { #whats-new-11 }

Changes after version 1.0.1. Version 1.1.0 came out on November 20, 2026; before it there were 1.1.0-preview builds. Versions 1.1.6, 1.1.7 and 1.1.8 came out on December 16, 2026.

| Version | What changed | Details |
| --- | --- | --- |
| 1.1.8 | panning and zooming inside a sheet no longer recount the legend, a sheet with hundreds of measurements moves as easily as an empty one; OurPlanCore snapshot data is read in the background, the window does not freeze on opening | [What is in a row](measure.md#legend-row), [Snapshots](pages-edit.md#snapshots) |
| 1.1.7 | with "Keep on sheet" on, ++ctrl+s++ writes the legend again only on sheets where something changed: saving a large PDF does not slow down and the file does not grow | [Legend in the PDF](measure.md#legend-pdf) |
| 1.1.6 | the order of legend rows is picked from the list under it: areas, lines, points by name; by name A-Z; by type and colour; manual order. Rows are dragged with the mouse by the dots to the right of the name | [Row order](measure.md#legend-order) |
| 1.1.6 | legend groups, as in OurPlanCore: right-click a row, "Legend group"; a group is a block of its own | [Groups](measure.md#legend-groups) |
| 1.1.6 | the legend on the sheet in white blocks, as in OurPlanCore; with "Keep on sheet" on, ++ctrl+s++ puts it into the PDF, Acrobat shows it the same way | [Legend in the PDF](measure.md#legend-pdf) |
| 1.1.6 | Beam dimension ends are set apart from R dimensions, for example an arrow on beams and a tick on dimensions | [Line ends](measure.md#line-ends) |
| 1.1.0 | the old A:F workbook (`1.Template.xls`) is filled too: the same rows as A:G, one column to the left, new openings in M, N, O. The app recognises the layout by the cells; after `XL` the status bar starts with `Excel: A:F` | [A:F](template-excel.md#af) |
| 1.1.0 | A:F has no existing openings, opening type, joist table or framing cells: such measurements stay ordinary, the skipped list is in the XL window. DFL Tools refuse an A:F workbook | [A:F](template-excel.md#af) |
| 1.1.0 | the app and the guide call the template A:G or A:F; the file name is written only where the file itself is meant. The version number is a plain 1.1.0, no preview | |
| 1.1 | the Template panel on the right rail: ready `Residential` and `Existing / Reconstruction` tools with name, color and folder; `x` in the name is replaced with a height or pitch | [Template panel](template-excel.md#template) |
| 1.1 | measurements write themselves into an A:G workbook and stay linked; the `XL ALL PG SEL SF WL OP RF GB UP` strip to the left of the legend, the W and OP dots under the legend set the floor | [How to fill](template-excel.md#fill) |
| 1.1 | DFL Tools: OSB/Ply or ZIP sheathing, wall, roof and subfloor materials, Frame Only; a copy of the workbook before the edit | [DFL Tools](template-excel.md#dfl-tools) |
| 1.1 | the `PDF bundle...` button in the menu row to the right of Help: separate PDFs by section Walls, SQFT, Roof, Framing from the working PDF, in `Documents\OurPDF\Bundles`, the measurements in them stay editable; whatever found no section goes to `00 Unassigned.pdf` with a `REVIEW.txt` file | |
| 1.1 | Shift and ++f8++: the straight-line preview updates as soon as Shift is pressed or released; when dragging a point of a finished measurement, Shift keeps the direction from its previous place | [Snaps](measure.md#snap) |
| 1.1 | legend: Shift+click selects a range of rows, Ctrl+Shift adds a range, a mouse box selects rows | [Legend](measure.md#legend) |

## What's new in 1.0 { #whats-new }

Changes after version 0.9.27, in order.

| Version | What changed | Details |
| --- | --- | --- |
| 0.9.28, 0.9.29 | PDFs exported from OurPlanCore look the same in OurPDF as in Acrobat on this computer | |
| 0.9.30 | Beam (++b++) and Openings (++o++), as in OurPlanCore | [Beam and Openings](measure.md#beam-openings) |
| 0.9.30 | Merge (++ctrl+m++), Split, Combine: move measurements into another or a new takeoff, add, subtract and split areas | [Merge, Split, Combine](measure.md#merge-split) |
| 0.9.30 | line and dimension end styles: dot, Acrobat-style arrow, closed arrow, tick, square, diamond, none | [Line ends](measure.md#line-ends) |
| 0.9.30 | every new takeoff gets a random color not yet used on the sheet | [Measurement style](measure.md#style) |
| 0.9.31 | Split on ++ctrl+shift+m++, as in OurPlanCore; turning measuring on no longer has a key (the ruler button) | [Keyboard shortcuts](shortcuts.md) |
| 0.9.31 | line ends change only the on-screen look, in the PDF and in Acrobat everything is as before | [Line ends](measure.md#line-ends) |
| 0.9.31 | in a narrow window, buttons wrap to the next row instead of being cut off | [The app window](window.md) |
| 1.0.0 | ++f3++ turns snapping to measurements on and off, ++ctrl+f3++ snapping to PDF lines, as in OurPlanCore; "Find next" is now ++enter++ in the search box | [Snapping](measure.md#snap) |

## Where things are { #files }

| What | Where |
| --- | --- |
| The app | OurPDF shortcut on the desktop |
| Settings, recent files | `%APPDATA%\OurPDF` |
| Markups and scales not yet written to the PDF, items hidden in the legend, Excel links | `%APPDATA%\OurPDF\markup` |
| Overlays and crop locks | `%APPDATA%\OurPDF\overlays` |
| Backups before ++ctrl+s++ | `%LOCALAPPDATA%\OurPDF\backups` |
| Copies of Excel workbooks before writing | `%LOCALAPPDATA%\OurPDF\excel-link-backups` |
| Logs | `%LOCALAPPDATA%\OurPDF\logs` (`Help > Open logs folder`) |
| AI agent bridge | `%LOCALAPPDATA%\OurPDF\agent-bridge` |
| OurPlanCore project snapshots | `Documents\OurPDF\Снимки` (the folder name is Russian) |
| PDF bundles | `Documents\OurPDF\Bundles` |

## See also

- [OurPlanCore 3.0](../reference/ourplanecore.md): the app where takeoffs are done
- [OurPlanCore measuring tools](../reference/ourplancore-tools.md): the same Line, Area, J Area in OurPlanCore
- [OurPDF keyboard shortcuts](shortcuts.md)
