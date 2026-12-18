# Wall Panels (панельные стены: что считаем)

<figure markdown>
  ![Верхнюю стену поставляют готовой панелью. Под бетонной плитой деревянную стену собирают на месте.](../../../assets/images/walls/wall-panel-package.svg){ .kb-detail-pair }
  <figcaption markdown="span">Замерь обе стены полностью. На схеме два окна, но в DFL попадает одна перемычка (header) под плитой. Верхнюю уже поставляет завод. Состав панели проверь по panel drawings.</figcaption>
</figure>

## Что это

При `Frame. Wall panels` другой подрядчик собирает на заводе и поставляет
готовые участки стен. В DFL включаем то, что бригада устанавливает отдельно
на площадке, и стены, которые она собирает из досок (stick framing).

**Зачем замерять всю стену?** Длина нужна, например, для расчёта дополнительной
обшивки. Если SW schedule требует обшить стену с двух сторон, а завод уже
обшил одну, посчитай только вторую. [Holdowns](../sheathing/holdowns.md)
считай отдельно по точкам на плане.

## Где искать на чертежах

| Источник | Что взять |
| --- | --- |
| Scope-тег проекта (`Frame. Wall panels`), письмо клиента | Panel-job или нет; что клиент хочет видеть loose |
| Разрезы и планы | Какие стены ниже плиты или podium, какие внутри existing frame |
| Wall type schedule, SW schedule | Какая сторона sheathing в панели, какая loose |
| Panel drawings, если есть | Номера панелей, RO, bearing points |
| Details | Headers flush, build-up, короткие и наклонные стены |

## Как мерить в OurPlanCore

Стены меряются как обычно: [Exterior](exterior.md), [Corridor](corridor.md),
[Demising](demising.md), [BW](bearing-walls.md). Отличия panel-job:

1. Headers внутри панелей не рисуются: только flush и loose по scope
   ([Headers](../openings/headers.md)).
2. Sheathing одной стороны уже в панели; отдельно только требуемая вторая
   сторона и loose зоны ([Shear Wall](../sheathing/shear-wall.md)).
3. Stick-участки отмечай отдельными позициями или нотой: под плитой, в
   existing frame, короткие и наклонные.

## Правила E-Wood (подтверждены владельцем 2026-10-09)

| Участок | Что делаем |
| --- | --- |
| Обычная стена в panel package | Заводской каркас не дублируем; считаем loose scope |
| Стена под concrete slab / podium | Считаем stick: studs, plates, headers, sheathing |
| Новая стена внутри existing frame (reconstruction) | Считаем stick по объёму новой работы |
| Короткая стена, irregular sloped wall | Stick-исключение |
| Exterior build-up wall | Возможное исключение; проверяем конструкцию, не исключаем все build-ups автоматически |
| Wood wall рядом с CMU | Может быть panelized; соседство с CMU не повод для optional stick |
| Furring под insulation/siding | Отдельные рейки по detail и scope |
| Shaft, elevator | Всегда фиксируем; материал и package определяем, не теряем из-за `panels by others` |

"Под бетоном" и "на бетоне" различаются: стена, которая стоит P.T. plate
на бетонном основании, может быть panelized; исключение - стены **ниже**
плиты или podium. Границу на mixed-здании определяй по разрезам, не по
имени этажа. Полный список в
[Советах](../../../reference/boss-feedback-rules.md#wall-panels).

## Как назвать в дереве и строка DFL

| Элемент | Проверка перед отдельной строкой |
| --- | --- |
| Studs, plates, corners, in-panel blocking | В package - не считаем; в stick-исключениях считаем полностью |
| Headers, king/jack/cripple | Только flush и loose; слово `special header` само по себе не доказывает loose |
| Sheathing, shear plywood | Какая сторона и слой в панели; loose зоны по details |
| WRB, insulation, exterior gypsum | Могут быть в поставке или field scope; не дублируем и не исключаем без проверки |
| Sill plates, gasket, anchors, holdowns, straps | Свои connections, заводской каркас их не закрывает |
| Double top plate, splice | Часть монтируется в поле: проверяем loose material |
| Box sheathing, truss heel, parapet, gable, roof edge | Каждый узел отдельно; это не часть панели автоматически |
| Beams, posts, hangers, ledgers | Свой structural schedule и scope |

### Reconstruction: existing не значит "не считать" { #reconstruction-existing }

Существующую конструкцию не пересчитываем, а новые стены, замену,
reinforcement, connections и заданные покрытия считаем. Если деталь требует
new subfloor over all existing flooring, включаем всю площадь нового слоя.
Пристройка и ремонт внутри existing frame могут иметь разный scope; слово
`reconstruction` само по себе не включает и не выключает панельное правило.
Подробно: [Reconstruction](../../../work-types/reconstruction.md).

### Когда нужен Optional Stick Frame Walls { #optional-stick }

Оставь блок `Optional Stick Frame Walls`, только если заказчик или руководитель
попросил отдельно оценить сборку стен на месте вместо поставки панелей.
Деревянные стены под плитой входят в основной расчёт. Если панелей в заказе
нет, убери шаблонную ноту `Walls are panels by others`.

## Частые ошибки

- Шахты и стены ниже podium выброшены вместе с панелями.
- Все build-ups автоматически stick; или furring у CMU добавлен как optional.
- Sheathing второй стороны посчитан, хотя одна сторона в панели и второй по schedule нет.
- Headers внутри панелей посчитаны ещё раз.
- `Optional` без объяснения, почему; shown framing назван optional из-за отсутствующего spacing.
- Новый subfloor поверх existing пола пропущен, хотя деталь его требует.

Разбор с примерами: [все ошибки по стенам](../../../start/common-mistakes.md#walls).

## Пример

```text
Note: Walls are panels by others; walls below podium counted as stick framing.
Note: Optional stick frame, if walls are not panels; verify.
Note: New walls within existing frame counted as stick framing.
```

<figure markdown>
  ![Пример в Excel - Wall Panels (панельные стены: что считаем) (A:H)](../../../assets/images/excel-examples/wall-panels.png){ width="792" loading="lazy" }
  <figcaption markdown="span">Заметки идут подряд сразу под заголовком. Для здания на схеме подходит строка 21. Строка 22 нужна при запросе альтернативного расчёта, строка 23 относится к реконструкции.</figcaption>
</figure>

## См. также

- [COM Commercial](../../../work-types/com.md), [Reconstruction](../../../work-types/reconstruction.md)
- [Exterior Walls](exterior.md), [Furring](furring.md), [Shaft Walls](shaft.md)
- [Советы и важные вещи: Wall panels](../../../reference/boss-feedback-rules.md#wall-panels)
- [SBCA: Wall Panels](https://www.sbcacomponents.com/wall-panels)
