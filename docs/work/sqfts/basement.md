# Basement SQFT (площадь подвала)

<figure markdown>
  ![План подвала с областью Area base](../../assets/images/sqfts/basement.svg)
  <figcaption markdown="span">Area подвала по контуру плиты, имя `base`. Площадь нужна для Front Page и для того, что лежит на плите: sleepers, underlayment, insulation по сборке.</figcaption>
</figure>

## Что это

Basement SQFT - площадь нижнего уровня на плите. В отличие от этажей выше,
здесь обычно нет subfloor на joists: площадь тянет over-slab слои (sleepers,
underlayment, rigid) только когда assembly их показывает. Каркас стен подвала
(studs, P.T. plates, box sheathing) - отдельная страница
[Basement Walls](../vertical/walls/basement.md). Общие правила замера -
[Floor SQFT, раздел правил](1st2nd.md#rules).

## Где искать на чертежах

| Лист | Что взять |
| --- | --- |
| Basement plan (`a100 base`) | Контур плиты, лестничный проём, mech зоны |
| Foundation plan (`s101 f`) | Что бетон, что дерево; existing или podium |
| Floor assemblies (`ft`), sections | Over-slab: sleepers, underlayment, insulation |
| Code / finish notes | Finished basement или нет |

## Как мерить в OurPlanCore

1. Area по контуру плиты на листе `a100 base` (точка W). Имя `base`
   (не `bsmt`): токен уходит в `sqfts`.
2. Подвал под частью дома - только эта часть; crawl space отдельно, если
   нужен.
3. Existing или podium условия не считать стандартными панелями без деталей.

## Как назвать в дереве и строка DFL

| Имя в дереве | Строка DFL | Материал | Unit | Формула |
| --- | --- | --- | --- | --- |
| `sqfts/base` | Front Page, `Basement` | | `SQ FT` | как измерено |
| `sqfts/base` | `Sleepers 16" o.c.` | `2x4 P.T.` по детали | `LFT` | `=ОКРВВЕРХ(SQFT*12/16*1.1;10)`: на 1 SQ FT при шаге 16" идёт 12/16 = 0.75 LFT; шаг 24": 12/24 = 0.5 |
| `sqfts/base` | `Plywood` / `Underlayment` over slab | по assembly | `4x8` | `=ОКРВВЕРХ(SQFT/32*1.1;1)` |
| `sqfts/base` | `Insulation` over slab | `2" XPS Insulation` по assembly | `SQ FT` | SQFT x 1.1: до 50 вверх до 2, от 50 вверх до 10 |

## Частые ошибки

- Plywood и sleepers на плите пропущены, потому что "там бетон".
- Sleepers посчитаны по периметру или "на глаз": длина идёт от площади и шага.
- Имя `bsmt` вместо `base`: площадь не ушла в `sqfts`.
- Подвал посчитан по контуру 1st floor, а не по плите.

Все ошибки по площадям: [common-mistakes](../../start/common-mistakes.md#sqft).

## Пример

```text
Takeoffs/Main/sqfts/
  base      Area   1620 SF   (a100 base)
Basement
Sleepers 16" o.c.   2x4 P.T.    1340   LFT   8/A500          1620 x 12/16 x 1.1 = 1336.5, вверх до 10
Plywood             3/4" T&G      56   4x8   over sleepers   1620 / 32 x 1.1 = 55.7
```

<figure markdown>
  ![Пример в Excel - Basement SQFT (площадь подвала) (A:H)](../../assets/images/excel-examples/sqfts-basement.png){ width="792" loading="lazy" }
  <figcaption markdown="span">Одна площадь 1 620 SQ FT даёт длину sleepers в LFT и количество листов plywood.</figcaption>
</figure>

## См. также

- [Floor SQFT](1st2nd.md), [Basement Walls](../vertical/walls/basement.md)
- [Box Sheathing](../vertical/sheathing/box-sheathing.md), [Subfloor](../horizontal/floor-framing/subfloor.md)
