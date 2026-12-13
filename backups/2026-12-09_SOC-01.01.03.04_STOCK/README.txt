# Снимок QIDI Q2 — SOC 01.01.03.04 (STOCK)

Снято с живого принтера 192.168.31.75 (Moonraker HTTP) после апдейта прошивки.

- было: SOC 01.01.03.02 (бекап `2026-11-11_SOC-01.01.03.02_SOFT`)
- стало: SOC 01.01.03.04 (версию отдаёт агент QD_Q2 в moonraker.log, 2026-12-09 20:46)
- MCU 02.01.01.09 / THR 02.02.01.08 / BOX KLP_MCU_MKS_V2_1.1.3 — не менялись, обновился только SOC

Это ЧИСТЫЙ сток: апдейт заменил `printer.cfg`, `klipper-macros-qd/gcode_macro.cfg`,
`box.cfg`, `saved_variables.cfg` — все soft-патчи из предыдущего бекапа снесены.

Разбор отличий: `notes/DIFF_01.01.03.04_vs_backup.md`.
