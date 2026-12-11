<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/schedule-i/)

# Schedule I - Hyland Lab Stash Case Mod Menu & Cheat Engine Table (.CT, +16) v1.0 [EN / RU]

I built a reversible Cheat Engine table (`.CT`, +16 AOB scripts, RU & EN) and a native IL2CPP in-game Mod Menu (`version.dll`, Hyland Lab Stash Case MK-IV) for **Schedule I** (`v0.4.7f12`, Unity `2022.3.62f2` IL2CPP x64).

- **Free right away (Day 0):** clean flat `.CT` tables (`ScheduleI_RU_v1.0.CT` and `ScheduleI_EN_v1.0.CT`) on GitHub Releases, Boosty, PlayGround, and FearLess CE.
- **In-game Mod Menu (`ScheduleI-ModMenu-v1.0.zip`):** opens in 14-day Early Access on [Boosty («Flagships 14d» / 290 RUB)](https://boosty.to/cd_tixo/posts/03273e47-9825-466d-9017-c189cd92d95d) and becomes open to everyone on Day 15.

**[Video demo, screenshots & full game page](https://neoru-droid.github.io/en/games/schedule-i/)**

![Hyland Lab Stash Case v1.0 - Lab Tab (EN)](docs/screenshots/06_lab_case_en.png)

## Cheat Engine Table (.CT, +16, Free on Day 0)

All 16 scripts use unique RIP-masked AOB scans on `GameAssembly.dll` with exact byte restoration on disable (verified across 2 full enable/disable cycles on vanilla `Schedule I.exe`):

- **Player:** God Mode (no damage), Infinite Stamina (no sprint drain), Move Speed Multiplier (`2.0x`, editable float).
- **Economy & Casino:** Free Cash Purchases (`$0`) + live Online Bank Balance pointer, Free Online/Bank Purchases (`$0`), XP & Rank Multiplier (`5x`, editable int), Instant Business Money Laundering, Casino Slots Always Jackpot.
- **World & Police:** Freeze Time of Day (`0.0x`), Disable Curfew (`21:00 - 05:00`), Invisible to Police Patrols, Police Ignore Crimes (stealth), Never Wanted (zero pursuit level).
- **Lab & Production:** Fast Plant Growth (`60x`), Instant Mixing Station, Instant Chemistry / Drying Rack / Cauldron.

![Cheat Engine Table v1.0 (+16, EN) over live gameplay](docs/screenshots/11_ce_live_en.png)

## Hyland Lab Stash Case Mod Menu (`F1` / `F2` / `L3+R3`)

Single native `version.dll` overlay (no BepInEx or MelonLoader conflict), designed for single-player and co-op hosts:

- **Lab tab (`F1`):** live bubbling Purity Flask (`Standard / Premium / Heavenly`), analog Police Heat dial, Instant Grow All plants & shrooms, Finish All Lab Stations (mixing, chemistry, ovens, cauldrons, drying racks), Collect All Dealer Cash, Finish Laundering, Clear Wanted & Cartel, Police Blindness, No Curfew, God & Stamina, Free Shop & Unlimited ATM, and quick `+$25K` / `+XP` / `+20 OG Kush` / `+20 Shrooms` / `Cheetah` drops.
- **Empire tab:** interactive 6-district Hyland Point map showing live Cartel influence and click-to-teleport (8 locations + Undo), Cash & Bank injections, Suppress Cartel to 0%, and 2-click protected mass unlocks (auto-creates a save backup first) for all 6 regions + Sewer, Kingpin rank, and all drug lines + 100% customer loyalty.
- **Spawner tab:** live `ScheduleOne.Registry` browser (226 items) with instant RU/EN search, quantity (`x1 / x5 / x20 / x60`) and quality selectors, 6 vehicles (`Cheetah`, `Veeper`, `Bruiser`, etc.), and instant staff hiring (`Botanist`, `Chemist`, `Handler`, `Cleaner`).
- **World tab:** Time-of-Day jumps, time speed slider down to `0.0x` freeze, move speed & jump sliders, weather & lightning trigger, FreeCam (`Alt+7`), and Casino 100x Jackpot (`Alt+8`).
- **Compact `F2` Quick Strip:** narrow top bar over live gameplay without dimming the screen (`Cops 0%`, `Grow All`, `Lab Done`, `+$25K`, `Dealers`, live `$Cash / $Bank`).
- **Safety & Steam Deck:** up to 5 rotating offline save snapshots with 1-click restore, 9-module `TrainerSafeGuard` diagnostics, live `RU / EN` toggle, `80% / 100% / 125%` scaling (auto-fits `1280x800`), and `Alt+0` full vanilla rollback.

## Screenshots

| Lab Tab (EN) | 6-District Map & Empire |
| :---: | :---: |
| ![Lab Tab EN](docs/screenshots/06_lab_case_en.png) | ![Empire 6-District Map](docs/screenshots/02_empire_map_ru.png) |

| Live 226-Item Spawner & Vehicles | Compact F2 Quick Strip |
| :---: | :---: |
| ![Spawner Tab](docs/screenshots/03_spawner_ru.png) | ![F2 Quick Strip](docs/screenshots/07_f2_quick_strip_ru.png) |

## Install

### Cheat Engine Table (.CT)
1. Download `ScheduleI_EN_v1.0.CT` (or `ScheduleI_RU_v1.0.CT`) from [GitHub Releases](https://github.com/neoru-droid/schedule-i-mod-ru/releases/latest).
2. Open it in Cheat Engine `7.5+`, attach to `Schedule I.exe` after loading your save, and enable options one by one (avoid `Ctrl+A`).

### Mod Menu (Windows)
1. Extract `version.dll` into the Schedule I game folder (next to `Schedule I.exe`).
2. Launch the game and load your save.
3. Press `F1` (Case), `F2` (Quick Strip), or `L3 + R3` on controller. Press `Alt+0` to reset all mods back to vanilla.
4. To uninstall, delete `version.dll` (and `hyland_lab_mod.ini` if created).

### Mod Menu (Steam Deck / Linux Proton)
1. Copy `version.dll` into the game folder or run `sh install-steamdeck.sh`.
2. Add to Steam Launch Options:
   ```text
   WINEDLLOVERRIDES="version=n,b" %command%
   ```

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `ScheduleI_RU_v1.0.CT` | 0 / 61 | `af946bae07b374ae8dbb50d816f4a9d4b9ce570142dcd11ff53c4945f5a0f6c4` | [Open](https://www.virustotal.com/gui/file/af946bae07b374ae8dbb50d816f4a9d4b9ce570142dcd11ff53c4945f5a0f6c4) |
| `ScheduleI_EN_v1.0.CT` | 0 / 61 | `8d2d1dba157b3f6da297d0fca7af8279ab55e6d450f377d3fa8e27d4366162ce` | [Open](https://www.virustotal.com/gui/file/8d2d1dba157b3f6da297d0fca7af8279ab55e6d450f377d3fa8e27d4366162ce) |
| `ScheduleI-ModMenu-v1.0.zip` | 0 / 67 | `3ec111121b9b0486c9d44c5030fb2ffb566e646dd9ae77507fd77f888e15a417` | [Open](https://www.virustotal.com/gui/file/3ec111121b9b0486c9d44c5030fb2ffb566e646dd9ae77507fd77f888e15a417) |
| `version.dll` (inside ZIP) | 0 / 67 | `66aeae5104912e2f38f37d78010f7e2d07c5320a5a8f5ff3fa2dfb380d726b74` | [Open](https://www.virustotal.com/gui/file/66aeae5104912e2f38f37d78010f7e2d07c5320a5a8f5ff3fa2dfb380d726b74) |

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Schedule I - Мод-меню «Лабораторный кейс Хайленд-Лаб» и таблица .CT (+16) v1.0

Сделал для **Schedule I** (`v0.4.7f12`, Unity IL2CPP x64) отдельную таблицу Cheat Engine (`.CT`, +16 AOB-скриптов на русском и английском) и внутриигровое мод-меню в виде полевого кейса Хайленд-Лаб (`version.dll`, без конфликта с BepInEx/MelonLoader).

- **Сразу открыто для всех:** чистые таблицы `ScheduleI_RU_v1.0.CT` и `ScheduleI_EN_v1.0.CT` в GitHub Releases, на Boosty, PlayGround и FearLess CE.
- **Мод-меню (`ScheduleI-ModMenu-v1.0.zip`):** 14 дней в раннем доступе на [Boosty («Флагманы и всё сразу» 290 ₽)](https://boosty.to/cd_tixo/posts/03273e47-9825-466d-9017-c189cd92d95d), на 15-й день открывается для всех.

**[Видео-демо, скриншоты и страница игры на витрине](https://neoru-droid.github.io/games/schedule-i/)** · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Лабораторный кейс Хайленд-Лаб v1.0 - Вкладка Лаба](docs/screenshots/01_lab_case_ru.png)

## Таблица для Cheat Engine (.CT, +16)

Все 16 скриптов работают по уникальным AOB-сигнатурам `GameAssembly.dll` и возвращают исходные байты при отключении:

- **Игрок:** бессмертие, бесконечная выносливость, настраиваемый множитель скорости бега (`x2.0`).
- **Экономика и казино:** бесплатные покупки за наличные (`$0`) и живой указатель онлайн-банка, бесплатные покупки по карте (`$0`), настраиваемый множитель опыта и ранга (`x5`), мгновенный отмыв денег в бизнесах, джекпот в слотах казино.
- **Город и полиция:** заморозка времени суток (`0.0x`), отключение комендантского часа (`21:00 - 05:00`), невидимость для патрулей, стелс от полиции, обнуление уровня розыска.
- **Лаба и производство:** ускоренный рост кустов (`x60`), мгновенная станция смешивания, мгновенные химстанция, сушилка и котёл.

![Таблица Cheat Engine v1.0 (+16, RU) поверх игры](docs/screenshots/10_ce_live_ru.png)

## Мод-меню «Лабораторный кейс Хайленд-Лаб» (`F1` / `F2` / `L3+R3`)

Работает напрямую через один `version.dll` в одиночной игре и у хоста кооперативной сессии:

- **Вкладка «Лаба» (`F1`):** живая колба чистоты партии (`Стандарт / Премиум / Небесное`), шкала давления полиции, мгновенное доращивание всех кустов и грибов, завершение всех варок, миксов, печей и сушилок, сбор кассы со всех дилеров, отмыв бизнесов, невидимость для полиции, отмена комендантского часа, бессмертие и стамина, бесплатный магазин и безлимитный ATM, быстрые дропы `+$25K`, `+XP`, `+20 OG Kush`, `+20 Грибы` и авто `Cheetah`.
- **Вкладка «Империя»:** интерактивная карта 6 районов Хайленд-Пойнт с процентом влияния картеля и телепортом по клику (8 точек + откат), выдача наличных и банка, подавление картеля до 0%, а также 2-кликовые открытия с авто-бэкапом сейва (все 6 районов + канализация, ранг Kingpin, все ветки сортов и 100% лояльность клиентов).
- **Вкладка «Спавнер»:** живой каталог из 226 предметов реестра игры с русскими названиями и поиском (RU / EN), выбором количества и качества, спавн 6 машин (`Cheetah`, `Veeper`, `Bruiser` и др.) и быстрый найм персонала (`Ботаник`, `Химик`, `Грузчик`, `Уборщик`).
- **Вкладка «Город»:** быстрый выбор времени суток, скорость течения времени до паузы `0.0x`, ползунки скорости бега и прыжка, погода и удар молнии, свободная камера (`Alt+7`) и джекпот в слотах казино (`Alt+8`).
- **Быстрая панель `F2`:** узкая верхняя полоса поверх игры без затемнения экрана (`Копы 0%`, `Дорастить`, `Варки`, `+$25K`, `Дилеры`, живой баланс).
- **Откат, бэкапы и Steam Deck:** до 5 офлайн-снимков сохранений с восстановлением в 1 клик, диагностика 9 модулей, переключение `RU / EN` и масштаба (`80% / 100% / 125%`), полный откат всех модов в ваниллу по `Alt+0`.

## Скриншоты

| Вкладка «Лаба» (RU) | Карта 6 районов и Империя |
| :---: | :---: |
| ![Вкладка Лаба](docs/screenshots/01_lab_case_ru.png) | ![Карта 6 районов](docs/screenshots/02_empire_map_ru.png) |

| Живой спавнер 226 предметов | Быстрая панель F2 поверх игры |
| :---: | :---: |
| ![Спавнер](docs/screenshots/03_spawner_ru.png) | ![Быстрая панель F2](docs/screenshots/07_f2_quick_strip_ru.png) |

| Вкладка «Город» (масштаб 80%) | Диагностика и офлайн-бэкапы |
| :---: | :---: |
| ![Вкладка Город 80%](docs/screenshots/09_scale_80pct_deck.png) | ![О моде и бэкапы](docs/screenshots/05_about_ru.png) |

## Установка

### Таблица Cheat Engine (.CT)
1. Скачай `ScheduleI_RU_v1.0.CT` из [GitHub Releases](https://github.com/neoru-droid/schedule-i-mod-ru/releases/latest).
2. Открой файл в Cheat Engine `7.5+`, выбери процесс `Schedule I.exe` после загрузки сохранения и включай нужные пункты по одному (без `Ctrl+A`).

### Мод-меню (Windows)
1. Распакуй `version.dll` в папку игры (рядом с `Schedule I.exe`).
2. Запусти игру и загрузи сохранение.
3. Нажми `F1` (кейс), `F2` (быстрая панель) или `L3 + R3` на геймпаде. `Alt+0` откатывает все активные функции.
4. Для удаления убери `version.dll` (и `hyland_lab_mod.ini`, если создавался) из папки игры.

### Мод-меню (Steam Deck / Linux Proton)
1. Скопируй `version.dll` в папку игры или запусти `sh install-steamdeck.sh`.
2. Добавь в параметры запуска Steam:
   ```text
   WINEDLLOVERRIDES="version=n,b" %command%
   ```

Автор: **neoru-droid**
