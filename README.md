![Cobl mod: CS2 maps for Bodycam](cover.png)

# Cobl mod: CS2 maps for Bodycam

Cobblestone, Nuke and Train from Counter-Strike 2 are now in Bodycam.

**[Download the latest version](https://github.com/Gdf027/Cobblestone/releases/latest)** · Discord: https://discord.gg/aPZ8qk26Yz

**VirusTotal:** [0 of 62 detections](https://www.virustotal.com/gui/file/80042c84f9d8da1989084a6863f38376ade8b70bf3c87100522423390432d988)

[Русская версия ниже](#cobl-mod-карты-cs2-для-bodycam)

## Screenshots

**Nuke**

<p>
<img src="screenshots/nuke_1_outside.jpg" width="99%" alt="Nuke, outside">
<img src="screenshots/nuke_2_bombsite_b.jpg" width="49%" alt="Nuke, bombsite B">
<img src="screenshots/nuke_3_alley.jpg" width="49%" alt="Nuke, between the buildings">
</p>

**Train**

<p>
<img src="screenshots/train_1_hall.jpg" width="99%" alt="Train, bombsite hall">
<img src="screenshots/train_2_yard.jpg" width="49%" alt="Train, yard in the rain">
<img src="screenshots/train_3_dock.jpg" width="49%" alt="Train, dock">
</p>

**Cobblestone**

<p>
<img src="screenshots/1_gate.jpg" width="99%" alt="Cobblestone, castle gate">
<img src="screenshots/2_fountain_day.jpg" width="49%" alt="Cobblestone, fountain by day">
<img src="screenshots/5_frost_weapon.jpg" width="49%" alt="Cobblestone, frost on the weapon">
</p>

## Features

- **Three maps from CS2:** Cobblestone, Nuke and Train, with the light and sky of the original maps.
- **Your own weather on Cobblestone:** choose the time (morning, day, evening, night) and one of 11 weather types, from clear sky and fog to a thunderstorm and a blizzard, or random. Dynamic weather for Nuke and Train is coming soon.
- **Three modes:** Competitive CS with a bomb, Team Deathmatch and Deathmatch.
- **Bots:** Normal, Hard or no bots at all. They attack sites, plant, defuse, throw grenades and hold positions.
- **One launcher:** finds the games, builds the maps, installs everything and updates itself. English and Russian.
- **Your Bodycam stays as it is:** the mod lives in a separate copy of the game.

## How it works

- **Separate copy of the game.** The launcher makes its own copy of Bodycam next to the original and installs the mod only there. Your regular Bodycam is not changed.
- **Anti-cheat is off in that copy only.** Easy Anti-Cheat does not allow modded files, so the copy starts without it. Your regular Bodycam keeps its anti-cheat on.
- **The map is built on your PC.** CS2 and Bodycam use different engines, so the launcher converts the map from your own CS2 files. That is why you need CS2 installed.
- **No Steam login.** The launcher never asks for your password. It uses the Steam app that is already running.

## Requirements

- Bodycam 0.9.3 or newer and Counter-Strike 2, both in Steam on your PC
- Windows 10/11 x64
- 15–40 GB of free space on the drive with Bodycam while a map is being built. 4–16 GB per map stay in use

## Which file to download

You need only **`Cobl-mod_0.2.0.zip`**. The launcher uses the other files in the release by itself.

| File in the release | What it is for |
|---|---|
| `Cobl-mod_0.2.0.zip` | **The mod. Download this one** |
| `Cobl-mod.exe` | The launcher alone: version 0.1.0 updates itself with it |
| `manifest.json` | Version number, links and checksums: the launcher checks here for updates |
| `manifest.json.sig` | Signature of the manifest: the launcher refuses an update that was changed by someone else |

Inside the archive:

| File | What it is |
|---|---|
| `Cobl-mod.exe` | The launcher with the mod inside |
| `cbble_set2.bin` | Ready-made lighting for weather and time of day on Cobblestone. Keep it next to the launcher |
| `README.txt` | Instructions in English and Russian |
| `LICENSE-UE4SS.txt`, `LICENSE-retoc.txt` | Licenses of the third-party tools used by the mod |

## Installation

1. Download `Cobl-mod_0.2.0.zip` from [Releases](https://github.com/Gdf027/Cobblestone/releases/latest) and unpack the whole archive.
2. Run `Cobl-mod.exe`. The exe is not signed, so Windows may show a warning: **More info → Run anyway**.
3. Pick a map and a mode and press **Play**. The first time, the map is built from your own CS2, which takes 5–30 minutes. After that it takes seconds. **Build all maps** builds all three in a row.

**Already have 0.1.0?** Press **Update** in the launcher. The Cobblestone map will be built again once.

## Known issues

- Online play is experimental and has had very little testing. Enable **Create a server** in the launcher, and your friend joins from the server list. Everyone needs the same version: 0.2.0 does not connect to 0.1.0.
- Windows may warn about the launcher because the exe is not signed.

## Report a bug

Press **Report an error** in the launcher. It saves one file with the logs, `Cobl-mod_report_….zip`, to your desktop. Nothing is sent automatically.

Describe what happened and send the file **privately**: email it to **cobl.mod.support@gmail.com**, message the Telegram channel (https://t.me/coblmod) or DM the admin of our Discord server (https://discord.gg/aPZ8qk26Yz). Please do not attach it to GitHub Issues or post it in public channels: it contains your logs and your nickname.

## Uninstall

Press **Uninstall mod** in the launcher. Your regular Bodycam is not touched.

*Unofficial fan project, not affiliated with Reissad Studio or Valve. The download contains no CS2 map files: you need your own copy of both games.*

---

# Cobl mod: карты CS2 для Bodycam

Cobblestone, Nuke и Train из Counter-Strike 2 теперь в Bodycam.

**[Скачать последнюю версию](https://github.com/Gdf027/Cobblestone/releases/latest)** · Discord: https://discord.gg/aPZ8qk26Yz · Telegram: https://t.me/coblmod

**VirusTotal:** [0 из 62 антивирусов](https://www.virustotal.com/gui/file/80042c84f9d8da1989084a6863f38376ade8b70bf3c87100522423390432d988)

[Скриншоты](#screenshots)

## Что есть

- **Три карты из CS2:** Cobblestone, Nuke и Train, со светом и небом оригинальных карт.
- **Своя погода на Cobblestone:** выбираете время (утро, день, вечер, ночь) и одну из 11 погод, от ясного неба и тумана до грозы и метели, или случайно. Динамическая погода для Nuke и Train скоро появится.
- **Три режима:** соревновательный CS с бомбой, командный бой (TDM) и дезматч.
- **Боты:** нормальные, сложные или совсем без ботов. Атакуют точки, ставят и обезвреживают бомбу, бросают гранаты, держат позиции.
- **Один лаунчер:** сам находит игры, собирает карты, всё ставит и обновляется. Русский и английский.
- **Обычная Bodycam не меняется:** мод живёт в отдельной копии игры.

## Как это работает

- **Отдельная копия игры.** Лаунчер создаёт рядом с оригиналом свою копию Bodycam и ставит мод только в неё. Обычная Bodycam не меняется.
- **Античит выключен только в этой копии.** Easy Anti-Cheat не пропускает изменённые файлы, поэтому копия запускается без него. В обычной Bodycam античит остаётся включён.
- **Карта собирается на вашем ПК.** У CS2 и Bodycam разные движки, поэтому лаунчер преобразует карту из ваших файлов CS2. Для этого CS2 и должна быть установлена.
- **Вход в Steam не нужен.** Лаунчер никогда не спрашивает пароль. Он использует уже запущенный Steam.

## Что нужно

- Bodycam 0.9.3 или новее и Counter-Strike 2, обе в Steam на вашем ПК
- Windows 10/11 x64
- 15–40 ГБ свободного места на диске с Bodycam на время сборки карты. Потом остаётся 4–16 ГБ на карту

## Какой файл скачать

Нужен только **`Cobl-mod_0.2.0.zip`**. Остальные файлы релиза лаунчер использует сам.

| Файл в релизе | Зачем он |
|---|---|
| `Cobl-mod_0.2.0.zip` | **Сам мод. Скачивайте его** |
| `Cobl-mod.exe` | Лаунчер отдельно: через него обновляется версия 0.1.0 |
| `manifest.json` | Номер версии, ссылки и контрольные суммы: по нему лаунчер узнаёт об обновлении |
| `manifest.json.sig` | Подпись манифеста: если обновление кто-то подменил, лаунчер его не поставит |

Что внутри архива:

| Файл | Что это |
|---|---|
| `Cobl-mod.exe` | Лаунчер, сам мод внутри него |
| `cbble_set2.bin` | Готовый свет для погоды и времени суток на Cobblestone. Держите рядом с лаунчером |
| `README.txt` | Инструкция на русском и английском |
| `LICENSE-UE4SS.txt`, `LICENSE-retoc.txt` | Лицензии сторонних программ, которые использует мод |

## Установка

1. Скачайте `Cobl-mod_0.2.0.zip` в [Releases](https://github.com/Gdf027/Cobblestone/releases/latest) и распакуйте архив целиком.
2. Запустите `Cobl-mod.exe`. У exe нет цифровой подписи, поэтому Windows может показать предупреждение: **Подробнее → Выполнить в любом случае**.
3. Выберите карту и режим и нажмите **Играть**. В первый раз карта собирается из вашей CS2, это 5–30 минут. Дальше запуск занимает секунды. Кнопка **Собрать все карты** соберёт все три подряд.

**Уже есть 0.1.0?** Нажмите в лаунчере **Обновить**. Карта Cobblestone один раз соберётся заново.

## Известные проблемы

- Игра по сети экспериментальная и почти не проверена. Включите в лаунчере **Создать сервер**, а друг войдёт через список серверов. Версия у всех должна быть одинаковая: 0.2.0 не соединяется с 0.1.0.
- Windows может предупредить о лаунчере, потому что у exe нет цифровой подписи.

## Сообщить об ошибке

Нажмите в лаунчере **Отчёт об ошибке**. На рабочем столе появится один файл с журналами, `Cobl-mod_report_….zip`. Сам он никуда не отправляется.

Напишите, что случилось, и пришлите файл **лично**: на почту **cobl.mod.support@gmail.com**, сообщением Telegram-каналу (https://t.me/coblmod) или администратору нашего сервера Discord (https://discord.gg/aPZ8qk26Yz). Не прикладывайте его к GitHub Issues и не выкладывайте в общие каналы: внутри журналы и ваш никнейм.

## Удаление

Кнопка **Удалить мод** в лаунчере. Обычная Bodycam не трогается.

*Неофициальный фанатский проект, не связан с Reissad Studio и Valve. Файлов карт CS2 в архиве нет: нужны свои копии обеих игр.*
