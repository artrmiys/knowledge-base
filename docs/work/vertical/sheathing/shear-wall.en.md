# Shear Wall

Find the **SW mark and the two limits of the run** on the structural plan.
Use the run length for sheathing. Mark each holdown location with a point.

<figure markdown>
  ![Two SW1-1 runs of 8 ft and 6 ft and two HD1 points on the takeoff copy](../../../assets/images/sheathing/shear-wall-plan.svg){ .kb-detail-pair }
  <figcaption markdown="span">Sample plan before and after takeoff. Green highlights the two SW1-1 runs. The HD1 triangles mark two connections. Check the legend for the symbols used on your job.</figcaption>
</figure>

## Reading the plan { #plan }

1. **Follow the leader.** In this example `SW1-1` sits in a hexagon. Follow its leader to the wall. Short cross ticks mark the limits. Other plans may use a dimension or the ends of a heavy line.
2. **Check breaks.** The runs stop at the door jambs. Trace 8' and 6' separately under one `SW1-1` item for **14 LFT**. The 3' opening is already excluded. If a single SW dimension spans an opening, check the detail for the limits and any perforated wall notes.
3. **Locate hardware.** Only the two outer ends show `HD1`. Place two Count points on the triangles. Use the connection detail and [Holdowns](holdowns.md) to determine pieces per location.

<figure markdown>
  ![SW1-1, 14 LFT, 5 x 4x8](../../../assets/images/excel-examples/sw-plan.png){ width="792" loading="lazy" }
  <figcaption markdown="span">Assume one face of 15/32" Ply and H = 9 ft. The 14 LFT run takes five 4x8 sheets after waste and rounding.</figcaption>
</figure>

## What it is

A shear wall resists wind and seismic loads. The framing is already in `walls`.
Use `shear walls` for runs with specific sheathing, fastening and blocking
requirements. If a run also carries a [BW](../walls/bearing-walls.md) tag, keep
the framing length in the total only once.

## Where to find it on the plans

| Source | What to check |
| --- | --- |
| Shear Wall Plan or Framing Plan | Building, scale of the specific view, SW and HD symbols, marks, dimensions and limits |
| Notes and schedule level | `Walls below` or `walls above`. On a second-floor framing plan marked `walls below`, `1ST-2ND` means first-story walls |
| Shear Wall Schedule | Exact mark, story, product, thickness, faces, layers, blocking, nailing and anchor spacing |
| Wall section, SW and HD details | Wall height, joints, ends, bearing and connections through the floor |

In this [SW schedule excerpt](../../../assets/images/confluence/confluence-153.png),
`SWG7B` and `SWG4B` both specify `5/8" GYPSUM BOARD` and `6d COOLER`.
Fastener spacing differs, 7" and 4" respectively. For `SWG79` the `2-PLY`
note gives the layer count. Check the detail separately for the face.
A `P` designation for perforated does not specify the number of faces.

### Two runs at a corner { #corner }

<figure markdown>
  ![SW4-1 and SW4-2 meet at a corner. Each measures 8 ft, with one and two faces respectively](../../../assets/images/sheathing/shear-wall-corner.svg){ .kb-detail-pair }
  <figcaption markdown="span">Two interior walls in a sample plan. The shared end shows one HD1. Each mark gets its own row even though both runs measure 8 LFT. The example schedule specifies the faces.</figcaption>
</figure>

| Mark | Required faces in this example | Line | Area at H = 9' |
| --- | --- | --- | --- |
| `SW4-1` | One | 8 LFT | 8 x 9 = 72 SQ FT |
| `SW4-2` | Both | 8 LFT | 8 x 9 x 2 = 144 SQ FT |

<figure markdown>
  ![SW4-1 / SW4-2, 8 LFT, 3 / 5 x 4x8](../../../assets/images/excel-examples/sw-corner.png){ width="792" loading="lazy" }
  <figcaption markdown="span">Both runs use 15/32" Ply in this example. Only C applies the factor of two for SW4-2. With 10% waste the orders are three and five 4x8 sheets.</figcaption>
</figure>

## How to measure in OurPlanCore

1. [Duplicate the sheet](../../../reference/ourplancore-split-by-sheets.md#copy-dot) in `Struct/Shear`. If the sheet has several views, verify the scale of the SW view against a known dimension.
2. Set the **S** dot for the wall story. For `1ST-2ND` above, verify the target is `shear walls/1st floor/shear`. If the foundation plan shows the same wall, count it once.
3. Select **Line** (`L`) and enter the complete mark. Add another run of that mark on the same story with **Record** (`Space`). Start a new item if the mark or spec changes.
4. Place a **Count** (`P`) point on each holdown symbol on this copy. Check `shear walls/1st floor/holdowns`. Confirm the number of connections at a shared end against the detail.

### Faces to include in the DFL { #faces }

| Run | What to include |
| --- | --- |
| Interior SW | Required faces per schedule. For two faces the example below keeps one length in G and applies `*2` in C. If G already totals both faces, skip the second multiplier |
| Exterior SW | Compare the material and layer to [Wall Sheathing](wall-sheathing.md). If the outside face is covered, add only the required inside face or missing layer |
| [Wall Panels](../walls/wall-panels.md) | Check each face against the panel package. Include only the sheathing supplied separately |

<figure markdown>
  ![Interior shear wall sheathed with OSB on one side](../../../assets/images/photos/sheathing/sh-shear-wall-interior-osb.jpg)
  <figcaption markdown="span">OSB is visible on one face. Check the SW schedule for the opposite face. Photo: bbaunach, CC BY 2.0, <a href="https://www.flickr.com/photos/93734858@N00/5792759950">source</a>.</figcaption>
</figure>

## Takeoff name and DFL row

| Takeoff name | DFL row | Material | Unit | Formula |
| --- | --- | --- | --- | --- |
| `shear walls/1st floor/shear/SW1-1` | `Shear Walls SW1-1` in the floor's wall block, one row per mark | per schedule, for example `15/32" Ply` | `4x8` | `=CEILING(G*H/32*1.1,1)` |
| `shear walls/1st floor/shear/WSW-C 7-16 OSB DTT2Z` | `Shear Walls WSW-C` | `7/16" OSB` | `4x8` | same |
| interior SW sheathed on both sides | `Shear Walls SW-F (2 sides)` | per schedule | `4x8` | `=CEILING(G*H*2/32*1.1,1)` |
| `shear walls/2nd floor/shear/ext W4B` | `Shear Walls W4B`, inside face only | per schedule | `4x8` | as for a one-sided wall |
| separately | `Draft Stop` | from the roof plan legend | `SQ FT` | not from the SW total, see [Gable Sheathing](gable.md) |

What the formula holds:

- **G** is the SW length in LFT (it stays a length, no area goes into G).
- **H** is the wall height of that floor in feet, the same one as in the wall name
  (`ext 2x6 9.09` gives H = 9.09). A wall running floor to floor: H =
  floor-to-floor.
- `G x H` is the area of one face, `/32` turns it into `4x8` sheets, `x 1.1` is waste.
- E holds the side and the sheet: `int S5.01`, `int one side`.

Name = mark plus confirmed differences (material, thickness, fasteners).
The SW button on the XL strip fills the Shear Walls and Holdowns rows in the floor's wall block.

## Common mistakes

- Two sides doubled twice (in the length and with `*2` in the formula), or `P` read as two sides.
- H holds the height of another floor, or floor-to-floor instead of the wall height.
- Schedule rows with different specs merged by length.
- SW floor taken from the sheet instead of the "walls below" notes: the SW ended up one floor too high.
- Attic draft stop copied from the shear wall total.
- FRT applied to a demising SW automatically; FRT only per the exterior wall rules.
- A35 and other clips added out of habit, not per detail.

All mistakes: [common-mistakes](../../../start/common-mistakes.md#holdowns).

## Example

Separate export example for three first-story marks.

```text
Takeoffs/Main/shear walls/1st floor/shear/
  SW1-1                      Line   86 LFT
  WSW-C 7-16 OSB DTT2Z       Line   42 LFT
  ext W4B                    Line  118 LFT
Takeoffs/Main/shear walls/1st floor/holdowns/
  HDU11 SB1x30 S2.2          Count  14

1st Floor Walls (wall height 9.09')
Shear Walls SW1-1     15/32" Ply    27   4x8   int S5.01    86 x 9.09 / 32 x 1.1 = 26.9
Shear Walls WSW-C     7/16" OSB     14   4x8   int S5.01    42 x 9.09 / 32 x 1.1 = 13.1
Shear Walls W4B       15/32" Ply    37   4x8   int one side 118 x 9.09 / 32 x 1.1 = 36.9
```

<figure markdown>
  ![Excel example - Shear Wall (A:H)](../../../assets/images/excel-examples/shear-wall.png){ width="792" loading="lazy" }
  <figcaption markdown="span">G holds run lengths and H holds the 9.09 ft height. C shows 27, 14 and 37 sheets.</figcaption>
</figure>

## See also

- [Holdowns](holdowns.md) - SW anchorage, the rule of 1 to concrete and 2 through the floor framing
- [Wall Sheathing](wall-sheathing.md), [Demising Walls](../walls/demising.md)
- [Anchor Bolts](../../deck/anchor-bolts.md), [Hardware catalog](../../../reference/hardware-catalog.md)
