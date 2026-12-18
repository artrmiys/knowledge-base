# EWP / Capital

**EWP (Engineered Wood Products)** - заводские инженерные материалы каркаса:
I-joists, LVL / PSL / LSL / GL балки и engineered rim. Есть два противоположных
заказа: "только EWP" (Capital-тип) и "всё, кроме EWP" (`Frame. EWP by others`).

<figure markdown>
  ![Разрез перекрытия: что считаем в заказе EWP only](../assets/images/work-types/ewp-capital.svg)
  <figcaption markdown="span">EWP only на разрезе перекрытия: считаем I-joists, балку LVL/PSL/GL, engineered rim и hangers к ним (зелёные номера). Стены 2x, subfloor, фермы, ties и гвозди - нет (красные).</figcaption>
</figure>

<figure markdown>
  ![I-joists перекрытия опираются на балку над стойкой](../assets/images/photos/work-types/ijoists-on-beam-post.jpg){ width="520" }
  <figcaption markdown="span">EWP на стройке: I-joists лежат на клеёной балке, балка на клеёной стойке с металлическим post cap, на заднем плане стальные open web joists. В заказе "только EWP" считаем I-joists, балку и hangers к ним; стальные joists - нет, стойку - по чертежу. Фото: redbuilt.com, [источник](http://www.redbuilt.com/commercial-systems/i-joists), найдено через Pinterest.</figcaption>
</figure>

## Что это за материалы

| Материал | Что это | Где |
| --- | --- | --- |
| I-joist | OSB-стенка и LVL/OSB-полки; лёгкая балка перекрытия (TJI, LPI, BCI, RFPI, Nordic) | Полы, плоские крыши |
| LVL | Клееный шпон; прочный, стабильный | Балки, headers, rim под нагрузкой |
| PSL | Parallel strand lumber; высокая несущая | Балки, колонны |
| LSL | Laminated strand; часто rim и короткие балки | Rim, headers |
| GL / Glulam | Клееные ламели; часто exposed | Большие пролёты |

Детали по продуктам - [Joist](../work/horizontal/floor-framing/joist.md)
и [Beam](../work/horizontal/floor-framing/beam.md).

## EWP only (Capital-тип)

**Считать:** I-joists, балки LVL / PSL / GL, engineered rim и blocking в LFT,
hangers к ним; возможно колонны и stringers лестниц.

**Не считать:** обычный 2x, фермы, ties (CS, MST и подобные), гвозди,
соединители лестниц, если scope прямо не просит.

Правила:

- TJI серия как показана: 110 не превращается в 230.
- Большинство hangers top mount; joists глубже 16" берут HIT, не ITS.
  Над стенами с двойным гипсом (firewall) у лестниц и шахт - DHU / DGU
  отдельной строкой - [Hangers](../reference/hangers.md).
- Rim: если LVL нигде не указан, не предполагать `1-3/4 LVL Rim`; по умолчанию
  `Rim` или продукт с пометкой assumed. Толщины rim 1-1/8" OSB, 1-1/2" LSL,
  1-3/4" LVL - [Rim Board](../work/horizontal/floor-framing/details/rim.md).
- Rim и continuous blocking в этом заказе остаются в `LFT`: rim `x 1.05`,
  blocking без фактора; rim не режется на доски по 16'. Фактор `1.05` -
  **только для EWP-only**. В обычной framing-книге (Frame, COM, residential)
  `Rim Board` - это доски по 16' через `=CEILING(G/D,1)` без отдельного
  запаса: [Rim Board](../work/horizontal/floor-framing/details/rim.md),
  [Формулы](../reference/formulas.md).
- Одинаковый этаж: нота `4th floor frame is identical to 3rd floor`, но
  материалы перечислить.

## Обратный случай: Frame. EWP by others {#ewp-by-others}

Пометка `Frame. EWP by others` в папке проекта: клиент поставляет EWP сам,
мы считаем весь остальной каркас.

**Считать:** стены, проёмы, обшивка, площади, все posts (в том числе под
EWP-балками), headers из 2x, кровля, eaves, truss heel, крепёж.

**Не считать:** I-joists, LVL / PSL / LSL балки и headers, engineered rim.
Строки с EWP убрать, не оставлять нулевыми.

**Исключения (чек-лист):**

- **Assumed LVL включаем всегда.** Если LVL назначили мы сами, потому что на
  чертежах нет марки (header длинного окна без марки, ridge), он остаётся в
  книге с `assumed`: в поставке EWP клиента его нет.
- **`EWP Floors by others`** уже, чем `EWP by others`: by others только то,
  что нарисовано на layout перекрытий (I-joists, балки и rim этих
  перекрытий). Attic, roof и stick porch вместе с их LVL остаются нашими.

Правила:

- Нота в шапке `All EWP products are by others`. Шаблонная нота
  `Walls are panels by others` удаляется, если panel scope нет.
- Hangers к EWP не считаем; остальной крепёж как обычно: снаружи и на P.T.
  Zmax, ties к фермам под обшивкой без Zmax.
- Furring и rainscreen, если они под вопросом, как optional с нотой-причиной.
- Posts под EWP-балками всё равно наши: по schedule, с cap и base.

## Частые ошибки

- EWP посчитан при `EWP by others` или не посчитан при EWP only.
- При `EWP Floors by others` выброшены LVL кровли, attic и porch, или убран assumed LVL.
- Rim `x 1.05` в LFT перенесён в обычную framing-книгу.
- Rim записан как LVL без указания.
- Hangers по закупочным доскам, а не по сборкам.
- Все ошибки по перекрытиям - [Частые ошибки](../start/common-mistakes.md#floor).

## Пример

```text
Takeoffs/
  framing/2nd floor framing/joists/11 7/8 TJI 210 16"
  framing/2nd floor framing/beams/(2) 1 3/4 x 11 7/8 LVL 14
  framing/2nd floor framing/details/rim
  framing/2nd floor framing/posts/C4 9.0
```

<figure markdown>
  ![Пример в Excel - EWP / Capital (J:L)](../assets/images/excel-examples/ewp-capital.png){ width="377" loading="lazy" }
  <figcaption markdown="span">В примере есть только имена позиций. В Excel они идут в J. Количество и единица появятся после замера.</figcaption>
</figure>

## См. также

- [Joist](../work/horizontal/floor-framing/joist.md), [Beam](../work/horizontal/floor-framing/beam.md), [Rim Board](../work/horizontal/floor-framing/details/rim.md), [Hangers](../reference/hangers.md)
- [Правила клиентов и типов заказов](../start/client-rules.md)
- [COM Commercial](com.md), [Residential](residential.md)
