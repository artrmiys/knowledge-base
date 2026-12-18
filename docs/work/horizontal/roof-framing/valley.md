# Valley (ендова)

<figure markdown>
  ![Valley rafters выделены зелёным](../../../assets/images/confluence/confluence-143.png)
  <figcaption markdown="span">Архивный 3D-вид: зелёным выделены valley rafters, внутренние рёбра, где два ската сходятся вогнутым углом. Вверху крыша в плане: valley идёт от угла стыка стен к коньку.</figcaption>
</figure>

<figure markdown>
  ![Valley rafter с jack rafters в чердаке](../../../assets/images/photos/roof/valley-rafters-attic-habs.jpg)
  <figcaption markdown="span">Valley rafter идёт по диагонали от угла к коньку, в него с двух сторон упираются jack rafters. Фото: HABS, Library of Congress, Public domain, <a href="https://commons.wikimedia.org/wiki/File:ROOF_FRAME,_EAST_SLOPE,_DETAIL_SHOWING_VALLEY_RAFTERS_FOR_PORCH_TOWER_-_Cedar_Park,_Cumberstone_Road_on_West_River,_Cumberstone,_Anne_Arundel_County,_MD_HABS_MD,2-CUMB.V,1-19.tif">источник</a>.</figcaption>
</figure>

## Что это

Valley - наклонное внутреннее ребро, где два ската сходятся вогнутым углом (пристройка, L-образный план, dormer). Valley rafter несёт jack rafters обоих скатов, поэтому глубже common rafter. Наружное ребро - [Hip](hip.md). При overframe вместо valley rafter идут sleepers по нижней крыше: [Overframes](overframes.md). У truss-крыши valley - набор valley trusses by others.

## Где искать на чертежах

| Лист | Что взять |
| --- | --- |
| Roof plan (A) | линии valley, уклоны скатов, где dormer или пристройка |
| Roof framing plan (S) | stick valley rafter или overframe, сечение, марка |
| Sections | подъём, наклонная длина, опирание низа valley |
| Details | hangers jack rafters к valley, ice and water в ендове (не наш scope, если не указано) |

## Как мерить в OurPlanCore

Инструмент Beam (B) по линии valley на листе roof framing с точкой F. Плановая длина короче настоящей: умножить на коэффициент из таблицы на странице [Hip](hip.md) (для 45 градусов в плане: 6:12 даёт 1.061, 8:12 даёт 1.106) или взять длину с разреза. Программа округляет до заказной длины.

1. Одна valley = одна точка; двойная valley (dormer на большом скате) - `(2)` в имени.
2. Valley у overframe не рисуется как rafter: там Line по sleepers.
3. Sheathing нижней крыши под пристройкой - по детали, не вычитать и не дублировать автоматически.

<figure markdown>
  ![Инструмент Beam](../../../assets/images/ourplancore/v3/measure-beam.png)
  <figcaption markdown="span">Инструмент Beam (пример на балке перекрытия демо-проекта): две точки по элементу, линейка показывает длину 49,11 ft, программа округляет её до заказной и создаёт Count-позицию с длиной в имени, здесь `FB1 50`.</figcaption>
</figure>

<figure markdown>
  ![Valley rafter на плане крыши](../../../assets/images/roof/valley.svg)
  <figcaption markdown="span">Valley на плане: два ребра от внутренних углов к концу конька пристройки, jack rafters упираются с обоих скатов. Длина доски = длина на плане x коэффициент hip и valley.</figcaption>
</figure>

## Как назвать в дереве и строка DFL

Путь: `framing/roof framing/beams/valley <сечение> <длина>`. В DFL valley идёт строкой `Valley plates`: C - число досок, D - чётная заказная длина. Valley, который на плане помечен маркой балки (`RB1`), пишется `Valley Beam (n)`.

| Имя в дереве | A (Label) | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| `beams/valley 2x12 16` | `Valley plates` | `2x12` | точки | `16` | `S201` |
| `beams/valley (2) 2x12 14` | `Valley plates (2)` | `2x12` | точки x 2 | `14` | dormer |
| `beams/RB1 (2) 1 3/4 x 16 LVL 20` | `Valley Beam (2)` | `1 3/4 x 16 LVL` | точки x 2 | `20` | `RB1` |
| `details/sleepers` | `Sleepers` | `2x6` | `=ОКРВВЕРХ(G/D;1)` | `16` | overframe |

## Частые ошибки

- Valley посчитан у truss-крыши или у overframe как rafter.
- Длина с плана без коэффициента.
- Jack rafters обоих скатов к valley не учтены.
- Valley и hip перепутаны.
- Flashing ендовы добавлен без scope: [Flashing](../../sheathing-and-misc/flashing.md).
- [Все ошибки по крыше](../../../start/common-mistakes.md#roof)

## Пример

| A | B | C | D | E |
| --- | --- | --- | --- | --- |
| `Valley plates` | `2x12` | 2 | 16 | `S201, pitch 8:12` |
| `Rafters 16" o.c.` | `2x10` | 18 | 12 | `jack rafters at valley` |

<figure markdown>
  ![Пример в Excel - Valley (ендова) (A:H)](../../../assets/images/excel-examples/valley.png){ width="792" loading="lazy" }
  <figcaption markdown="span">Длины досок для Valley plates и jack rafters указаны в D.</figcaption>
</figure>

## См. также

- [Hip](hip.md), [Ridge](ridge.md), [Overframes](overframes.md), [Dormer](dormer.md)
- [Ridge / Valley / Hip (обзор)](../../sheathing-and-misc/ridgevalleyhip.md), [Hangers](../../../reference/hangers.md)
