# Отчёт: SOC 01.01.03.04 vs последний бекап (01.01.03.02 SOFT)

- **было (референс):** `backups/2026-11-11_SOC-01.01.03.02_SOFT/` — твой конфиг с soft-патчами.
- **стало (снято сейчас):** `backups/2026-12-09_SOC-01.01.03.04_STOCK/` — сток после апдейта.
- Сток-база для сравнения «фирменного дельта»: `archive/2026-10-20_SOC-01.01.03.01_STOCK/`
  (в спорных параметрах сток 03.01 и сток 03.04 совпадают).
- Живой принтер: klippy `ready`, MCU/THR/BOX не менялись, обновился только SOC.

Изменённых файлов четыре: `printer.cfg`, `klipper-macros-qd/gcode_macro.cfg`,
`box.cfg`, `saved_variables.cfg`. Остальные (`timelapse.cfg`, `fluidd.cfg`, KAMP,
`crowsnest.conf`, `moonraker.conf`, `officiall_filas_list.cfg`, `MCU_ID.cfg`) — байт в байт те же.

---

## A. Что принёс апдейт (фирменное, не твоё)

### `printer.cfg`
| Параметр | 03.01/03.04 сток | твой бекап | вердикт |
|---|---|---|---|
| `[extruder] rotation_distance` | **53** (было 53.7) | 53.7 | фирменное: калибровка экструдера, +1.3 % подачи |
| `idle_timeout` | 43200 s, гасит нагревы + `_KM_IDLE_TIMEOUT` | 120 s, только `M84` | это твой патч, сток не менялся |

### `klipper-macros-qd/gcode_macro.cfg`
- **`EXTRUSION_AND_FLUSH` → переименован в `CHECK_HOTEND_AND_FLUSH`**;
  тело: `CLEAR_OOZE` + `CLEAR_FLUSH` + `MOVE_TO_TRASH` → один `WIPE_NOZZLE_DROP`.
  Макросов `CLEAR_OOZE` и `CLEAR_FLUSH` в 03.04 больше нет.
- **Новый `FILAMENT_IN_OUT_HOTEND`** — чистое E-движение филамента, 6 режимов по `T`
  (`T=5` — выгрузка).
- **`PRINT_START`:** `BOX_PRINT_START` вынесен из box-guard — теперь
  `BOX_PRINT_START` + `SAVE_VARIABLE load_retry_num/retry_step` вызываются **всегда**,
  даже без box.
- **Подъезд после `G29` упрощён:** было `G0 X240 Y25 F2000` → `G0 X260 Y5 F500`,
  стало один ход `G0 X260 Y5 F30000`.
- **`WIPE_NOZZLE_DROP` / `TRY_INTO_EXTRUDER` / `MOVE_ANOTHER_POINT_CHANGE_FILAMENT`:**
  убран ведущий `MOVE_TO_TRASH`; в `WIPE_NOZZLE_DROP` срезаны «лишние» проходы wipe.
- **`homing_override`: `axes: xy` → `axes: xyz`**, логика переименована под lazy-home:
  - `[X и Y без Z]` → `_HOME_XY`;
  - `[X,Y,Z вместе]` → центрирование + `G28.6245197 Z`;
  - `_HOME_X` / `_HOME_Y` теперь гонят `G28.6245197 X` / `G28.6245197 Y` (в обход lazy).
- **`lazy_home` / `_lazy_home_inner` / `g28`** (`rename_existing: G28.6245197`, Marlin-параметр `O`)
  — появились в 03.02, в 03.04 остались.

### `box.cfg`
- Фирменных изменений **нет**: живой `box.cfg` побайтово равен стоку 03.01.

### `saved_variables.cfg`
- Сменились дефолты/стейт: `enable_pre_print_model_check 0 → 1`, `extrude_state -1 → 0`,
  `last_load_slot 'slot0' → 'slot16'`, `slot_sync 'slot0' → 'slot-1'`, `slot0 2 → 0`,
  `slot2 1 → 0`, `value_t0 'slot2' → 'slot0'`, `color_slot0 ['898F8B'] → ['060606']`.

---

## B. ⚠️ Проверено и СНЯТО: PRINT_START не зовёт несуществующий макрос

Ранее я предположила, что вызов `EXTRUSION_AND_FLUSH HOTEND=...` в `PRINT_START` битый,
потому что одноимённая секция исчезла из `gcode_macro.cfg`. **Это неверно.**

`EXTRUSION_AND_FLUSH` — нативная команда QIDI-модуля (в `printer/gcode/help`:
«起始打印的冲刷，根据热端中耗材设置冲刷温度» = «прогон/продув на старте печати»).
Так что в конфиге переименовали только config-макрос, а вызов в `PRINT_START` рабочий.
В логах нет ни одной `Unknown command` — подтверждение, что вызов резолвится.

---

## C. Что апдейт снёс из твоего (soft-патчи 03.02 → вернуть)

| # | Твоё | Было | Сток 03.04 сейчас |
|---|---|---|---|
| 1 | `MOVE_TO_TRASH` скорости | `F8000` / `F500` | `F20000` / `F1500` |
| 2 | `PRINT_START` подъезд после сетки | `F2000`, затем `F500` | один `G0 X260 Y5 F30000` |
| 3 | `PAUSE` / `RESUME_PRINT` парковка | `F4000` | `F9000` |
| 4 | `PAUSE` — `SET_IDLE_TIMEOUT TIMEOUT=43200` | было | строки нет |
| 5 | `idle_timeout` | `120` s + `M84` (нагревы живут) | `43200` s + гасит нагревы + `_KM_IDLE_TIMEOUT` |
| 6 | box heater fan порог | `40 °C` | `35 °C` |
| 7 | `[bed_mesh kamp]` калибровка (SAVE_CONFIG) | была в `printer.cfg` | **стёрта** |
| 8 | `input_shaper` | `3hump_ei/68.8`, `mzv/42.2` | сохранился (совпал со стоком) |

Пункт 7 — не «вернуть текстом», а **пере-снять сетку** (`G29`/bed level), потом `SAVE_CONFIG`.
Остальное — точечные правки в файлах, как в прошлый раз (см. `notes/POST_UPDATE_MERGE.md`).

Порядок возврата: patch → `FIRMWARE_RESTART` → тест Pause/Resume, End print,
unload с box (`M603`), T0↔T1, старт печати.

---

## D. QDE_004_021 «Unable to recognize loaded filament» (2026-12-09, вечер)

Симптом: всплывает в UI при печати после апдейта.

Из klippy.log:
```
21:48:23 - Sub-status changed: print_start:tool_head_reset -> print_start:change_filament
21:48:24 - Code:QDE_004_021; Message:Unable to recognize loaded filament.
21:48:24 - last sensor state: b_endstop_state=1 e_endstop_state=0 slot0..3=1
```
```
22:02:28 - SMART_STATUS ... PRINT=paused
22:02:59 - Code:QDE_004_021; Message:Unable to recognize loaded filament.
```

- Код фирменный (QDE = QIDI Error), текст — «не удалось распознать загруженный филамент».
- Момент: сразу после `SET_PRINT_SUB_STATUS SUB_STATUS=change_filament` в `PRINT_START`
  → это `BOX_PRINT_START` (в 03.04 вынесен из box-guard, идёт безусловно).
  Второй раз — на паузе, после действия с экрана.
- **В логах до апдейта (11.11, 12.11, 08.12) QDE_004_021 нет ни разу** → новое поведение 03.04.
- Не фатально: печать после первого срабатывания шла ещё ~14 минут (до паузы).
- Состояние: `filament_id = QFG00` (плейсхолдер, не реальный тег), `info_from_rfid = 0`,
  `read_rfid_state = 0`, `auto_read_rfid = 0`, `auto_init_detect = 0`,
  `loaded_slot = last_load_slot = slot16`, `filament_inserted_0..3 = 0`.
  То есть боксу нечем опознать катушку (RFID-чтение выключено, id-заглушка).

Отдельно (не связано, хроническое): `Can not find 485 device`
(`/dev/serial/by-id/usb-1a86_USB_Serial-if00-port0` — CH340) спамит десятки тысяч раз
и в логах до апдейта; объект `box485` пустой (`box_count = 0`). Это отдельная шина, не наш код.

Что делать:
1. Не считать фатальным — уведомление. Если печать не срывается, можно игнорить.
2. Если катушка QIDI с RFID-тегом — включить чтение (`SET_ENABLE_RFID_READ`,
   `SET_ENABLE_INIT_READ_RFID` → `auto_read_rfid`/`auto_init_detect` = 1), тогда распознавание пройдёт.
3. Если катушка сторонняя (без тега) — опознать нечего, только глушить уведомление.
4. Если это именно 03.04 сломал `BOX_PRINT_START` (безусловный вызов) — обход в конфиге:
   вернуть вызов под guard `box_count/box_extras/enable_box`.

---

## E. Компоненты прошивки: BOX485 и BUFFER (HUB) на принтере отсутствуют

Источник: список файлов внутри ZIP-релизов (kokoc26/qidi-q2-fw) + отчёты MCU с принтера.

| Компонент | в релизе 03.04 | на принтере |
|---|---|---|
| SOC | `QD_Q2_SOC_01.01.03.04_20261123` | 01.01.03.04 ✓ |
| MCU | `QD_Q2_MCU_02.01.01.09` | 02.01.01.09 ✓ |
| THR | `QD_Q2_THR_02.02.01.08` | 02.02.01.08 ✓ |
| BOX | `QD_Q2_BOX_02.03.01.13` (тот же bin, что в авг. комплекте) | отдаёт `KLP_MCU_MKS_V2_1.1.3` (в архиве 03.01 — «unchanged») |
| BOX485 | `QD_Q2_BOX485_02.04.01.08_20261120` | **нет**: объект `box485` пуст (`box_count 0, boxes []`) |
| BUFFER (HUB) | `QD_Q2_BUFFER_02.05.00.04_20261029` | **нет**: `buffer.version = ""`, photo/hall всё 0 |

> **ВАЖНО, проверено:** отсутствие BOX485/BUFFER **само по себе не причина** блокировки.
> Лог 08.12 (SOC 01.01.03.02, до апдейта): 41711 строк `Can not find 485 device`,
> при этом PRINT_START спокойно прошёл стадии `change_filament`/`flush_filament`,
> печать дошла до `printing`, и ни одной `QDE_*` ошибки. То есть 485-устройства
> не было и в «хорошие» времена. Это давняя несогласованность комплекта,
> а не доказанный корень текущего дефекта.

История: BOX485/BUFFER входят в комплект ещё с 03.01 (сборки 10.10.2026 — `02.04.01.01` / `02.05.01.01`).
Но принтер никогда не показывал ни 485-MCU, ни буфер: в `archive/2026-10-20_SOC-01.01.02.04/meta/mcu_versions.json`
всего три MCU — `mcu`, `mcu THR`, `mcu mcu_box1`. То есть эта часть не завелась с самого начала.

Корень в логе: `Can not find 485 device: could not open port
/dev/serial/by-id/usb-1a86_USB_Serial-if00-port0` — адаптер CH340 отсутствует (спам с 12.11 и раньше).

Почему блокирует именно теперь: 03.04 в релиз-нотах — «добавлена проверка диаметра/типа сопла для моделей печати»,
«исправлена ошибка проверки стола перед печатью»; текст ошибки требует «unload it from HUB».
На 03.02 отсутствие HUB переносилось, на 03.04 — нет.

Что делать:
1. Проверить физически USB-адаптер CH340 (1a86) на принтере — без него устройство не появится.
2. Прошить комплект **офлайн с флешки** (папка `QD_Update`, файл `QD_Q2_01.01.03.04`) — тогда прошивальщик
   возьмёт BOX485 02.04.01.08 и BUFFER 02.05.00.04. Онлайн-апдейт дочерние компоненты может не трогать.
3. До этого печать из слотов бокса будет упираться в HUB (обход — `enable_pre_print_model_check=0` либо откат на 03.02).

---

## F. Официальные материалы QIDI (проверено 2026-12-09)

### F.1 Код QDC_100_005_000_001 — документирован

wiki.qidi3d.com (страница кода; в найдённом URL вариант `_max4`, но текст и решение те же
для этого кода), дословно:

> «Unable to recognize loaded filament. Please check if the filament is installed correctly
> and unload it from HUB.»
> **Solution: Manually exit the filaments that have already passed through QIDI HUB.**

Родственные записи там же:
- «RFID read failed. Please unload the filament from HUB first.» → Solution: сначала вынуть филамент из QIDI HUB, потом читать RFID.
- «Please unload extruder first.» → причины: при печати с QIDI BOX филамент вручную засунули в HUB
  либо слетела PTFE-трубка; решение: вручную вытянуть филамент из экструдера.

### F.2 Главное: официальная инструкция Q2 именно про эту ошибку

wiki.qidi3d.com/en/Q2/firmware-release-history, changelog v01.01.03.01:

> ⚠️ После этого обновления поддерживаются только свежие QIDI Maker App и QIDI Studio.
> **Do not manage filament via Fluidd — the new firmware does not support it.**
> Use QIDI Studio for BOX filament settings instead.
> **If error QDC_100_005_000_001 occurs, unload the filament, restore factory settings,
> and reconfigure the box filament. Never edit box filament through Fluidd.**

03.04 в релиз-нотах: «Hid the filament editing page in Fluidd» — они её спрятали, потому что через неё ломается.

Признак именно этой поломки на нашем принтере: `filament_info` говорит vendor = Generic,
а `box_extras.slots[].vendor` = 1 (QIDI) — рассинхрон данных о филаменте.

Официальный рецепт для QDC_100_005_000_001:
1. выгрузить филамент (если не выгружается — вытянуть вручную из HUB, см. F.1);
2. сбросить настройки к заводским;
3. заново настроить филамент бокса — только через экран принтера или QIDI Studio;
4. филамент через Fluidd не править вообще.

### F.3 Про «неполная прошивка / надо ли ещё обновиться»

- Актуальная версия на GitHub (`releases/latest`) — **V01.01.03.04** (24.11.2026). Новее нет, обновляться некуда.
- wiki Q2: онлайн-обновление — рекомендованный способ; офлайн — только если онлайн недоступен.
  Апдейт сделан штатным способом.
- Комплект 03.04 = 6 файлов (SOC, MCU 02.01.01.09, THR 02.02.01.08, BOX 02.03.01.13,
  BOX485 02.04.01.08, BUFFER 02.05.00.04). Дочерние прошивает сам процесс апдейта.
- ⚠️ wiki: **не понижать прошивку** — «Updating from a higher version to a lower version may cause
  abnormal operation or system errors». Откат на 03.02 — против рекомендации вендора, только осознанно.
- wiki: «Please keep the QIDIBOX powered on during the update» — если бокс во время апдейта был
  выключен/отключён, компоненты бокса (BOX/BOX485/BUFFER) могли не прошиться.
- wiki, пост-апдейт обязательны калибровки: Auto Bed Leveling + Input Shaping.
  У нас сетка снята 22:23, шейпер сохранился (3hump_ei/68.8, mzv/42.2).

---

## G. После factory reset (сделан через экран) — состояние «филамент заряжен» висит

Пользователь сбросил настройки к заводским через экран и перенастроил филамент там же.
Ошибка не ушла. Значит версии «десинк из-за Fluidd» и «enable_pre_print_model_check» — сняты:

- после сброса `enable_pre_print_model_check` в `saved_variables` вообще отсутствует (None → выключено),
  а блок остался → это не тот флаг;
- филамент настроен с экрана, а не через Fluidd.

Что показала консоль принтера (gcode_store):

```
READ_RFID SLOT=0        → !! Code:QDE_004_011; Message:Detected that filament have been loaded, please unload filament first
READ_RFID SLOT=1        → !! Code:QDE_004_011; (то же)
EJECT_FILAMENT_CONTROL SLOT=0 → !! Code:QDE_004_021; Message:Unable to recognize loaded filament.
LOAD_FILAMENT_CONTROL SLOT=0  → // 无法识别到已进料耗材
                                // Step BOX_UNLOAD failed. Pausing flow.
```

То есть принтер держит состояние «филамент заряжен» и блокирует на нём ВСЁ:
- RFID-чтение → «сначала выгрузите»
- выгрузка → «не могу опознать заряженный филамент»
- загрузка → падает первый шаг `BOX_UNLOAD`

Замкнутый круг: снять состояние можно только успешной выгрузкой, а выгрузка требует опознания,
которого для сторонней катушки не бывает.

Кто держит состояние: не датчик головы (`filament_detected = false` — честно пусто), значит бокс/HUB.
И HUB не отвечает вообще: `buffer.version = ""`, `box485` пуст, 485-устройства нет —
а именно HUB должен подтвердить, что путь пуст.

Осталось проверить (физика), обход и эскалация — см. ответ в чате.


