# Shear Wall (стена жёсткости)

На структурном плане найди **марку SW и две границы участка**. По длине
этого участка считаем обшивку. Отдельные символы крепежа отмечаем точками.

<figure markdown>
  ![Два участка SW1-1 по 8 и 6 футов и две точки HD1 на копии плана](../../../assets/images/sheathing/shear-wall-plan.svg){ .kb-detail-pair }
  <figcaption markdown="span">Учебный план до и после замера. Зелёным выделены два участка SW1-1. Треугольники HD1 отмечают два узла крепления. В своём проекте проверь символы по легенде.</figcaption>
</figure>

## Как читать план { #plan }

1. **Найди выноску.** На рисунке `SW1-1` стоит в шестиугольнике. Проследи линию от марки до стены. Короткие поперечные штрихи ограничивают участок. В другом комплекте границы могут быть заданы размером или концами выделенной полосы.
2. **Сверь разрывы.** Здесь участки заканчиваются у косяков двери. Обведи 8' и 6' отдельно в одной позиции `SW1-1`. Получится **14 LFT**. Проём 3' уже исключён. Если одна размерная линия SW проходит через проём, проверь границы по детали и правила для `perforated`.
3. **Отдели крепёж.** В этом примере `HD1` есть только по краям. Поставь две точки Count на треугольниках. Количество изделий в каждом узле возьми из [Holdowns](holdowns.md) и детали проекта.

<figure markdown>
  ![SW1-1, 14 LFT, 5 x 4x8](../../../assets/images/excel-examples/sw-plan.png){ width="792" loading="lazy" }
  <figcaption markdown="span">Для примера возьмём 15/32" Ply с одной стороны и H = 9 футов. Из 14 LFT после запаса и округления получится 5 листов 4x8.</figcaption>
</figure>

## Что это

Shear wall передаёт горизонтальные нагрузки от ветра и землетрясений.
Каркас уже замерен в `walls`. В `shear walls` отмечаем участки с требованиями
к обшивке, креплению и blocking. Если та же стена отмечена как
[BW](../walls/bearing-walls.md), длину каркаса второй раз не добавляй.

## Где искать на чертежах

| Источник | Что проверить |
| --- | --- |
| Shear Wall Plan или Framing Plan | Корпус, масштаб именно этого вида, легенду SW и HD, марки, размеры и границы |
| Notes и этаж в schedule | `Walls below` или `walls above`. На плане перекрытия 2-го этажа с `walls below` строка `1ST-2ND` относится к стенам 1-го этажа |
| Shear Wall Schedule | Точную марку, этаж, материал, толщину, стороны, слои, blocking, nailing и шаг анкеров |
| Wall section, SW и HD details | Высоту стены, стыки, концы, опирание и крепление через перекрытие |

В [фрагменте таблицы SW](../../../assets/images/confluence/confluence-153.png) у `SWG7B` и `SWG4B`
одинаковые `5/8" GYPSUM BOARD` и `6d COOLER`. Шаг крепежа разный, 7" и 4".
У `SWG79` пометка `2-PLY` указывает число слоёв. Сторону обшивки проверь
отдельно по детали. Обозначение `P` для perforated само по себе число сторон не задаёт.

### Две стены на углу { #corner }

<figure markdown>
  ![Угол SW4-1 и SW4-2. В плане по 8 футов, в таблице одна и две стороны](../../../assets/images/sheathing/shear-wall-corner.svg){ .kb-detail-pair }
  <figcaption markdown="span">Учебный пример двух внутренних стен. На общем конце показан один HD1. У каждой марки своя строка, хотя обе длины равны 8 LFT. Число сторон в этом примере задано таблицей.</figcaption>
</figure>

| Марка | Стороны по условию | Line | Площадь при H = 9' |
| --- | --- | --- | --- |
| `SW4-1` | Одна | 8 LFT | 8 x 9 = 72 SQ FT |
| `SW4-2` | Обе | 8 LFT | 8 x 9 x 2 = 144 SQ FT |

<figure markdown>
  ![SW4-1 / SW4-2, 8 LFT, 3 / 5 x 4x8](../../../assets/images/excel-examples/sw-corner.png){ width="792" loading="lazy" }
  <figcaption markdown="span">В примере обе стены обшиты 15/32" Ply. Для SW4-2 множитель 2 применён только в C. С запасом 10% получаем 3 и 5 листов 4x8.</figcaption>
</figure>

## Как мерить в OurPlanCore

1. Сделай [копию листа](../../../reference/ourplancore-split-by-sheets.md#copy-dot) в `Struct/Shear`. Если на листе несколько планов, сверь масштаб нужного вида по подписанному размеру.
2. Поставь точку **S** в столбце этажа стены. Для `1ST-2ND` из примера проверь назначение `shear walls/1st floor/shear`. Если та же стена видна на foundation plan, учти её один раз.
3. Выбери **Line** (`L`), введи полную марку. Второй отрезок той же марки на этом этаже добавь через **Record** (`Space`). При смене марки или спецификации создай другую позицию.
4. На этой же копии поставь **Count** (`P`) на каждом символе holdown. Проверь ветку `shear walls/1st floor/holdowns`. У общего конца сверяй число узлов по детали.

### Сколько сторон добавить в DFL { #faces }

| Участок | Что добавить |
| --- | --- |
| Внутренняя SW | Требуемые стороны по schedule. Для двух сторон в примере ниже в G остаётся одна длина, в C стоит `*2`. Если в G уже сумма двух сторон, повторно не умножай |
| Наружная SW | Сверь материал и слой с [Wall Sheathing](wall-sheathing.md). Если наружная сторона уже учтена, добавь только требуемую внутреннюю или недостающий слой |
| [Wall Panels](../walls/wall-panels.md) | Сверь состав поставки по каждой стороне. Добавь только обшивку за пределами panel package |

<figure markdown>
  ![Внутренняя shear wall, обшитая OSB с одной стороны](../../../assets/images/photos/sheathing/sh-shear-wall-interior-osb.jpg)
  <figcaption markdown="span">На фото видна OSB с одной стороны стены. Требования к обратной стороне проверь по SW schedule. Фото: bbaunach, CC BY 2.0, <a href="https://www.flickr.com/photos/93734858@N00/5792759950">источник</a>.</figcaption>
</figure>

## Как назвать в дереве и строка DFL

| Имя в дереве | Строка DFL | Материал | Unit | Формула |
| --- | --- | --- | --- | --- |
| `shear walls/1st floor/shear/SW1-1` | `Shear Walls SW1-1` в блоке стен этажа, одна строка на марку | по schedule, например `15/32" Ply` | `4x8` | `=ОКРВВЕРХ(G*H/32*1.1;1)` |
| `shear walls/1st floor/shear/WSW-C 7-16 OSB DTT2Z` | `Shear Walls WSW-C` | `7/16" OSB` | `4x8` | то же |
| внутренняя SW с двух сторон | `Shear Walls SW-F (2 sides)` | по schedule | `4x8` | `=ОКРВВЕРХ(G*H*2/32*1.1;1)` |
| `shear walls/2nd floor/shear/ext W4B` | `Shear Walls W4B`, только внутренняя сторона | по schedule | `4x8` | как у односторонней |
| отдельно | `Draft Stop` | из легенды roof plan | `SQ FT` | не из суммы SW, см. [Gable Sheathing](gable.md) |

Что стоит в формуле:

- **G** - длина SW в LFT (остаётся длиной, площадь в G не пишется).
- **H** - высота стены этажа в футах, та же, что в имени стены
  (`ext 2x6 9.09` даёт H = 9.09). Стена от перекрытия до перекрытия - H =
  floor-to-floor.
- `G x H` - площадь стороны, `/32` - листы `4x8`, `x 1.1` - запас.
- В E - сторона и лист: `int S5.01`, `int one side`.

Имя = марка плюс подтверждённые отличия (материал, толщина, крепёж).
Полоса XL, кнопка SW, заполняет строки Shear Walls и Holdowns в блоке стен этажа.

## Частые ошибки

- Две стороны удвоены дважды (и в длине, и `*2` в формуле), или `P` прочитано как две стороны.
- В H стоит высота другого этажа или floor-to-floor вместо высоты стены.
- Строки schedule с разной спецификацией слиты по длине.
- Этаж SW взят по листу, а не по notes "walls below": SW ушла на этаж выше.
- Draft stop чердака скопирован из суммы shear walls.
- FRT для demising SW поставлен автоматически; FRT только по правилам наружной стены.
- A35 и прочие клипсы добавлены по привычке, а не по детали.

Все ошибки: [common-mistakes](../../../start/common-mistakes.md#holdowns).

## Пример

Отдельный пример выгрузки для трёх марок на первом этаже.

```text
Takeoffs/Main/shear walls/1st floor/shear/
  SW1-1                      Line   86 LFT
  WSW-C 7-16 OSB DTT2Z       Line   42 LFT
  ext W4B                    Line  118 LFT
Takeoffs/Main/shear walls/1st floor/holdowns/
  HDU11 SB1x30 S2.2          Count  14

1st Floor Walls (высота стены 9.09')
Shear Walls SW1-1     15/32" Ply    27   4x8   int S5.01    86 x 9.09 / 32 x 1.1 = 26.9
Shear Walls WSW-C     7/16" OSB     14   4x8   int S5.01    42 x 9.09 / 32 x 1.1 = 13.1
Shear Walls W4B       15/32" Ply    37   4x8   int one side 118 x 9.09 / 32 x 1.1 = 36.9
```

<figure markdown>
  ![Пример в Excel - Shear Wall (стена жёсткости) (A:H)](../../../assets/images/excel-examples/shear-wall.png){ width="792" loading="lazy" }
  <figcaption markdown="span">В G стоят длины участков, в H высота 9.09 фута. В C получилось 27, 14 и 37 листов.</figcaption>
</figure>

## См. также

- [Holdowns](holdowns.md) - анкеровка SW, правило 1 к бетону и 2 через перекрытие
- [Wall Sheathing](wall-sheathing.md), [Demising Walls](../walls/demising.md)
- [Anchor Bolts](../../deck/anchor-bolts.md), [Hardware catalog](../../../reference/hardware-catalog.md)
