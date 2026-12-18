# Truss Heel (полоса обшивки у пятки фермы)

<figure markdown>
  ![Деталь soffit с высотой пятки фермы 1'-7"](../../../assets/images/confluence/confluence-175.png)
  <figcaption markdown="span">Деталь карниза: высота пятки фермы 1'-7" между верхом стены и низом настила, вертикальная полоса 1/2" OSB на пятке, ниже Zip стены, снаружи 2x8 sub-fascia и 1x8 fascia. Высоту берём с такой детали или из truss package. Архивный фрагмент.</figcaption>
</figure>

<figure markdown>
  ![Фермы с поднятой пяткой на верхней доске стены](../../../assets/images/photos/sheathing/raised-heel-truss-at-wall.jpg){ width="480" }
  <figcaption markdown="span">Raised heel: вертикальная стойка пятки фермы над top plate, к стене ферма притянута страпами. Полоса обшивки truss heel закрывает именно этот торец по всей eave-стороне: длина стены на высоту пятки. Фото: greenbuildingadvisor.com, [источник](https://www.greenbuildingadvisor.com/article/raised-heel-trusses-make-better-enclosures), найдено через Pinterest.</figcaption>
</figure>

## Что это

Truss heel - вертикальная полоса обшивки в торце ферм вдоль карнизных
(eave) сторон здания: между верхней доской стены и низом кровельного
настила. Её высота задаётся пяткой фермы (heel height), типично от 0.66 до
3 футов. На gable-сторонах эта полоса уже входит в треугольник фронтона
([Gable Sheathing](gable.md)); на eave-сторонах её легко забыть. Это не
[Box Sheathing](box-sheathing.md) и не soffit.

<figure markdown>
  ![Truss heel у карниза](../../../assets/images/sheathing/truss-heel.svg)
  <figcaption markdown="span">Raised heel фермы на top plate: полоса обшивки по высоте пятки (в имени высота в футах), выше начинается кровля.</figcaption>
</figure>

## Где искать на чертежах

| Лист | Что взять |
| --- | --- |
| Truss profile / truss package | Heel height, границы пятки, bearing condition |
| Roof section, soffit detail (`sec`, `d`) | Высота полосы, материал (часто тот же, что у стены), offset настила |
| Roof plan (`rf`) и план стен (`1st`) | Вдоль каких стен опираются фермы: там и полоса |
| Scope / notes | Фермы by others не отменяют loose-обшивку пятки; проверь scope |

## Как мерить в OurPlanCore

1. Инструмент Line вдоль стен, на которые опираются фермы (eave-стороны),
   на листе плана верхнего этажа или кровли. Единица LFT.
2. Имя несёт высоту пятки в десятичных футах: `trussheel 0.66`,
   `trussheel 1.25`. Разные высоты = разные позиции. Папка `trussheel`
   прямо под корпусом; имя с `trussheel` уходит туда само.
3. Не путай числа: у `eve 24` число в дюймах (вынос), у `prpt 3.4 3 2` это
   высоты парапета, у `trussheel 1.25` высота полосы в футах.
4. Площадь = длина x высота; её считает экспорт (полоса XL, кнопка TH).
   Граница с gable и wall sheathing должна быть явной, без двойного слоя.

## Как назвать в дереве и строка DFL

У полосы своя секция шаблона DFL: **Truss Heel**. G - площадь полосы в SQ FT:
сумма `длина x высота пятки` по всем позициям `trussheel` корпуса.

| Имя в дереве | Строка DFL | Материал | Unit | Формула |
| --- | --- | --- | --- | --- |
| `trussheel/trussheel 1.25` | `Truss Heel Sheathing` | как у стены, например `7/16" Zip` | `4x8` | `=ОКРВВЕРХ(G/32*1.1;1)` |
| та же площадь, Zip | `Tape` | `Zip Tape` | `LFT` | `=ОКРВВЕРХ(G*0.4*1.1;10)` |
| та же площадь, без Zip | `Vapor Barrier` | WRB по спецификации | `SQ FT` | `G x 1.1`; меньше 50 - до 2, иначе до 10 |
| та же площадь | `Insulation` | продукт из wall type | `SQ FT` | `G x 1.1`; строка только при continuous insulation снаружи обшивки |
| длина карнизов `eves rakes/eve ...` | `Blocking at Eves` (секция кровли, только при фермах by others) | `2x6` или по детали карниза | штуки, D = `16` | `=ОКРВВЕРХ(G/D*1.1;1)`, см. [Roof Sheathing](../../horizontal/roof-framing/roof-sheathing.md) |

- Zip или обычный лист - как у наружной стены. При Zip идёт пара
  `Truss Heel Sheathing` + `Tape`, строк `Vapor Barrier` и `Insulation` нет:
  барьер уже в листе. Без Zip идёт `Vapor Barrier`, а `Tape` нет.
- `Insulation` пишется, только если wall type наружной стены несёт continuous
  insulation снаружи обшивки. Утеплитель между стойками и на чердаке by
  others, строки нет.
- Полоса box верхнего этажа под фермами считается здесь, а не строкой
  `Box Sheathing` в стенах верхнего этажа. В стенах остаётся нота
  `Note: Box sheathing is included in Truss Heel section`.
- Stick roof (rafters): пятки нет, секция Truss Heel удаляется. Плоская кровля
  с парапетом: полоса уходит в Parapet Walls ([Parapet](../walls/parapet.md)).

## Частые ошибки

- Полоса на eave-сторонах не посчитана вовсе (gable-стороны есть, eave нет).
- Та же полоса посчитана и в gable, и в trussheel.
- Высота взята из другого дома или прочитана как вынос в дюймах.
- В B строки `Vapor Barrier` записан Tyvek, хотя барьер в спецификации другой; или `Vapor Barrier` оставлен при Zip.
- При Zip забыта строка `Tape`.
- При top chord bearing забыто blocking между фермами вместо ribbon.

Все ошибки: [common-mistakes](../../../start/common-mistakes.md#sheathing).

## Пример

```text
Takeoffs/Main/trussheel/
  trussheel 1.25     Line  236 LFT   (eave-стороны main)
Takeoffs/Grge/trussheel/
  trussheel 0.66     Line   84 LFT

Truss Heel (Main, стены с Zip): G = 236 x 1.25 = 295 SQ FT
Truss Heel Sheathing   7/16" Zip     11   4x8    295 / 32 x 1.1 = 10.1
Tape                   Zip Tape     130   LFT    295 x 0.4 x 1.1 = 129.8
```

<figure markdown>
  ![Пример в Excel - Truss Heel (полоса обшивки у пятки фермы) (A:H)](../../../assets/images/excel-examples/truss-heel.png){ width="792" loading="lazy" }
  <figcaption markdown="span">В G обеих строк одна площадь 295 SQ FT. В C получается 11 листов и 130 LFT ленты.</figcaption>
</figure>

## См. также

- [Gable Sheathing](gable.md), [Box Sheathing](box-sheathing.md), [Eve / Eave](../../sheathing-and-misc/eve.md)
- [Roof Sheathing](../../horizontal/roof-framing/roof-sheathing.md), [Parapet](../walls/parapet.md)
