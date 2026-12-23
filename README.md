<div align="center">

# Mesh Repeater v2.22

**Солнечный LoRa-репитер для MeshCore и Meshtastic**

POWER + SHIELD + LOGIC · 90 × 60 мм · Na-ion 1S или LTO 2S

**[Скачать комплект ZIP](https://github.com/Alksndr55/mesh-repeater-2.0/releases/download/v2.22/Mesh_Repeater_v2.22_KiCad.zip)**　·　**[Инструкция по сборке R02 · PDF](https://github.com/Alksndr55/mesh-repeater-2.0/raw/refs/heads/main/v2/docs/Mesh_Repeater_v2.22_Assembly_R02.pdf)**　·　[Одна плата · v1.37](https://github.com/Alksndr55/mesh-repeater)

<img src="media/v2.22-assembled.png" width="820" alt="Платы в сборе на стойках. Снизу POWER, посередине SHIELD, сверху LOGIC">

*Платы в сборе на стойках. Снизу POWER, посередине SHIELD, сверху LOGIC. Вариант LTO 2S, 3D-модель KiCad v2.22 из релиза. Расстановку выходных конденсаторов смотрите на карте P02.*

</div>

Две платы занимают в корпусе 90 × 60 мм. На нижней POWER находятся солнечный зарядник и питание. На верхней LOGIC — контроллер Nice!Nano и модем HT-RA62. Между ними стоит экран SHIELD.

**Главные цели проекта — минимальный расход энергии и работа в суровые сибирские зимы.** Днём солнечная панель заряжает аккумулятор, ночью репитер работает от накопленной энергии. Автономность зависит от освещённости, температуры и активности сети.

## Монтаж конденсаторов · инструкция R02

На плате POWER припаяйте **все пять выходных конденсаторов** по 22 мкФ, 25 В, X5R, 0805 — C14, C54, C55, C67 и C68. Минимум — три, включая C14. Если ставите три, рекомендуем C14, C54 и C55.

> [!IMPORTANT]
> В ZIP релиза v2.22 осталась предыдущая инструкция. Для пайки используйте [карту P02 на странице 6](v2/docs/Mesh_Repeater_v2.22_Assembly_R02.pdf#page=6) и [обновлённую таблицу деталей](v2/docs/Mesh_Repeater_v2.22_Variants_R02.csv). В перечне из релиза C54, C55, C67 и C68 ещё отмечены как резерв.

У LOGIC v2.22 цифра «1» стоит у квадратной площадки J201. С обеих сторон экрана у J12 подписаны три контакта. Медь и сверловка совпадают с v2.21.

## Как собрать репитер

1. Распакуйте [готовый комплект](https://github.com/Alksndr55/mesh-repeater-2.0/releases/download/v2.22/Mesh_Repeater_v2.22_KiCad.zip) целиком. В нём есть схемы, монтажные карты, файлы KiCad 10, модели деталей и просмотрщик плат для Windows.
2. Откройте [инструкцию R02](v2/docs/Mesh_Repeater_v2.22_Assembly_R02.pdf). На странице 2 выберите аккумулятор. Звёздочка у детали ведёт к таблице номиналов.
3. Начните с обязательных узлов. В инструкции **48 монтажных карт**. Нажмите на обозначение в списке справа, чтобы открыть деталь на схеме. Обратный переход вернёт к карте.
4. Перед подачей питания откройте страницу **55**. Там показана подготовка Nice!Nano и порядок первого включения.

> [!IMPORTANT]
> Перед подключением USB снимите перемычку **J11**. Верните её после отключения USB. Подключайте только один аккумулятор — к J8 или J12.

| Аккумулятор | Разъём | Что паять |
|---|---|---|
| Na-ion 1S с COLD | J8 | Узел COLD и R56 на 1,8 Ом |
| Na-ion 1S без COLD | J8 | R56 на 0 Ом. Остальные детали COLD пропустить |
| LTO 2S | J12 | R56 на 0 Ом и балансир двух ячеек. Средний провод подключить к контакту 2 |

[Таблица деталей по вариантам](v2/docs/Mesh_Repeater_v2.22_Variants_R02.csv) · [Перечень компонентов из релиза](v2/bom/COMPONENT_BOM.csv) · [Порядок сборки](v2/docs/ASSEMBLY_RU.md)

## Как соединить платы

[Монтаж POWER](https://github.com/Alksndr55/mesh-repeater-2.0/raw/refs/heads/main/v2/docs/Mesh_Repeater_v2.22_Assembly_POWER_R02.pdf) · [Монтаж LOGIC](https://github.com/Alksndr55/mesh-repeater-2.0/raw/refs/heads/main/v2/docs/Mesh_Repeater_v2.22_Assembly_LOGIC_R02.pdf) · [Экран и крепёж](https://github.com/Alksndr55/mesh-repeater-2.0/raw/refs/heads/main/v2/docs/Mesh_Repeater_v2.22_Stack_R02.pdf)

| POWER · питание | LOGIC · управление и радио |
|:---:|:---:|
| <img src="media/v2.22-power-top.png" width="450" alt="POWER v2.22 со стороны деталей"> | <img src="media/v2.22-logic-top.png" width="450" alt="LOGIC v2.22 со стороны деталей"> |

Установите POWER деталями вверх. На нижние стойки поставьте SHIELD, затем разверните LOGIC **деталями вниз**. Совместите квадратные площадки первых контактов J101 и J201. Положение шайб и размеры стоек показаны на страницах 53–54 инструкции.

<p align="center"><img src="media/v2.22-exploded.png" width="480" alt="Порядок установки POWER, экрана SHIELD и LOGIC на стойки"></p>

Если у вас **v2.21**, ориентируйтесь по квадратной площадке J201. На той плате цифра «1» оказалась у соседнего контакта. У J12 три вывода — плюс, средняя точка и минус. [Показать изменения маркировки](docs/AUDIT_v2.22_RU.md)

<details>
<summary><strong>Обратные стороны плат и разводка</strong></summary>

| POWER | LOGIC |
|:---:|:---:|
| <img src="media/v2.22-power-bottom.png" width="450" alt="Оборот POWER"> | <img src="media/v2.22-logic-bottom.png" width="450" alt="Оборот LOGIC"> |

[Разводка POWER](v2/output/current/POWER/POWER_front.svg) · [Разводка LOGIC](v2/output/current/LOGIC/LOGIC_front.svg) · [Механика](v2/docs/MECHANICS_RU.md)

</details>

## Как устроен репитер

**Питание от солнца.** CN3722 заряжает аккумулятор от панели. TPS63802 поддерживает питание 3,3 В. Два звена LC-фильтра с четырьмя конденсаторами по 680 мкФ сглаживают пульсации. INA219 измеряет ток и напряжение аккумулятора. [Питание и фильтр](docs/LC_FILTER_RU.md) · [Предохранители и защита входа](docs/BATTERY_PROTECTION_RU.md)

**COLD уменьшает ток на морозе.** Когда датчик TH1 остывает, зарядный ток в варианте Na-ion с COLD ограничивается примерно до 0,1 А вместо 0,7 А. При потеплении обычный режим возвращается. Фактический ток зависит от мощности панели. COLD не отключает заряд полностью. Используйте ячейки, для которых производитель допускает такой режим.

**Watchdog перезапускает контроллер.** Отдельный ATtiny13A следит за включениями передатчика. Каждая передача начинает отсчёт заново. Если новых передач нет около 3,5 часа, таймер перезапускает Nice!Nano. Это происходит и при долгой тишине в сети. [Прошивка и подключение watchdog](v2/design/watchdog_reference/INTEGRATION_RU.txt)

**Фильтр антенны по желанию.** Штатно сигнал идёт от HT-RA62 к SMA через NT1. На место FL1 можно поставить полосовой фильтр S869M000S003. Перед его пайкой разрежьте NT1. Для этого фильтра входную мощность ограничивают до +13 дБм. При температуре ниже −10 °C оставьте штатную перемычку. [Паспорт фильтра](https://abracon.com/datasheets/AEL-Crystals/PN/S869M000S003.pdf) · [Монтаж](docs/ASSEMBLY_COMMON_RU.md)

Часы DS3231M сохраняют время от CR2032. Для внешних устройств есть разъём GPS, I²C и UART с логикой 3,3 В.

## Прошивки

Радиомодуль HT-RA62 на SX1262 подключён по распиновке **FakeTec / ProMicro nRF52840**. Профили для v1.37 и v2.22 сверены по назначению выводов.

| Прошивка | Профиль | Конфигурация |
|---|---|---|
| **MeshCore** | ProMicro nRF52840, сборка `ProMicro_repeater` | [MeshCore ProMicro](https://github.com/meshcore-dev/MeshCore/blob/repeater-v1.18.0/variants/promicro/platformio.ini#L40-L53) |
| **Meshtastic** | NRF52 Pro-micro DIY с TCXO, сборка `nrf52_promicro_diy_tcxo` | [Meshtastic ProMicro TCXO](https://github.com/meshtastic/firmware/blob/v2.7.26.54e0d8d/variants/nrf52840/diy/nrf52_promicro_diy_tcxo/platformio.ini) |

Для показаний напряжения учитывайте делитель 1∶2. Шкала заряда зависит от химии аккумулятора и числа ячеек.

## Как найти деталь на плате

В распакованном комплекте есть NexusBV для Windows 10/11 x64. Установка KiCad для просмотра не требуется.

- `START_NaIon_COLD.cmd` открывает сборку Na-ion с COLD.
- `START_LTO_2S.cmd` открывает сборку LTO 2S.

Выберите POWER или LOGIC. Для экрана SHIELD доступен только вид платы. В окне схемы NexusBV дважды щёлкните по детали или её обозначению. Просмотрщик покажет её на плате. Для натриевой сборки без COLD используйте таблицу на странице 2 инструкции.

## Исходники и проверки

[POWER](v2/design/MeshRepeater2_Power/MeshRepeater2_Power.kicad_pro) · [LOGIC](v2/design/MeshRepeater2_Logic/MeshRepeater2_Logic.kicad_pro) · [SHIELD](v2/design/MeshRepeater2_Shield/MeshRepeater2_Shield.kicad_pro)

[Общая схема PDF](shared/output/pdf/MeshRepeater_schematic.pdf) · [Общий проект KiCad](shared/schematic/MeshRepeater.kicad_pro) · [Проверки плат](v2/audit/current/checks.json) · [Состав архива](RELEASE_MANIFEST.json) · [Релиз v2.22](https://github.com/Alksndr55/mesh-repeater-2.0/releases/tag/v2.22)

Для просмотра в 3D откройте проект нужной платы в KiCad 10, перейдите в редактор платы и нажмите **Alt+3**. Все используемые модели входят в ZIP.

Проверены схемы, разводка, соответствие плат схемам и содержимое ZIP. Расчётные параметры фильтра, нагрев и работу на морозе ещё предстоит подтвердить на собранном устройстве. [Ограничения](docs/LIMITATIONS_RU.md)

<details>
<summary><strong>Какие версии в разработке</strong></summary>

В следующем поколении MAIN v1.1 и двухплатной v2.1 используются TPS63070, INA226, отдельная память SPI и другая распиновка контроллера. Эти проекты разрабатываются отдельно. Для текущей платы берите комплект с обозначением **v2.22**.

[Расчёт для LiFePO₄ 1S](docs/LIFEPO4_1S_RU.md) приведён для справки. Готовые варианты сборки этого выпуска рассчитаны на Na-ion 1S и LTO 2S.

</details>

---

**Designed by @Alksndritm** · [Alksndr55](https://github.com/Alksndr55)

Собственные материалы распространяются по [CC BY-NC-SA 4.0](v2/LICENSE.md). Сторонние компоненты, модели и программы сохраняют свои лицензии.

## Поддержать проект

**Осциллограф Siglent SDS1204X HD.** Пульсации любят прятаться между цифрами мультиметра. Осциллограф поможет их поймать и проверить питание при запуске и передаче.

[Скинуться на осциллограф через Т‑Банк](https://t.tb.ru/pm_short/89zrJmEhG7B)

**Микроскоп Leica IVESTA 3.** У припоя иногда свой план монтажа. Под микроскопом удобнее паять мелкие детали и вовремя замечать перемычки между выводами.

[Скинуться на микроскоп через Сбер](https://messenger.sbrf.ru/sl/KsiFZJu4xBxTLGTPz)
