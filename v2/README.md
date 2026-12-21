# Mesh Repeater v2.22

Designed by @Alksndritm. Исполнение с платами POWER, LOGIC и SHIELD. Общие электрические решения следуют ведущей v1.37; у плат v2 собственная геометрия и межплатный разъём.

[POWER](design/MeshRepeater2_Power/MeshRepeater2_Power.kicad_pro) · [LOGIC](design/MeshRepeater2_Logic/MeshRepeater2_Logic.kicad_pro) · [SHIELD](design/MeshRepeater2_Shield/MeshRepeater2_Shield.kicad_pro) · [PDF общей схемы](output/current/shared_schematic.pdf).

[BOM](bom/COMPONENT_BOM.csv) · [Сборка](docs/ASSEMBLY_RU.md) · [Общая электрическая часть](../docs/ASSEMBLY_COMMON_RU.md) · [LC-фильтр](../docs/LC_FILTER_RU.md) · [Расчёт LiFePO₄ 1S](../docs/LIFEPO4_1S_RU.md) · [Порядок выпуска](../docs/WORKFLOW_RU.md) · [Лицензия](LICENSE.md).

[Инструкция R01](docs/Mesh_Repeater_v2.22_Assembly_R01.pdf) · [POWER](docs/Mesh_Repeater_v2.22_Assembly_POWER_R01.pdf) · [LOGIC](docs/Mesh_Repeater_v2.22_Assembly_LOGIC_R01.pdf) · [Установка экрана](docs/Mesh_Repeater_v2.22_Stack_R01.pdf) · [Варианты сборки](docs/Mesh_Repeater_v2.22_Variants_R01.csv)

Исходники KiCad и проверенные экспорты находятся в `design/` и `output/current/`. Распакуйте [готовый архив](https://github.com/Alksndr55/mesh-repeater-2.0/releases/download/v2.22/Mesh_Repeater_v2.22_KiCad.zip), запустите `START_NaIon_COLD.cmd` или `START_LTO_2S.cmd` и выберите нужную плату. Профиль LiFePO₄ 1S пока является только расчётом. LC-фильтр включён в эту ревизию, но ещё не испытан на собранной плате. [Аудит разводки v2.22](../docs/AUDIT_v2.22_RU.md).

На платах установлен watchdog v1.00. [Исходники и порядок программирования](design/watchdog_reference/INTEGRATION_RU.txt). Разводка описана в [правилах](../docs/ROUTING_RULES_RU.md) и [отчёте](../docs/ROUTING_RESULT_RU.md).
