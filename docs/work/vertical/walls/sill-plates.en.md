# Sill Plates

<figure markdown>
  ![Sill plate assembly on the foundation in section](../../../assets/images/framing/sill-plate-assembly.svg)
  <figcaption markdown="span">Section with floor framing. Sill sealer and a termite shield sit under the P.T. sill plate. The rim board and joists support the subfloor, which carries the wall bottom plate.</figcaption>
</figure>

## What it is

The **sill plate** bears on the concrete foundation or stem wall. Use P.T.
The **bottom plate** ties the wall studs together at their base. When there is
floor framing, it sits on the subfloor. If the detail shows both plates, enter
them on separate rows. Read the sill size and ply count from the section.
A single `2x6 P.T.` is common. Double and triple sills also occur.

<figure markdown>
  ![Sill plate and bottom plate compared at the same foundation elevation](../../../assets/images/framing/sill-plate-comparison.svg){ .kb-detail-pair }
  <figcaption markdown="span">The red P.T. sill stays on the foundation in both sections. The green bottom plate sits directly on the sill in the first example, as at a garage. In the second, the rim board, joists and subfloor separate the two plates.</figcaption>
</figure>

## Where to find it on the plans

| Sheet | What to take |
| --- | --- |
| Foundation plan `s101 f` | Length of walls on the foundation and slab; garage separately |
| Typical sill detail, wall section at foundation | Size and number of plies, P.T., sill sealer, termite shield |
| Sill anchorage schedule, SW schedule, S general notes | Anchor diameter, embed and spacing, washer model |
| 1st floor plans | Openings (garage doors, doors) subtracted from the sill line once |
| Specs (COM) | Sill plate species (DF, SYP); plate rules are often hidden here |

## How to measure in OurPlanCore

**Line** tool, LFT unit, along the walls on concrete on the foundation plan
or the 1st floor plan. The F dot on `s101 f` puts the Line into
`framing/<floor> framing/details`; the name follows the detail material:
`2x6 P.T. sill`, `4x10 P.T. Sill grge`.

1. Separate lines for the house and the garage, for single and double sill, for
   different sizes.
2. Line length = the length the detail applies to, not the length of the leader on the detail.
3. Sill sealer, termite shield, anchor bolts and washers are figured from the same length:
   these items are **not shown** on the plan and are easy to forget.
4. Subtract openings (garage doors) once, on their own floor.

<div class="kb-gallery">
  <a class="kb-gallery__item" href="../../../../assets/images/confluence/confluence-160.jpg">
    <img src="../../../../assets/images/confluence/confluence-160.jpg" alt="Sill plate on sill sealer with an anchor bolt" loading="lazy">
    <div class="kb-gallery__caption">P.T. sill plate on pink sill sealer, the anchor bolt comes up out of the slab. This is how it looks on site.</div>
  </a>
  <a class="kb-gallery__item" href="../../../../assets/images/confluence/confluence-156.jpg">
    <img src="../../../../assets/images/confluence/confluence-156.jpg" alt="Termite shield with lap and anchor" loading="lazy">
    <div class="kb-gallery__caption">Termite shield: 1 ft lap at joints, bead of caulk along the edge, anchor through the sheet.</div>
  </a>
  <a class="kb-gallery__item" href="../../../../assets/images/confluence/confluence-170.jpg">
    <img src="../../../../assets/images/confluence/confluence-170.jpg" alt="Sill plate gasket under the sill plate" loading="lazy">
    <div class="kb-gallery__caption">Sill sealer (gasket) between the concrete and the sill plate, anchor bolts, joists and subfloor on top.</div>
  </a>
</div>

## Takeoff name and DFL row

| Takeoff name | DFL row | Material | Unit | Formula / factor |
| --- | --- | --- | --- | --- |
| `2x6 P.T. sill` | `PT Sill Plates at ext. found` | `2x6 P.T.` | LFT | `LFT x 1.1`; double `x 2` |
| same | `Sill Sealer at ext. found` | `6"` to match the sill width (2x4 = `4"`, wider than 2x6 = `10"`) | `50' rolls` | `=CEILING(LFT/50,1)` |
| same | `Termite shield` | `Copper`, E = `optional` | LFT | `=CEILING(LFT,50)` |
| same | `Anchor Bolts 48" o.c.` (the spacing prints from H) | size and embed from the S notes or the anchorage schedule | pcs | `=CEILING(LFT*12/H*1.1,2)` |
| same | `Washer 48" o.c.` | `3x3 Square` or the schedule model (`BP 5/8-3`, `BPS 1/2-3`) | pcs | same count as the anchors |
| `4x10 P.T. Sill grge` | `PT Sill Plates` garage | `4x10 P.T.` | LFT | on a separate row |

Anchors:

- **Spacing, size and embed come from the S notes or the sill anchorage schedule
  of each job.** The spacing sits in H and prints in the row label by itself:
  H = 48 gives `Anchor Bolts 48" o.c.`, H = 32 gives `Anchor Bolts 32" o.c.`.
  The `48"` in the table above is an example, not a rule.
- **Nothing on the drawings:** B `1/2" Ø emb.`, spacing `36" o.c.`, E = `assumed`
  and the note `Note: Anchor Bolts 1/2" Ø @ 36" o.c. assumed; verify`. The template
  row `5/8" Ø x 6" emb. Titen HD` at 48" is a placeholder, not a default:
  do not leave it unchecked.
- The formula always carries `x 1.1`: 318 LFT at 48" = `318 x 12 / 48 x 1.1 = 87.5`,
  the book gets 88.
- Usually two rows: `for Ext Walls` and `for Corr and Demising` (the word goes in E).
- Shear walls with a tighter spacing get their own rows
  `SW Anchor Bolts 16" o.c.` per the SW schedule; their length is subtracted from the
  general row, and the washers go on one `Washers` row as the sum of the group.
- A Titen HD is a screw anchor and has no nut; the Foundation Walls block has no
  `Nuts` row.

Details and the default: [Anchor Bolts](../../deck/anchor-bolts.md). Sill plate
species unclear: a visible note, not a silent choice of SPF.

## Common mistakes

- Sill sealer and termite shield missing from the DFL: they are not visible on the plan, but on concrete they are almost always there.
- P.T. plate on wood floor framing: P.T. only on concrete and masonry.
- Double sill or double btm plate everywhere although the detail shows it only on some floors.
- One anchor spacing for the whole building; wedge anchor swapped for Titen HD with no reason.
- The 48" spacing left from the template although the S notes give another one, or the drawings give none (then 36" and `assumed`).
- Garage doors not subtracted from the sill, sill sealer and anchors, or subtracted twice.
- Washers written as `3x3 Square` although the schedule names a plate washer model.

Walkthrough with examples: [all wall mistakes](../../../start/common-mistakes.md#walls).

## Example

```text
framing/1st floor framing/details/
  2x6 P.T. sill          Line, 318.0 LFT    Notes: 2/S501, dbl sill at stair
  4x10 P.T. Sill grge    Line, 64.5 LFT     Notes: 5/S501
```

DFL rows for 318 LFT; the S notes call for `5/8" Ø Titen HD 4" emb.` anchors at 48":

```text
Sill Sealer at ext. found   6"                           7   50' rolls   318 / 50 = 6.4
Termite shield              Copper                     350   LFT         optional
Anchor Bolts 48" o.c.       5/8" Ø Titen HD 4" emb.     88   pcs         318 x 12 / 48 x 1.1 = 87.5
Washer 48" o.c.             3x3 Square                  88   pcs
```

<figure markdown>
  ![Excel example - Sill Plates (A:H)](../../../assets/images/excel-examples/sill-plates.png){ width="792" loading="lazy" }
  <figcaption markdown="span">At 48" spacing the 318 LFT run gives 88 anchors and 88 washers.</figcaption>
</figure>

## See also

- [Anchor Bolts](../../deck/anchor-bolts.md), [Exterior Walls](exterior.md), [Basement Walls](basement.md)
- [Corners](corners.md), [Basement SQFT](../../sqfts/basement.md)
- [DFL notes](../../../reference/standard-notes.md)
