# Box Sheathing

<figure markdown>
  ![Box sheathing strip at the floor framing level](../../../assets/images/sheathing/box-sheathing.svg)
  <figcaption markdown="span">Box sheathing covers the floor framing "box" between the wall below and the wall above: rim, joist ends, subfloor. A narrow strip, not the whole wall.</figcaption>
</figure>

## What it is

Box sheathing is a narrow horizontal strip of sheathing around the exterior perimeter
at the floor framing level: it covers the rim board, the joist ends and the subfloor
between the top plate of the wall below and the bottom plate of the wall above. On a panel job
the walls arrive sheathed, but this strip stays loose material, so it
lives on its own row. Do not confuse it with [Truss Heel](truss-heel.md) (the strip at the
roof) or with full wall sheathing ([Wall Sheathing](wall-sheathing.md)).

## Where to find it on the plans

| Sheet | What to take |
| --- | --- |
| Wall section (`sec`), floor framing detail | Strip height: joist depth + subfloor per section (the plates are already in the wall height); material |
| Floor type schedule (`ft`) | Floor framing depth (TJI 11 7/8", 2x10, 14" open web) |
| Panel notes, scope | Whether the box is in the panel or stays loose |
| Attic / roof sections | Attic box: `extra plate + box = subfloor` on the top floor |

## How to measure in OurPlanCore

There is no separate takeoff: length = the floor's exterior perimeter from the `walls/<floor>
floor walls/ext ...` lines, strip height = floor framing depth with subfloor per the section of
this building. Area = perimeter x height. The Excel export (XL strip) puts
Box Sheathing at the end of each floor's wall section with its own Tape row.

- Each floor has its own strip: 1st, 2nd, 3rd.
- Top floor under trusses: there is no `Box Sheathing` row, the strip is counted in
  the Truss Heel section, and the walls get the note
  `Note: Box sheathing is included in Truss Heel section`.
- Top floor under a flat roof with a parapet: the strip is written into the parapet block,
  note `Note: Roof box included in Parapet Walls.`
- The material is the same as the wall's (`$O$3` OSB or `$O$5` Zip) unless the detail
  calls for something else.
- Openings are not subtracted from the strip.

## Takeoff name and DFL row

| Source in the tree | DFL row | Material | Unit | Formula |
| --- | --- | --- | --- | --- |
| perimeter `walls/1st floor walls/ext ...` | `Box Sheathing` | `7/16" Zip` / `1/2" OSB` | `4x8` | `=CEILING(G/32*1.1,1)` |
| same area, Zip only | `Tape` | `Zip Tape` | `LFT` | `=CEILING(G*0.4*1.1,10)` |
| same area, no Zip only | `Vapor Barrier` | WRB per spec | `SQ FT` | `=CEILING(G*1.1,10)` |

G is the strip area in SQ FT (perimeter x height). `Box Sheathing` has its own
barrier row with the same area right under it: `Tape` with Zip or `Vapor Barrier` with a
plain sheet, never both. Zip has the barrier built in, so there is no WRB row.
The strip Tape is counted in LFT (`G x 0.4 x 1.1`); the window perimeter is not
added to it: it is already in the `Tape` of the floor walls. An `Insulation` row under the
box appears only with continuous insulation outside the sheathing.

## Common mistakes

- Box called truss heel or the other way around; they have different geometry and different rows.
- Strip height taken from the previous building, not from this one's section.
- Box forgotten on the top floor under the parapet, or counted twice there.
- On a panel job the box thrown out together with the panels, although it stayed loose.
- Copied detail labels not corrected for this floor.
- Plates added to the strip height once more although they are already in the wall height.

All mistakes: [common-mistakes](../../../start/common-mistakes.md#sheathing).

## Example

```text
2nd Floor Walls
...
Tape                Zip Tape        1980   LFT
Box Sheathing       7/16" Zip         18   4x8    4/A501
Tape                Zip Tape         230   LFT
Holdowns (2) btm top  HDU5           20   pcs    SW-3
```

<figure markdown>
  ![Excel example - Box Sheathing (A:H)](../../../assets/images/excel-examples/box-sheathing.png){ width="792" loading="lazy" }
  <figcaption markdown="span">The box sheathing and its tape stay together. Wall tape has a separate row.</figcaption>
</figure>

## See also

- [Wall Sheathing](wall-sheathing.md), [Truss Heel](truss-heel.md), [Floor Sheathing](floor.md)
- [Parapet](../walls/parapet.md), [Rim Board](../../horizontal/floor-framing/details/rim.md)
- [Wall Panels](../walls/wall-panels.md) - what is in the panel, what is loose
