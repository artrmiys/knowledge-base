# Beam

<figure markdown>
  ![Beam tool: beam length in the name](../../../assets/images/ourplancore/v3/measure-beam.png)
  <figcaption markdown="span">Beam tool in the demo project: two points along the beam from post to post, the ruler shows 49,11 ft, the app rounds the length to the order length and creates a Count takeoff with the first mark; the mark was typed over `Beam` in the window, giving `FB1 50`. A second beam of the same mark and length goes into the same takeoff as a second point.</figcaption>
</figure>

<figure markdown>
  ![Flush LVL beam with joists on hangers](../../../assets/images/photos/framing/lvl-flush-beam-joist-hangers.jpg){ width="520" }
  <figcaption markdown="span">Flush LVL beam at joist depth: joists on both sides hang on face-mount hangers. The beam is one Count takeoff with the length in the name; hangers are counted by the number of joist ends on it. Photo: plasticinehouse.com, [source](https://plasticinehouse.com/how-far-can-a-lvl-beam-span-without-support/), found via Pinterest.</figcaption>
</figure>

<figure markdown>
  ![Flush and dropped beam in section](../../../assets/images/framing/beam-flush-dropped.svg)
  <figcaption markdown="span">Flush and dropped beam, section across the beam. A flush beam sits level with the joists: the joists hang on hangers, the ceiling stays flat, rows `Beam (3) Flush` and Hangers. A dropped beam sits under the joists: no hangers at the beam, it shows below the ceiling, a plain `Beam (3)` row. C = points x plies.</figcaption>
</figure>

## What it is

A beam is a floor or roof beam that carries joists, rafters or posts: `(2) 2x10`, `(3) 1 3/4 x 11 7/8 LVL`, `5 1/4 x 11 7/8 PSL`, `5 1/2 x 14 GL`. A steel beam is by others, but the wood nailer on it is ours: [Steel Beam Web Fillers](details/steelbeams.md). A header over an opening is [Headers](../../vertical/openings/headers.md); a beam between doubled rafters in the roof is [Roof Header](../roof-framing/header.md). Only `Flush` goes into the Label, and only when the schedule marks the beam as flush (at joist depth, on hangers): `Beam (2) Flush`. A dropped beam (below the joists) is a plain `Beam (n)`; the word `Dropped` is not written in the Label.

## Where to find it on the plans

| Sheet | What to take |
| --- | --- |
| S framing plan of the floor | marks (`FB1`, `B2`, `H5`), location, span, bearing at both ends |
| Beam schedule (S5xx, S6xx) | size, plies, material by mark. No schedule - build the legend yourself from the labels on the plan |
| Sections, details | flush or dropped, bearing, hangers, PSL and squash blocks under the ends |
| General notes | EWP by others, nailer on steel beams, lumber grade |

## Size when there is no beam schedule { #default-sizes }

The mark and size from the S sheet always win. If there are none, use the E-Wood defaults by span for flush beams and the garage center beam:

| Beam | 6'-9' | 9'-12' | 12'-14' | 14'-16' | 16'-18' |
| --- | --- | --- | --- | --- | --- |
| Flush under the floor | `(2) LVL` at joist depth | `(2) LVL` at joist depth | `(3) LVL` at joist depth | `(3) LVL` at joist depth | `(3) 14" LVL` |
| Flush under the floor and roof (under an exterior wall) | `(3) 9-1/2" LVL` | `(3) 11-7/8" LVL` | `(3) 14" LVL` | `(3) 16" LVL` | `(3) 18" LVL` |

| Garage center beam | 22' | 24' | 26' |
| --- | --- | --- | --- |
| Floor above | `(3) 16" LVL` | `(3) 18" LVL` | `(3) 24" LVL` |
| Ceiling only | `(3) 14" LVL` | `(3) 16" LVL` | `(3) 18" LVL` |

Up to 6' and headers in walls: [full table on the Headers page](../../vertical/openings/headers.md#default-sizes).

## How to measure in OurPlanCore

Beam tool (B), framing sheet with the F point. Draw a line along the beam centerline from bearing face to bearing face; the length appears in the name by itself.

- The app does the rounding: up to 8' inclusive it rounds up to the whole foot, longer rounds up to the next even foot (9.2' gives 10, 12.1' gives 14). Do not add feet yourself.
- One built-up beam = one point with `(n)` in the name. Do not place n points and `(n)` at the same time. The multiplication by plies is done in the DFL, not in the tree.
- Draw every beam that is not part of the wall panels. Every mark on every floor where it is shown.
- A mark with the letter H (`H5`) can be a beam by its role; do not move it to `headers` just because of the letter.
- Ledger, rim, blocking, nailer are separate Lines in `details`, not beam points.
- Repeat Beam (the button next to Beam) draws several separate beams in a row without picking the tool again.

## Tree name and DFL row

Path: `framing/<floor> framing/beams/<mark or size> <length>`. The size for a mark comes from the LG legend (`B2 - (3) 2x10`) on export.

| Tree name | A (Label) | B (material) | C | D | E |
| --- | --- | --- | --- | --- | --- |
| `beams/FB1 8` | `Beam (2) Flush` | `2x10` | points x 2 | `8` | `FB1 per S601` |
| `beams/(3) 1 3/4 x 11 7/8 LVL 14` | `Beam (3)` | `1 3/4 x 11 7/8 LVL` | points x 3 | `14` | |
| `beams/B2 14` + LG `B2 - (3) 2x10` | `Beam (3)` | `2x10` | points x 3 | `14` | `B2` |
| `beams/int 4x10 4` | `Beam` | `4x10` | points | `4` | |
| `beams/H5 8` | `Beam (2)` | per schedule | points x 2 | `8` | `H5` |

`(n)` at the end of the Label is the number of plies in one beam. Column C counts every board: C = points x n. Two `(3)` beams give C = 6, not 2. The same rule applies to [Post](post.md) and to doubled and tripled rafters.

Hangers for beams: by the built-up width and condition (face, top, concealed, skew), for every end that hangs on another beam or wall. Selection: [Hangers](../../../reference/hangers.md); how to write it in B: [hardware format in the DFL](../../../reference/hangers.md#dfl-format). Exterior and on P.T.: `Zmax` as a separate word.

Export: the BM button on the XL strip replaces only the beam rows on the floor worksheet; template rows stay. The `C_BeamsSort` macro sorts by mark and length.

??? note "Built-up LVL: actual width"
    | Written as | Actual size |
    | --- | --- |
    | `(2) 1 3/4 x 9 1/2 LVL` | `3 1/2 x 9 1/2` |
    | `(3) 1 3/4 x 9 1/2 LVL` | `5 1/4 x 9 1/2` |
    | `(4) 1 3/4 x 9 1/2 LVL` | `7 x 9 1/2` |

    The width of the pack sets the hanger (`HU412` for `3 1/2 x 11 7/8`, `HGUS7.25/12` for `7 x 11 7/8`). On EWP jobs (we count only LVL, PSL, GL, I-joists) regular 2x beams are not included: [EWP / Capital](../../../work-types/ewp-capital.md).

## Common mistakes

- A mark missed on one of the floors: the same `FB7` is on both S102 and S103.
- Feet "for bearing" added to the tool length - the rounding is already done.
- A pack of three LVLs written as three points plus `(3)` in the name: triple count.
- C of a `Beam (3)` row holds the number of beams without x 3: a third of the boards is ordered.
- PSL or squash blocks under the beam ends per schedule not counted (2 became 4).
- Hangers not on both ends, or counted by purchase boards after cutting; the model does not match the detail (`U210-2`, not `LUS210-2`).
- A beam inside a wall panel drawn on a panel job.
- Tri-Force beams and beams with steel plates keep inch fractions in B: write the nearest foot.
- [All floor framing mistakes](../../../start/common-mistakes.md#floor)

## Example

```text
framing/
  2nd floor framing/
    beams/
      FB1 8                        6 points
      FB1 10                       2 points
      (3) 1 3/4 x 11 7/8 LVL 14    3 points
```

| A | B | C | D | E |
| --- | --- | --- | --- | --- |
| `Beam (2) Flush` | `2x10` | 12 | 8 | `FB1 per S601` |
| `Beam (2) Flush` | `2x10` | 4 | 10 | `FB1` |
| `Beam (3)` | `1 3/4 x 11 7/8 LVL` | 9 | 14 | `S102` |
| `Hangers` | `HHUS5.50/12` | 6 | pcs | `9/S501` |

<figure markdown>
  ![Excel example - Beam (A:H)](../../../assets/images/excel-examples/beam.png){ width="792" loading="lazy" }
  <figcaption markdown="span">The 8 ft and 10 ft orders for Beam (2) Flush have separate rows.</figcaption>
</figure>

C = points x plies: 6 x 2 = 12, 2 x 2 = 4, 3 x 3 = 9. The hangers in the example are for the three `(3) 1 3/4 x 11 7/8 LVL` beams (a 5 1/4 x 11 7/8 pack), both ends hang: 3 x 2 = 6. The model follows the pack width from the [Hangers](../../../reference/hangers.md#tables) table; `HU412` would fit only a `(2)` pack 3 1/2" wide.

## See also

- [Post](post.md), [Joist](joist.md), [Steel Beam Web Fillers](details/steelbeams.md)
- [Hangers](../../../reference/hangers.md), [Quantity benchmarks](../../../reference/quantity-benchmarks.md)
- [Takeoff item labels](../../../reference/takeoff-items.md)
