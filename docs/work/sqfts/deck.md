# Deck SQFT (площадь открытой деки)

<figure markdown>
  ![Разрез deck: ledger, joists, beam на posts, decking, railing](../../assets/images/sqfts/deck.svg)
  <figcaption markdown="span">Deck: ledger к дому, joists на hangers, beam на posts, decking, railing. Площадь настила - Area `deck`; каркас и railing - по своим страницам.</figcaption>
</figure>

## Что это

Deck - открытая наружная площадка без крыши на своём каркасе. Площадь
настила даёт decking, sleepers и underlayment по детали; каркас (ledger,
joists, beams, posts) считается на странице
[Deck / Porch / Balcony Frame](../deck/deck-porch-balcony-frame.md).
На многих COM jobs deck не входит в scope: проверь, а не предполагай. Общие
правила замера - [Floor SQFT, раздел правил](1st2nd.md#rules).

## Где искать на чертежах

| Лист | Что взять |
| --- | --- |
| Floor plan / site plan (A) | Контур deck, лестницы |
| Deck framing plan, details (S) | Ledger, joists, beams, posts, attachment (bolts, screws) |
| Details (`d`) | Decking материал, sleepers, underlayment, railing |
| Scope | Есть ли deck в заказе |

## Как мерить в OurPlanCore

1. Area по контуру настила на плане (точка W). Имя `deck`; несколько дек
   одного типа - полигоны в одной позиции, разные типы - разные позиции.
2. Лестницы deck не входят в площадь: стрингеры и ступени отдельно.
3. Railing - Line по открытому периметру, в `trims` или `framing` по
   принятому дереву.

## Как назвать в дереве и строка DFL

| Имя в дереве | Строка DFL | Материал | Unit | Формула |
| --- | --- | --- | --- | --- |
| `sqfts/deck` | Front Page, `Deck` | | `SQ FT` | как измерено |
| `sqfts/deck` | `Decking` | composite / `5/4x6 P.T.` по spec | `SQ FT` | `=ОКРВВЕРХ(W*D*units*1.1;10)`: площадь одной деки x units x 1.1; меньше 50 - вверх до 2 |
| `sqfts/deck` | `Underlayment` | `1/2"` по детали | `4x8` | `=ОКРВВЕРХ(SQFT/32*1.1;1)` |
| Line по краю | `Posts at Rails` | `4x4 P.T.`, посты 4' | `4` (длина поста) | длинные перила: `=ОКРВВЕРХ(LFT/6;1)+1` |
| та же линия | строки перил по типу | по детали | `LFT`, `pcs`, `unit` | [Railing](../deck/railing.md) |

## Частые ошибки

- Deck посчитан, хотя не в scope (или наоборот).
- LVL rim поставлен по умолчанию: только когда к нему крепится deck.
- Railing и stairs забыты; guards отдельной строкой.
- Площадь deck приписана к этажу дома.
- Decking без запаса 1.1 или в `LFT` вместо `SQ FT`.

Все ошибки по площадям: [common-mistakes](../../start/common-mistakes.md#sqft).

## Пример

```text
Takeoffs/Main/sqfts/
  deck       Area   240 SF   (20' x 12', перила по трём сторонам 44 LFT)
Ground Decks Framing List
Decking         5/4x6 P.T.      270   SQ FT   240 x 1.1 = 264, вверх до 10
Posts at Rails  4x4 P.T.          9   4       44 / 6 = 7.3, вверх 8, плюс 1
```

<figure markdown>
  ![Пример в Excel - Deck SQFT (площадь открытой деки) (A:H)](../../assets/images/excel-examples/deck.png){ width="792" loading="lazy" }
  <figcaption markdown="span">Под заголовком Decking and Railing показаны настил и стойки ограждения.</figcaption>
</figure>

## См. также

- [Deck / Porch / Balcony Frame](../deck/deck-porch-balcony-frame.md), [Railing](../deck/railing.md), [Anchor Bolts](../deck/anchor-bolts.md)
- [Rails and Decking](../exterior-trims/rails-decking.md), [Porch](porch.md), [Balcony](balcony.md)
