# Патч «вернуть своё» поверх заводского 01.01.03.04 (после factory reset)

Решение: поведение **idle_timeout, PAUSE и INIT оставляем заводскими**.
Значит сюда входят только A1–A4 и A7. A5 — флагами, не файлами.

База — заводской конфиг с принтера после сброса: `../config/`.

## Файлы патча

| файл патча | куда класть |
|---|---|
| `printer.cfg` | `config/printer.cfg` |
| `gcode_macro.cfg` | `config/klipper-macros-qd/gcode_macro.cfg` (имя при заливке: `gcode_macro.cfg`) |
| `box.cfg` | `config/box.cfg` |

## Что изменено

### A1. MOVE_TO_TRASH — скорости парковки (gcode_macro.cfg)
`F20000` → `F8000`, `F1500` → `F500` (6 строк, обе ветки).
Мягче парковка. Через этот макрос ходят `WIPE_NOZZLE_DROP`, `TRY_INTO_EXTRUDER`,
`MOVE_ANOTHER_POINT_CHANGE_FILAMENT` — они тоже станут мягче.

### A2. PAUSE / RESUME_PRINT — скорости парковки (gcode_macro.cfg)
`clear_x_position}/clear_y_position} F9000` → `F4000` (по 2 строки в каждом макросе).

### A3. PRINT_START — подъезд после G29 (gcode_macro.cfg)
Было: `G0 X260 Y5  F30000`
Стало: `G0 X240 Y25 F2000` + `G0 X260 Y5 F500`

### A4. box.cfg — порог вентиляторов бокса
`heater_temp_box_heater_fan_0/1: 35` → `40`

### A7. printer.cfg — порог обдува головы
`[heater_fan hotend_fan] heater_temp: 50.0` → `65.0`
При сушке (камера 45–55 °C) вентилятор головы больше не раскручивается;
при печати работает как раньше и охлаждает сопло после печати.
Сознательно НЕ привязан к степперам: тогда после каждой печати он вставал бы через
2 минуты при сопле ~200 °C — тепловой клин. (Вариант «строго по степперам» — см. ниже.)

## Почему idle оставляем заводским

Заводской `[idle_timeout]`: `timeout: 43200` (12 ч) + gcode гасит обдув/сопло/стол/камеру,
`DISABLE_BOX_HEATER` и зовёт `_KM_IDLE_TIMEOUT`.

43200 с = 12 ч = 720 мин = ровно время сушки по `drying.conf`. Похоже, таймаут подобран
под самый долгий штатный нагрев, чтобы страховочное отключение не срезало сушку.
Поэтому idle, PAUSE (72 ч) и PRINTER_INIT не трогаем: заводская логика уже согласована.

Известные особенности заводского варианта (приняты осознанно):
- на простое моторы держатся до 12 ч; «через 2 минуты» не будет — их гасят PRINT_END / CANCEL_PRINT;
- `PRINTER_INIT` на старте намеренно ВКЛЮЧАЕТ степперы Z/Z1 (держат ось) — не трогаем;
- в заводском gcode есть `_KM_IDLE_TIMEOUT`, которой нет ни в конфиге, ни в списке команд:
  когда 12 ч тишины реально истекут, возможен `Unknown command` в консоли (до срабатывания
  в текущих логах дело не доходило);
- сушку длиннее 12 ч заводской idle оборвёт на 12-м часу.

## A5 — флаги (не файлами)

Сейчас заводские `auto_read_rfid = 1`, `auto_init_detect = 1`. Поставить `0` и `0` —
иначе принтер лезет опознавать катушку по RFID, отсюда `QDE_004_011` / `QDE_004_021`.
```
SAVE_VARIABLE VARIABLE=auto_read_rfid VALUE=0
SAVE_VARIABLE VARIABLE=auto_init_detect VALUE=0
```
Или на экране принтера / в QIDI Studio (не через Fluidd).

## Справочно: вариант обдува «строго по степперам» (не применён)

```
[controller_fan hotend_fan]
pin: THR:PA11
max_power: 1.0
shutdown_speed: 1.0
kick_start_time: 0.5
heater: extruder
stepper: extruder
idle_timeout: 900
fan_speed: 1.0
off_below: 0
tachometer_pin: THR:PA12
tachometer_ppr: 2
tachometer_poll_interval: 0.0005
```

## Как залить

1. Свериться с диффами.
2. Заменить три файла в `config/` (через Fluidd File manager или HTTP):
   ```
   curl -X POST -F "file=@printer.cfg" -F "root=config" http://192.168.31.75:7125/server/files/upload
   curl -X POST -F "file=@box.cfg" -F "root=config" http://192.168.31.75:7125/server/files/upload
   curl -X POST -F "file=@gcode_macro.cfg" -F "root=config/klipper-macros-qd" http://192.168.31.75:7125/server/files/upload
   ```
3. `FIRMWARE_RESTART`.
4. Тесты: пауза → возобновление; конец печати; старт печати (плавный подъезд, нет рывка).
5. Флаги A5.
