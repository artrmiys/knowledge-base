# Шаблоны позиций: Residential и Reconstruction

Здесь: вкладка `Templates` с готовыми позициями, у которых уже есть имя, цвет, тип замера и папка; встроенные наборы `Residential` и `Existing / Reconstruction`; как позиция из шаблона сама ложится в папку этажа по точке листа; как вернуть в папки этажей замеры, которые легли в общую папку. Нужно, когда дом меряется стандартным набором позиций (residential, книга A:G) и имена не хочется набирать руками. С версии 3.2, в Lite так же.

<figure markdown>
  ![Позиция из шаблона идёт по точке листа](../assets/images/ourplanecore/template-routing.svg)
  <figcaption markdown="span">Пресет знает свою папку, точка листа даёт этаж. `ext 2x6 x` на листе с точкой W 2 ложится в `walls/2nd floor walls`, `joists x` с точкой F 3 в `framing/3rd floor framing/joists`.</figcaption>
</figure>

## Вкладка Templates: справка { #panel }

Вкладка стоит рядом с `Takeoffs` и `Estimating`. Её показывает модуль `Takeoff Templates`, он включён по умолчанию.

| Что | Где | Что делает |
| --- | --- | --- |
| `Template:` | верх вкладки | выбор набора: `Default`, `Residential`, `Existing / Reconstruction` и свои наборы |
| `Create` | рядом с `Template:` | создаёт позицию из выделенного пресета |
| двойной щелчок по пресету, ПКМ `Create New Takeoff` | дерево пресетов | то же, что `Create` |
| `Phase:` `New`, `Existing`, `Demo` | строка под `Template:`, только у набора `Existing / Reconstruction` | куда идут новые позиции: обычные папки, папка `existing` или `demo` ([ниже](#phase)) |
| ПКМ `Destination Folder...` | пресет | своя папка этого пресета ([ниже](#destination)) |
| ПКМ `Joist Area` | пресет Area | новая позиция будет J Area с обычными настройками joists |
| подсказка пресета | наведите курсор на пресет | `Destination:` папка пресета или `template folder` |
| `Edit` | раскрывающийся блок внизу | `New`, `Rename`, `Delete` для наборов; `Folder`, `Line`, `Area`, `Count`, `Edit`, `Dup`, `Del`, `Reset` для пресетов; `Global`, `Job`, `Clear` для сохранения ([правка пресетов](ourplancore-extras-other.md#templates)) |

## Наборы { #sets }

| Набор | Что внутри | Когда брать |
| --- | --- | --- |
| `Default` | прежний набор программы | как раньше |
| `Residential` | 77 позиций из OurPDF с папками OurPlanCore: площади в `sqfts`, стены в `walls/<этаж>`, фронтоны в `gables/...`, карнизы в `eves rakes`, линии кровли в `roof lines`, `parapets`, `trussheel`, framing в `framing/<этаж>/details`, `beams`, `headers`, `posts`, `joists` | residential-дом, книга A:G ([Excel A:G, A:F, A:H](ourplancore-excel-ag.md)) |
| `Existing / Reconstruction` | тот же набор плюс строка `Phase:` | реконструкция: что стоит, что сносят, что новое |

Удалённый `Residential` сам не возвращается. `Reset` в блоке `Edit` возвращает встроенное дерево выбранного набора.

??? note "Все позиции Residential"
    | Папка | Позиции |
    | --- | --- |
    | `sqfts` | `1st`, `1st ply`, `2nd`, `2nd ply`, `3rd`, `3rd ply`, `base`, `base finished`, `grge`, `attic finished`, `attic ply`, `deck`, `porch`, `blcny`, `pergola`, `carport`, `clubhouse`, `pool house`, `open to below`, `dead attic`, `rf x`, `rf mtl x`, `overframe x`, `flat` |
    | `walls/<этаж>` | `ext 2x6 x`, `ext 2x4 x`, `ext 2x8 x`, `ext 2x10 x`, `ext grge 2x6 x`, `ext grge 2x4 x`, `int grge 2x6 x`, `int grge 2x4 x`, `2x4 x`, `2x6 x`, `2x8 x`, `2x10 x`, `2x4 half`, `2x6 half`, `furring 2x6 x`, `furring 2x4 x`, `dem 2x6 x`, `dem 2x4 x`, `cor 2x6 x`, `cor 2x4 x`, `shaft x`, точки `corners` |
    | `gables/...` | `gable x`, `gable 2x4 x`, `dormer 2x6 x`, `dormer 2x4 x` в `gable stick`; `gable truss` в `gable trusses`; `shed`, `shed top`, `shed btm` в `shed irregular` |
    | `eves rakes` | `eve x main` в `eves`, `rake x main` в `rakes`, `return x main` |
    | `roof lines` | `ridge`, `hip x x`, `valley x x`, `roof to wall` |
    | `parapets`, `trussheel` | `prpt x x x`; `eve heel x`, `truss heel x` |
    | `framing/<этаж>/...` | в `details`: `Blocking`, `Blocking for Drywall`, `Blocking for Trusses`, `Ribbon Board`, `Rim Board`, `Ledger`, `1x3 Cross Blocking`, `Plate`, `Frame`; `beam x` в `beams`, `header x` в `headers`, точки `post x` в `posts`, J Area `joists x` в `joists` |

## Как создать позицию из шаблона { #create }

Зачем: позиция с правильным именем, цветом и папкой за два щелчка.
Нужно: у листа масштаб; для стен и framing точка W, F или S нужного этажа; если домов несколько, зелёная точка на нужном доме.

1. Откройте лист и проверьте статус: `Route: W 2nd floor`.
2. Откройте вкладку `Templates` и выберите набор в `Template:`, например `Residential`.
3. Дважды щёлкните пресет, например `ext 2x6 x`. Или выделите его и нажмите `Create`.
4. В окне `Create Takeoff From Template` замените `x` в имени на число с чертежа: `ext 2x6 x` станет `ext 2x6 9`, `rf x` станет `rf 6`. Под именем видно, куда ляжет позиция.
5. Нажмите OK и рисуйте: инструмент уже включён (Line для стен, J Area для `joists x`, Count для точек).

Результат: в статусе `Template created: ext 2x6 9. Target: Takeoffs/walls/2nd floor walls.`, позиция активна, `Space` (Record) её продолжает.

Если у листа нет масштаба, позиция создаётся, но инструмент не включается (кроме Count): поставьте масштаб `S`, выберите позицию и нажмите `Space`.

## Куда ложится позиция из шаблона { #routing }

Проверяется сверху вниз, первое подходящее правило выигрывает:

1. **Лист с точкой U.** Любая позиция идёт в `units` дома, как обычный замер.
2. **Своя папка пресета** (`Destination Folder...`), если она задана. Этаж в ней берётся из точки листа.
3. **Правила по имени** (`Settings > Takeoff Name Routing`), как у обычной позиции: `eve`, `rake`, `gable`, `prpt`.
4. **Точка W, F или S.** Пресет из папок `walls`, `framing` и `shear walls` идёт в папку этажа точки. Пресеты других папок (`sqfts`, `gables`, `eves rakes`, `roof lines`) остаются в своей папке, внутри дома. Недостающие папки программа создаёт.
5. **Лист без точки.** Пресет без этажа (площади, кровля) ложится, как раньше, в свою папку, если она есть в дереве, иначе в корень Takeoffs. Пресет с папкой этажа (стены, framing) не создаётся: программа просит поставить точку.

| Пресет | Точка листа | Куда ляжет |
| --- | --- | --- |
| `ext 2x6 x` | W 2 | `walls/2nd floor walls` |
| `joists x` | F 3 | `framing/3rd floor framing/joists` |
| `beam x` | F 1 | `framing/1st floor framing/beams` |
| `rf x` | W 2 | `sqfts` |
| `eve x main` | любая, кроме U | `eves rakes/eves` |
| любой | U | `units` |
| `ext 2x6 x` | нет точки этажа | не создаётся, программа просит поставить точку |

Папка считается от дома с зелёной точкой; без неё от корня Takeoffs. Обычные правила точек и имён: [Имена и автомаршрут](takeoff-naming.md).

## Своя папка пресета: Destination Folder { #destination }

Зачем: пресет всегда ложится в нужную вам папку, например siding в `roof misc/siding`.

1. Щёлкните ПКМ по пресету и выберите `Destination Folder...`. Откроется окно `Template Destination: <пресет>`.
2. Впишите папку внутри дома: `walls/{wallsFloor}`, `framing/{framingFloor}/beams`, `roof misc/siding`. Заполнители этажа `{wallsFloor}`, `{framingFloor}`, `{shearFloor}`, `{openingsFloor}`, `{level}` берут этаж из точки листа W, F или S.
3. Нажмите OK. Пустое поле возвращает папку шаблона.

Результат: подсказка пресета показывает `Destination: Takeoffs/roof misc/siding`. Правка сохраняется сразу: в набор этого проекта, если он сохранён кнопкой `Job`, иначе для всех проектов.

## Existing / Reconstruction: что стоит, что сносят { #phase }

Зачем: в реконструкции отделить существующее и снос от новых работ ([Реконструкция](../work-types/reconstruction.md)).

1. Выберите в `Template:` набор `Existing / Reconstruction`. Под ним появится строка `Phase:`.
2. Нажмите `Existing` (то, что уже стоит) или `Demo` (то, что сносят). `New` значит новые работы.
3. Создавайте позиции как обычно.

Результат: при `Existing` стена с точкой W 1 ложится в `existing/walls/1st floor walls` дома, при `Demo` в `demo/walls/1st floor walls`, при `New` в обычную `walls/1st floor walls`. Статус `Template phase: Existing.`

!!! warning "Фаза сбрасывается на New"
    При открытии проекта фаза снова `New`. Перед новой позицией смотрите, какая кнопка нажата в строке `Phase:`.

В книге A:G позиции из папок `existing` и `demo` идут как справка: в новые работы не входят, существующие проёмы попадают в блок Existing openings ([Excel A:G](ourplancore-excel-ag.md#names)).

## Забыли точку: вставка по маршруту { #paste-route }

Зачем: точку листа не поставили, и замеры легли в общую папку (корень Takeoffs или прямо в папку дома). Вставка вернёт их в папки этажей. С версии 3.2.

1. Выделите эти замеры на листе (`E`, рамка) и нажмите ++ctrl+c++.
2. Поставьте листу точку W, F или S нужного этажа.
3. Нажмите ++ctrl+v++, поставьте галку `Paste in place (same position as copied)` и выберите **New takeoffs**.
4. Проверьте дерево: новые позиции лежат в папках этажа, как если бы их нарисовали на этом листе. Сначала правила по имени, потом точка листа.
5. Удалите старые позиции из общей папки, иначе число задвоится.

Результат: замеры в папках этажа. Копии из обычных папок вставляются по прежнему правилу: подпапки сохраняются, меняется этаж ([копирование](ourplancore-takeoffs.md#copy)).

## Частые сообщения { #errors }

`'<пресет>' goes to a floor folder. Set this sheet's W, F or S routing dot first.`
:   у листа нет точки этажа, а пресет идёт в папку этажа; поставьте точку ([точки листа](ourplancore-pages.md#set-dot)).

`Select a template preset item first.`, `Select a template preset item, not a folder.`
:   выделена папка шаблона или ничего; выделите пресет.

`Open or create a job before creating a takeoff from a template.`
:   проект не открыт.

Позиция легла в корень Takeoffs
:   лист без точки, а папки шаблона нет в дереве; поставьте точку или задайте `Destination Folder...`.

После OK инструмент не включился
:   у листа нет масштаба; поставьте `S`, выберите позицию и нажмите `Space`.

Позиция легла в `existing` или `demo`
:   в строке `Phase:` нажата не та кнопка; перетащите позицию в нужную папку и нажмите `New`.

## См. также

- [Дерево Takeoffs](ourplancore-takeoffs.md): новая позиция, Record, копирование
- [Имена и автомаршрут](takeoff-naming.md), [Маршрутизация и правила](ourplancore-routing.md)
- [Excel: книги A:G, A:F и A:H](ourplancore-excel-ag.md): какие имена читает книга A:G
- [Несколько зданий](ourplancore-buildings.md): зелёная точка
- [Прочее: правка пресетов](ourplancore-extras-other.md#templates)
