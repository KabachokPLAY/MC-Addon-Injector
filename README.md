# MC Addon Injector

**Fast LAN addon installer (`.mcaddon`, `.mcpack`, `.zip`) for Minecraft: Bedrock Edition on Nintendo Switch (Atmosphère CFW).**

> **English** | [Русская версия ниже](#русская-версия) | [Project Website (GitHub Pages)](https://kabachokplay.github.io/MC-Addon-Injector/)

![Switch UI Preview (EN)](docs/switch-ui-en.png)

---

## Why This Exists

Installing custom Bedrock add-ons (`.mcaddon`, `.mcpack`, texture packs, resource packs, behavior packs) on a modded Nintendo Switch (`0100D71004694000`) via Checkpoint, JKSV, or DBI MTP Responder is notoriously slow: unpacked packs often contain **thousands of tiny files**, turning MTP/SD transfers and full save backup/restore cycles into a multi-minute chore.

**MC Addon Injector** solves this with a LAN web workflow inspired by [NX-Title-Editor](https://github.com/ImmortalEye3115/NX-Title-Editor):
1. Launch `MCAddonInjector.nro` on your Switch.
2. Open the displayed local URL (`http://<switch-ip>:8080`) in any browser on your PC or phone.
3. Drag & drop your `.mcaddon`, `.mcpack`, or `.zip` file — it streams to the Switch as **one single file** and extracts locally straight into Minecraft's mounted save container (`games/com.mojang/...`).

---

## Features

- **Zero PC software required** — responsive dark Web UI served straight from the `.nro` (`romfs:/web/index.html`).
- **Native 1280×720 Switch GUI** — crisp anti-aliased Segoe UI cards, live storage bar, live extraction progress, and activity log.
- **Bilingual (EN / RU)** — switchable in one click in the Web UI or with the **`L`** button on Switch (saved persistently).
- **Smart Bedrock archive parser**:
  - Supports flat `.mcpack`, foldered `.mcpack`, multi-pack `.mcaddon`, and nested `.mcpack` inside `.mcaddon`.
  - Parses JSONC `manifest.json` (UTF-8 BOM, `//` and `/* */` comments, trailing commas) and resolves `texts/en_US.lang` / `texts/ru_RU.lang` names.
  - Automatically routes packs to `resource_packs`, `behavior_packs` (including `script` modules), `skin_packs`, `world_templates` (or `development_*_packs` optionally).
- **Installed Packs Manager** — browse all installed packs by category, search by name/folder/UUID, and delete packs safely from the browser.
- **Save-safety first**:
  - Dynamically verifies the mounted Account Save (`0100D71004694000`) layout (`games/com.mojang/...`) before writing — never writes blindly.
  - Pre-flight free space check before touching the save.
  - Periodic `fsdevCommitDevice` every **150 files or 8 MB** to prevent Horizon OS save journal overflow.
  - Locks the **HOME** button and app exit during active writes, with rollback on write failure.
  - Optional SD backup of replaced/deleted packs (`sdmc:/switch/MCAddonInjector/backups/`).
  - Zip Slip (`../`) path traversal protection.

---

## Installation & Usage

1. Download `MCAddonInjector.nro` from **Releases** and copy it to your SD card:
   ```text
   sdmc:/switch/MCAddonInjector/MCAddonInjector.nro
   ```
2. Make sure **Minecraft is closed**.
3. Open Homebrew Menu via **Title Takeover** (hold **`R`** while launching any installed game — *avoid Applet Mode / Album* for large packs).
4. Launch **MC Addon Injector**.
5. Open the URL shown on the Switch screen (`http://192.168.x.x:8080`) in a browser on the same Wi-Fi/LAN network.
6. Drop one or more `.mcaddon`, `.mcpack`, or `.zip` files into the browser and wait for extraction & commit to finish.
7. Press **`+`** on Switch to exit safely, then launch Minecraft — your packs will appear under **Global Resources** and **World Resource/Behavior Packs**.

### Switch Controls
| Button | Action |
|---|---|
| `←` / `→` | Switch active Switch user profile (if multiple Minecraft saves exist) |
| `L` | Toggle UI language (`RU` / `EN`) |
| `Y` | Refresh network IP & save free space |
| `+` | Safe exit (locked while writing to save) |

---

## Building from Source

Requires [devkitPro](https://devkitpro.org/) with `devkitA64`, `libnx`, `switch-tools`, `switch-zlib`, and `switch-minizip`:

```bash
# Linux / macOS / devkitPro MSYS2
make -j$(nproc)

# Or using the helper script
./build.sh -j4
```

Run host unit tests:
```bash
g++ -std=gnu++17 -DHOST_TEST -Iinclude \
  tests/test_core.cpp source/json_util.cpp source/manifest.cpp \
  source/app_state.cpp source/save_manager.cpp -o test_core && ./test_core
```

---

<a id="русская-версия"></a>
## Русская версия

![Switch UI Preview (RU)](docs/switch-ui-ru.png)

### Зачем это нужно
Установка аддонов Minecraft Bedrock на прошитый Nintendo Switch через Checkpoint, JKSV или DBI (MTP) занимает много времени: распакованные текстурпаки и аддоны состоят из **тысяч мелких файлов**, а при работе через сейв-менеджеры приходится ещё и дампить/восстанавливать весь сейв целиком.

**MC Addon Injector** решает это по принципу [NX-Title-Editor](https://github.com/ImmortalEye3115/NX-Title-Editor):
- Запускаешь `.nro` на Switch и открываешь указанный локальный адрес (`http://192.168.x.x:8080`) в браузере на ПК или телефоне.
- Перетаскиваешь `.mcaddon`, `.mcpack` или `.zip` — архив улетает на Switch **одним файлом** и локально распаковывается прямо в примонтированный сейв Minecraft (`games/com.mojang/...`).

### Установка и запуск
1. Скачай `MCAddonInjector.nro` из раздела **Releases** и скопируй на SD-карту в `sdmc:/switch/MCAddonInjector/MCAddonInjector.nro`.
2. Закрой Minecraft.
3. Запусти Homebrew Menu через **Title Takeover** (удерживая **`R`** при запуске любой игры, не через Альбом) и открой **MC Addon Injector**.
4. Открой показанный на экране Switch адрес `http://192.168.x.x:8080` в браузере на ПК/телефоне в той же Wi-Fi сети.
5. Закинь нужные `.mcaddon` / `.mcpack` / `.zip` файлы, дождись завершения распаковки, выйди по кнопке **`+`** и запускай Minecraft.

> **Совет по безопасности:** перед первым использованием сделайте резервную копию сейва Minecraft в JKSV или Checkpoint.

---

## Credits

- Created by **KabachokPLAY** with **Google Gemini** (`gemini-code-assist[bot]`).
- LAN Web UI workflow inspired by [NX-Title-Editor](https://github.com/ImmortalEye3115/NX-Title-Editor).

## License

MIT License — see [LICENSE](LICENSE).
