# Roof Types (тип кровли и её слои)

<figure markdown>
  ![Типы кровли и их строки DFL](../../assets/images/roof/roof-type.svg)
  <figcaption markdown="span">Четыре типа кровли: имя площади в дереве и строки, которые тянет каждый тип. У flat все слои по одной площади, каждый своей строкой.</figcaption>
</figure>

## Что это

Тип кровли задаёт, какие площадные материалы идут в DFL поверх каркаса:
скатная под shingles, скатная под металл, плоская под мембрану, canopy и
мелкие кровли. Каркас (фермы, rafters) описан на страницах Roof Framing,
настил - на [Roof Sheathing](../horizontal/roof-framing/roof-sheathing.md).
Здесь - как не потерять слой, который есть только у этого типа.

## Где искать на чертежах

| Лист | Что взять |
| --- | --- |
| Arch roof plan (`a105 rf`) | Зоны по типам: shingles, metal, flat, canopy; уклоны |
| Roof assemblies (`ft`), specs | Слои flat roof: cover board, insulation (rigid, tapered, XPS), EPDM; alternates |
| Sections (`sec`) | Canopy и stair lid: второй слой настила, tapered, DensGlass снизу |
| Structural notes | Настил под каждый тип: `19/32"`, `1/2" Ply` под металл, `3/4"` flat |

## Типы и их строки

| Тип | Имя в дереве | Что тянет в DFL | Unit |
| --- | --- | --- | --- |
| Скатная под shingles | `sqfts/rf 6` | `Roof Sheathing`, `Clips`; `Felt for Roof` и `Ice and Water (eves&valleys)` только когда кровельные материалы в scope | `4x8`, `pcs`, `SQ FT`, `rolls` |
| Скатная под металл | `sqfts/rf mtl 4` | `Roof Sheathing (metal)` `1/2" Ply`; сам металл by others, `Metal Roofs` только в scope | `4x8` |
| Overframe | `sqfts/overframe 4` | `Roof Sheathing (overframes)`, sleepers по детали ([Overframes](../horizontal/roof-framing/overframes.md)) | `4x8`, sleepers по своей странице |
| Плоская | `sqfts/flat`, `sqfts/ply flat` | `Roof Sheathing at Flat Roofs` `3/4"` и `Cover Board` в листах; `Insulation` (rigid, tapered, XPS: площадь x число слоёв x 1.1) площадью; `EPDM at flat roofs` только когда кровельные материалы в scope, иначе мембрана by others и Note | `4x8`, `SQ FT` |
| Canopy, upper porch | `sqfts/flat canopy` или по блоку canopy | `3/4" T&G`, tapered insulation, снизу `Soffit Gypsum` (`5/8" Ext Gyp`, DensGlass); два слоя = одна строка `Soffit Gypsum (2)` с x 2 в формуле | `4x8`, `SQ FT` |
| Stair lid, mech screen | своя Area | два слоя настила (`1/2" Ply` + `3/4" OSB`), kickers по детали | `4x8` |

Каждый тип - свой контур и свой уклон; уклон соседней крыши не наследуется.
Alternates (shingles и standing seam на одном плане): уточни в Note, что
посчитано, или считай оба как alternate.

## Частые ошибки

- На flat roof пропущены `Cover Board` (Densdeck) и второй слой XPS той же площади.
- Canopy посчитан как кусок main roof без tapered и без нижнего гипса, или два слоя гипса записаны двумя строками.
- Piggyback trusses без sleepers.
- Металл by others, но ply под него не посчитан.
- Shingles и metal на одном плане, выбран один без Note.

Все ошибки по кровле: [common-mistakes](../../start/common-mistakes.md#roof).

## Пример

```text
Takeoffs/Main/sqfts/
  rf 6          Area  5880 SF   (main, shingles)
  rf mtl 4      Area   410 SF   (porch roof, standing seam)
  flat          Area   960 SF   (flat section, EPDM)
Takeoffs/Grge/sqfts/
  rf 4          Area  1420 SF
```

<figure markdown>
  ![Пример в Excel - Roof Types (тип кровли и её слои) (J:L)](../../assets/images/excel-examples/rooftype.png){ width="374" loading="lazy" }
  <figcaption markdown="span">Excel, J:L. Имя замера, количество и единица.</figcaption>
</figure>

## См. также

- [Roof SQFT](../sqfts/roof.md), [Roof Sheathing](../horizontal/roof-framing/roof-sheathing.md), [H-clips](../horizontal/roof-framing/h-clips.md)
- [Overframes](../horizontal/roof-framing/overframes.md), [Canopy](../horizontal/roof-framing/canopy.md), [Ridge / Valley / Hip](ridgevalleyhip.md)
