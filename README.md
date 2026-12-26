<div align="center">
  <img src="docs/img/icon.png" alt="DPS Meter" width="100" />
  <h1>aion2t.com DPS Meter</h1>
  <p>Real-time DPS overlay for <strong>Aion 2</strong> (PC client)</p>

  [![Version](https://img.shields.io/badge/version-1.2.3-blue)](#download)
  [![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-lightgrey)](#download)
  [![Website](https://img.shields.io/badge/website-aion2t.com%2Fdps--meter-orange)](https://aion2t.com/dps-meter)

  [**⬇ Download v1.2.3**](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe) · [Website](https://aion2t.com/dps-meter) · [Report a Bug](https://github.com/Grachy/aion2t-dps-meter/issues)

  [SHA-256](docs/aion2t-dps-setup-1.2.3-x64.exe.sha256)

  [Release notes for 1.2.3](docs/release-notes-1.2.3.md) · [All changes in 1.1.47-1.1.49](docs/release-notes-1.1.47-1.1.49.md)

  Updated December 26, 2026.

  ---

  🇬🇧 English · [🇷🇺 Русский](#ru) · [🇩🇪 Deutsch](#de) · [🇫🇷 Français](#fr) · [🇪🇸 Español](#es) · [🇧🇷 Português](#pt) · [🇯🇵 日本語](#ja) · [🇰🇷 한국어](#ko) · [🇨🇳 简体中文](#zh-hans) · [🇹🇼 繁體中文](#zh-hant)
</div>

---

## What is it?

A lightweight transparent overlay that reads Aion 2 network packets and shows **real-time DPS** for every member of your party — no game files are modified, nothing is injected.

> Works with the **PC (Windows) client** of Aion 2.

## Screenshots

| Skill breakdown | Buff timeline | Fight history |
|:-:|:-:|:-:|
| ![Skill breakdown](docs/img/screen1.jpg) | ![Buff timeline](docs/img/screen2.jpg) | ![Fight history](docs/img/screen3.jpg) |

## Features

- **Real-time DPS** — updates every 500 ms for all party members
- **Skill breakdown** — click any player to see which skills deal the most damage, with icons, hit counts, crit rates and more
- **Buff timeline** — see which buffs were active and how they affected DPS throughout the fight
- **Fight history** — browse past fights, filter by boss or class, compare your performance
- **Party selector** — switch between multiple parties / instances on the fly
- **Boss tracking** — shows the current boss name and total damage dealt to it
- **Auto-detect local player** — your character is highlighted automatically
- **Always-on-top transparent overlay** — stays visible over the game at any resolution
- **Resizable** — drag any edge to fit your screen layout
- **Hotkey reset** — `Ctrl+R` clears all DPS data and starts fresh
- **10 languages** — English, Русский, Deutsch, Français, Español, Português, 日本語, 한국어, 简体中文, 繁體中文
- **One-click updates** — the app downloads and installs verified new versions

## Download & Install <a name="download"></a>

The meter captures traffic through **Npcap**. The meter installer checks for it and opens the official download page if it is missing.

### 1. Install Npcap (required)

Download and run the installer from **[npcap.com/#download](https://npcap.com/#download)**. In the Npcap installer:

- ✅ tick **"Install Npcap in WinPcap API-compatible Mode"** — without it the meter can't find `wpcap.dll` and shows *"Npcap is required for packet capture"*.
- ⬜ leave **"Restrict Npcap driver's access to Administrators only"** **unchecked** — if it's on, the meter (run as a normal user) can't open the adapter and the overlay stays empty. (If it's already on, run the meter as administrator.)

The Npcap installer itself elevates via UAC automatically — you don't need to start it as admin manually.

### 2. Install the meter

**[⬇ Download aion2t-dps-setup-1.2.3-x64.exe](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

[SHA-256](docs/aion2t-dps-setup-1.2.3-x64.exe.sha256)

1. Download the installer above
2. Run it — if Windows SmartScreen appears, click **More info → Run anyway**
3. Launch **aion2t.com DPS** from the Start menu or desktop shortcut
4. Start Aion 2 and enter a dungeon — the overlay populates automatically

| | |
|---|---|
| OS | Windows 10 / 11 (x64) |
| Packet capture | **Npcap** in WinPcap API-compatible mode — [npcap.com](https://npcap.com/#download) |
| Runtime | WebView2 (preinstalled on Windows 10/11 via Microsoft Edge) |
| Network | Must be on the same machine as the Aion 2 client |
| Privileges | Standard user to run the meter; admin only to install Npcap |

## Hotkeys

| Hotkey | Action |
|--------|--------|
| `Ctrl+R` | Reset all DPS data |
| Drag window edge | Resize overlay |

## What's New in 1.2.3

Choose world bosses to mark on the in-game map and see the nearest kibelisk for each route. Search and name individual boss attacks, compare different players across fights, and see full dungeon run times when the game timer is available.

[Release notes](docs/release-notes-1.2.3.md)

## What's New in 1.2.2

AUTO mode now counts opening hits even when boss or party recognition is delayed. Compare fights side by side, customize 12 new damage columns and open character profiles in a separate window. This update also adds 24 Verteron boss markers and refreshes Global game data.

[Release notes](docs/release-notes-1.2.2.md)

## What's New in 1.2.1

The boss enrage countdown is back. Bloodlust refreshes now reset the timer correctly. Shield absorption is credited to the caster and shown separately from healing. PvP history now includes server-reported arena stats.

[Release notes](docs/release-notes-1.2.1.md)

## What's New in 1.2.0

Combat Assist now has six settings tabs and three independent buff panels. Updated skill descriptions and perks, improved Global damage tracking and shield handling in PvP, and fixed missing fights when starting the meter mid-battle.

[Release notes](docs/release-notes-1.2.0.md)

## What's New in 1.1.64

Combat Assist now tracks more effects across all nine classes, including Bloodlust. Updated 10v10 PvP team detection, AUTO mode switching and minimap position updates. DPS Meter stores your confirmed Premium expiry date locally and checks for renewal during the final day.

[Release notes](docs/release-notes-1.1.64.md)

## What's New in 1.1.63

Keep manual shop stock available to everyone. The background shop parser is now off by default and requires a separate opt-in from Premium users.

[Release notes](docs/release-notes-1.1.63.md)

## What's New in 1.1.62

Add large hidden cube tracking with separate radar/map filters and blue-and-yellow icons. Add optional personal resource and negative-effect panels, improve boss attempts and Global rDPS attribution, and update combat assist, replay stagger, regional checklists and support recording.

[Release notes](docs/release-notes-1.1.62.md)

## What's New in 1.1.61

Reset the DPS counter after a Ludra wipe and count damage on the next pull. Recognize Sanctuary bosses on all three difficulties, include ten-player raids in AUTO, and recheck Premium every 15 minutes on linked devices.

[Release notes](docs/release-notes-1.1.61.md)

## What's New in 1.1.60

Improve player identification, combat power and summon damage attribution. Filter skills by the selected player in live and saved fights. Add boss attack uptime, an enrage estimate and timed training dummy rounds.

[Release notes](docs/release-notes-1.1.60.md)

## What's New in 1.1.59

Fix a Windows graphics-resource leak and repeated overlay window work. Bound ordinary AUTO combat data to 10 minutes and PvP to 20 minutes while protecting boss fights until saved. Improve AUTO boss transitions and delayed UI updates.

[Release notes](docs/release-notes-1.1.59.md)

## What's New in 1.1.58

Improve fight statistics and merchant performance; add configurable skill columns, a 100% crit filter, Nightmare history and a history button in the module overlay. Separate character and server morph limits in the checklist.

[Release notes](docs/release-notes-1.1.58.md)

## What's New in 1.1.57

Fix both Thamon absorption phases and installer language selection; optimize the automatic merchant, add checklist character removal, show mob names on transparent minimaps, and add estimated player stagger to replays.

[Release notes](docs/release-notes-1.1.57.md)

## What's New in 1.1.56

Improve instance and ExitLag reconnect recovery: retain paused TCP framing, handle new handshakes and safely return to earlier connections while preserving exact game ownership.

[Release notes](docs/release-notes-1.1.56.md)

## What's New in 1.1.51

Reduced DPS detail overhead and idle overlay work. Overlays start on explicit use; background merchant service is preserved. Improved merchant stock refresh, added a separate PvP window and configurable merchant/cube fade. In-game merchant card annotations are disabled.

[Release notes](docs/release-notes-1.1.51.md)

## What's New in 1.1.50

Fixed damage attribution for owned objects across classes, AUTO solo skill details, hotkey rebinding and disabled shortcuts. Added Premium refresh feedback and relink guidance, merchant startup/status feedback and matching button styles. Fixed Light/Dark merchant categories in all five Global regions, including NAE.

[Full release notes and limitations](docs/release-notes-1.1.50.md)

## What's New in 1.1.49

- Smaller installer: 50x50 compressed merchant icons and a trimmed helper runtime.

- Added Cloud Merchant and hidden-cube overlays with toolbar buttons; cube distances now include map directions.
- Merchant skins, pets and rare pets have separate tabs, original icons, skin grade colors and soul progress out of 105. Alerts show short counts in the notification overlay.
- Premium users can enable background stock retrieval; free users read opened shop tabs and keep the received list until expiry.
- Fixed AUTO fight resets, missing dungeon participants and inflated damage during Tamon's healing phase; added verified 10v10 opponent rosters.
- Enabled typed checklist readings across all five Global regions with confirmed character/server ownership.
- Fixed boss respawn overlay visibility, faction-home alert ordering, Kaira's EU timing and the boss-selection shortcut; siege timers use received game data.
- Fixed detached-window localization and Premium feature selection closing too early. Added in-app support recording and ZIP export.
- Retained replay damage/scope corrections, cross-server gathering fixes and visible overlay unlock hints.

[Full release notes and known limitations](docs/release-notes-1.1.49.md) · [Combined notes for 1.1.47-1.1.49](docs/release-notes-1.1.47-1.1.49.md)

## What's New in 1.1.48

- Improved combat replays with compact party cards, expandable effects, a separate boss target card, boss HP/stagger tracks and attack areas.
- Added background opacity and click-through locks to boss respawns and dungeon group windows. Ctrl+M controls visible overlays together; Alt+click unlocks one window. Mini checklist and activity timers retain these controls; the full checklist uses its normal controls.
- Fixed weekly checklist completion with bonus entries, updated shop/morph data and client terms in ten languages, and moved full-checklist settings beside Close.
- Improved fight details, history participant icons and resource-map locations.
- Added an installer reminder to use Borderless Window or Window mode for visible overlays.

[Full release notes and limitations](docs/release-notes-1.1.48.md)

## What's New in 1.1.47

- Fixed dungeon party members missing from damage tables, including parties with two players of the same class. The correction applies to all classes.
- Restored opening party hits in AUTO boss fights and kept participant scope consistent across the meter, details and new history records.
- Made Alt+click unlocking reliable on the main HUD and mini-map, including releasing Alt before the mouse button.
- Includes all previous 1.1.46 fixes, including Combat Assist cooldown resets and saved buff selections.

[Full release notes and limitations](docs/release-notes-1.1.47.md)

## What's New in 1.1.46

- Fixed Combat Assist cooldown-group resets, including Poach, across client-catalogued skill variants.
- Fixed buff-tracker selections reverting after edits and removed speculative all-class choices while your class is unknown.
- Focus hiding is **off by default**; safer Alt+Tab, passive overlay restoration and click-through changes.
- World bosses show your own skill breakdown, with 1-50/all skill rows and 20 selectable columns; choices persist during combat updates.
- Faster history opening, paged skill rows and deferred graphs, with reliable loading/error handling.
- Separate combat replay window with original client maps for 19 dungeons/59 Map IDs.
- Corrected Noble Aura and other client skill icons, Double Critical labels, Kromede identity and verified group display behavior.
- Full ordinary damage from other players at world bosses, including party/raid members, remains unresolved.

[Full release notes and limitations](docs/release-notes-1.1.46.md)

## What's New in 1.1.45

- Mini-map zoom survives location changes; pin/unpin has its own configurable shortcut.
- Separate PvP display menu for personal Slim and visible-character count, with stable controls during combat updates.
- Fixed Combat Assist boss targeting after clearing the game selection; ally cooldown choices persist across fights and locations.
- Improved game-window following, transparent world-boss timers and current-location-first Alerts.
- Activity-specific Premium idle resets and stricter AUTO location, party and training-dummy filtering.

[Full release notes and limitations](docs/release-notes-1.1.45.md)

## What's New in 1.1.44

- Compact, collapsible PvP teams; full raids arranged as four groups in two columns.
- Fixed 1v1/5v5 arena opponents and improved HP/death updates without an unwanted separate team overlay.
- Dedicated World bosses history tab and improved history responsiveness.
- Protected player names from stale replacements and corrected shared effect damage attribution across classes.
- Fixed an empty compact-meter reset race and mini-map opening without relogging.
- Improved approximate position updates during flight.

[Full release notes and limitations](docs/release-notes-1.1.44.md)

## What's New in 1.1.43

- Reduced background work; Full/DPS-only profiles and Premium custom feature switches in a dropdown.
- Compact mini-map ALL/type controls, transparent numeric soul progress, resource subtype filters and a configurable show/hide hotkey.
- Free mini-map with all pets; Premium transparency and pet/resource choices, with saved preferences retained.
- Improved verified party/raid grouping and crowded-PvP filtering; existing combat mode choices preserved.
- Customizable checklist activities, footer sizing and compact world-boss respawn rows.
- Separate update dialog and corrected restart after silent updates.

[Full release notes and limitations](docs/release-notes-1.1.43.md)

## What's New in 1.1.42

- Movable, configurable tool dock; detached windows and compact checklist/activity overlays.
- AUTO combat selection, verified PvP team statistics and separate training-dummy history.
- Player-centred pet mini-map, automatic soul farming trackers, cube/resource layers and cumulative souls/105.
- Improved CP/GS identities, compact gathering-room slots/dungeon labels, wipe separation, map updates and capture recovery.
- Explicitly approximate Global rDPS from observed buffs/shared target debuffs; full fight history retained.
- Fixed transparent-dock captions, locked fading, clipped update prompts and footer readability.

[Full release notes and limitations](docs/release-notes-1.1.42.md)

## What's New in 1.1.41

- Character checklist with character tabs, daily/weekly routines and detailed activity counters.
- Pet farming map for pets below level 3, with collection progress and a player-position marker.
- Separate shop and Substance Morph purchase limits; fixed character ownership, reset status and partial Command totals.
- Improved VLAN capture, reused NPC identity handling and nickname resizing.
- The installer checks for Npcap and links to its official download if it is missing.

[Full release notes](docs/release-notes-1.1.41.md)

## What's New in 1.1.40

- Update the meter in-app with one click; verified releases install automatically.

- Settings are organized into eight sections while keeping the familiar dark gray and green appearance.
- Combat Assist can show boss casts, cooldowns, or both.
- The locked meter always shows Alt+click and the current hotkey to unlock it; Alt+click now works reliably.
- Improved same-class party tracking, personal buff ownership, shared Insignia stacks, and mixed-effect skill choices.

## What's New in 1.1.39

- Optional automatic DPS reset with a configurable idle timeout, disabled by default.
- Installed 64-bit SAPI 5 voices and working native voice previews.
- Screenshot copying on the header button with clipboard confirmation; text results stay on Ctrl+Z or your chosen hotkey.
- Fixed cancelled idle resets, disappearing placement overlays and drifting saved positions.
- Fixed invalid Focused Block charges and improved long-session cooldown cleanup.
- Improved Npcap ping compatibility and simplified the world-boss timer button.

## What's New in 1.1.38

- Restored normal clicks and dragging for unlocked meter, Combat Assist and notification panels, without Alt.
- Click-through now follows the explicit position lock.
- Fixed placement panels disappearing when the meter settings had focus.
- Unlocked empty panels show named frames for placement; game bounds and minimized hiding remain enforced.
- Known limitation: Global ping may remain unavailable with unsupported Npcap clock modes.

## What's New in 1.1.37

- OBS Browser source with total damage and the selected DPS/rDPS/HPS display.
- Copy team results as text with configurable Ctrl+Z and DPS/rDPS/HPS/total damage formats.
- Optional CoGM fight uploads, disabled by default; compact PvP target Gear Score panel.
- Fixed final boss totals, Insignia stacks, latency and character-switch attribution.
- Fixed Combat Assist visibility, click-through and unavailable Premium selections.
- Improved character-bound energy and boss timers; community schedules require the server update.

## What's New in 1.1.36

- Fixed Global ping readings, including connections through VPN and accelerator proxies.
- Reduced capture overhead and improved reconnection handling.
- Fixed stale world-boss respawn timers.
- Added packet-loss diagnostics to help investigate missing or delayed damage.

## What's New in 1.1.34

### Fixes

- **Empty meter on Global (EU)** — packet capture could be working while the meter failed to detect the game. Game detection now identifies `AION2.exe` directly, without relying on its window title. Explorer folders or browser tabs with an `AION2` title can no longer be mistaken for the game.
- **Better connection diagnostics** — Debug logging now records the game process, connections, selected port, and per-adapter capture status and packet counters every 15 seconds, even when no packets reach the parser.

## What's New in 1.1.33

Control update for Global (EU) servers. Nothing changes for Taiwan.

### Fixes

- **Ping on Global** — the panel showed no ping on Global servers. The server's ping packet there carries its own uptime counter instead of the client's clock, and the client's packets are encrypted, so the old method had nothing to measure. Ping is now the round trip between your packets and the server's acknowledgement (the smallest of the last 10 seconds), and is used only while the server's own ping packet gives nothing. It is also saved into each fight's ping history again.
- **Crash on a short summon packet** — a creature-spawn packet shorter than its own header could stop the packet parser (index out of bounds). It is now skipped safely.
- The raw packet dump (Settings, debug) now records your outgoing packets too, not only the server's.

## What's New in 1.1.32

### Fixes

- **PvP: enemy hits on you before your first swing were lost** — your combat body was linked to your identity only once it dealt damage, so everything an opponent landed on you until then was journaled as nobody's. Being hit now links it too.
- **PvP mode listed the whole battlefield** — every named player anyone hit counted as a target, so an Abyss brawl filled the list with the enemy team and a crowd of nameless spirits and auras. The list is now you and your party; opponents stay in the PvP panel.
- **Your own skills shown as the target's cooldowns** — a boss aiming at you made you your own "target". NPC aims are ignored and your own ids are never the target.
- **Effects named after the wrong thing** — a debuff was named and iconed after the skill that applies it ("Basic Attack" for Insignia). Effects now carry their own name and icon from their full effect id; 244 missing effect icons added.
- **Localization** — 53 settings strings had no entry at all and showed English in every language, including Russian; the other eight languages were missing every string added since September. All ten languages are complete. Boss, skill, effect, class and world-event names come from the client's own localization for every language — Russian, German, Japanese, Spanish, French and Portuguese used to fall back to English.
- **Premium** — the status check failed silently and the meter asked to buy Premium it could not see; the status ticket is now verified against the real key and a failed check says so instead of "not active".
- Boss skills in Settings show the game's name on every row and the boss's name as the group header; any boss move can be renamed, always.

### New

- **Ally cooldowns panel (Premium)** — pick a class in Settings and the panel follows that party member's cooldowns, whatever you have targeted; titled with their name.
- **Shared boss skill names** — send the names you gave boss moves to aion2t.com; approved names are shown to every player in their own language, and appear greyed in the box until you type your own.
- Premium tab and the boss panel in all ten languages.

## FAQ

**Q: Will I get banned?**  
A: The meter reads network packets passively — no game files modified, nothing injected. Use at your own discretion.

**Q: The overlay shows no data.**  
A: Make sure **Npcap is installed** (the meter prompts you to download it if it's missing) — then check that Aion 2 is running on the same PC and you are in active combat.

**Q: DPS values look wrong after switching parties.**  
A: Press `Ctrl+R` to reset.

**Q: Windows SmartScreen blocks the installer.**  
A: Click **More info → Run anyway**. No paid code-signing certificate yet.

---

<a name="ru"></a>
<details>
<summary>🇷🇺 Русский</summary>

## aion2t.com DPS Meter

Лёгкий прозрачный оверлей, который читает сетевые пакеты Aion 2 и показывает **урон в реальном времени** для каждого участника пати — без модификации игровых файлов и без инъекций кода.

**[⬇ Скачать v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

[SHA-256](docs/aion2t-dps-setup-1.2.3-x64.exe.sha256)

### Возможности

- **Урон в реальном времени** — обновление каждые 500 мс для всех членов пати
- **Разбивка по скиллам** — нажми на игрока и увидишь статистику каждого скилла: иконки, количество ударов, процент критов и многое другое
- **Тайм-лайн баффов** — какие баффы были активны и как они влияли на урон в течение боя
- **История боёв** — просматривай прошлые бои, фильтруй по боссу или классу
- **Выбор пати** — переключение между несколькими группами/инстансами на лету
- **Отслеживание боссов** — имя текущего босса и суммарный урон по нему
- **Авто-определение своего персонажа** — твой персонаж подсвечивается автоматически
- **Прозрачный оверлей поверх всего** — всегда виден поверх игры, изменяемый размер
- **Горячая клавиша сброса** — `Ctrl+R` сбрасывает все данные ДПС
- **10 языков интерфейса**
- **Авто-обновление** — приложение уведомляет о новых версиях

### Установка

1. **Установи Npcap (обязательно)** — скачай с [npcap.com/#download](https://npcap.com/#download). В установщике Npcap: ✅ отметь **«Install Npcap in WinPcap API-compatible Mode»** (без неё метр не найдёт `wpcap.dll` и покажет «Npcap is required for packet capture»), ⬜ а **«Restrict Npcap driver's access to Administrators only»** оставь **выключенной** — иначе метр, запущенный обычным пользователем, не сможет открыть адаптер и список будет пустым (если уже включена — запускай метр от Администратора). Сам установщик Npcap поднимает UAC автоматически, отдельно запускать «от админа» не нужно
2. Скачай установщик метра по ссылке выше и запусти его — если появится SmartScreen, нажми **Подробнее → Выполнить в любом случае**
3. Запусти **aion2t.com DPS** через меню Пуск или ярлык на рабочем столе
4. Запусти Aion 2 и войди в подземелье — оверлей заполнится автоматически

| | |
|---|---|
| ОС | Windows 10 / 11 (x64) |
| Захват пакетов | **Npcap** в режиме WinPcap API-compatible — [npcap.com](https://npcap.com/#download) |
| Сеть | На том же ПК, что и клиент Aion 2 |
| Права | Обычный пользователь для запуска; админ — только для установки Npcap |

</details>

---

<a name="de"></a>
<details>
<summary>🇩🇪 Deutsch</summary>

## aion2t.com DPS Meter

Ein leichtes transparentes Overlay, das Aion-2-Netzwerkpakete liest und den **Schaden in Echtzeit** für alle Gruppenmitglieder anzeigt — ohne Spielmodifikation, ohne Code-Injection.

**[⬇ Download v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

### Funktionen

- **Echtzeit-DPS** — Aktualisierung alle 500 ms für alle Gruppenmitglieder
- **Skill-Aufschlüsselung** — Klicke auf einen Spieler, um Statistiken pro Skill zu sehen: Icons, Trefferanzahl, Krit-Rate und mehr
- **Buff-Timeline** — Welche Buffs wann aktiv waren und wie sie den Schaden beeinflussten
- **Kampfverlauf** — Vergangene Kämpfe durchsuchen, nach Boss oder Klasse filtern
- **Gruppen-Auswahl** — Zwischen mehreren Gruppen/Instanzen wechseln
- **Boss-Tracking** — Aktueller Bossname und Gesamtschaden
- **Automatische Spieler-Erkennung** — Dein Charakter wird automatisch hervorgehoben
- **Transparentes Always-on-Top-Overlay** — Immer über dem Spiel sichtbar, frei skalierbar
- **Hotkey-Reset** — `Ctrl+R` setzt alle DPS-Daten zurück
- **10 Sprachen**, Auto-Update

### Installation

1. **Npcap installieren (erforderlich)** — von [npcap.com/#download](https://npcap.com/#download) herunterladen und im Installer **„Install Npcap in WinPcap API-compatible Mode"** anhaken. Sonst findet das Tool `wpcap.dll` nicht und meldet „Npcap is required for packet capture"
2. Meter-Installer herunterladen und ausführen — bei SmartScreen-Warnung: **Weitere Informationen → Trotzdem ausführen**
3. **aion2t.com DPS** über das Startmenü starten
4. Aion 2 starten und einen Dungeon betreten — das Overlay füllt sich automatisch

</details>

---

<a name="fr"></a>
<details>
<summary>🇫🇷 Français</summary>

## aion2t.com DPS Meter

Un overlay transparent léger qui lit les paquets réseau d'Aion 2 et affiche les **DPS en temps réel** pour chaque membre du groupe — sans modifier les fichiers du jeu, sans injection de code.

**[⬇ Télécharger v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

> ⚠️ **Prérequis : installez [Npcap](https://npcap.com/#download)** en cochant « Install Npcap in WinPcap API-compatible Mode » — sinon le meter ne peut pas capturer les paquets.

### Fonctionnalités

- **DPS en temps réel** — mise à jour toutes les 500 ms pour tous les membres du groupe
- **Détail par compétence** — cliquez sur un joueur pour voir les statistiques de chaque compétence : icônes, nombre de coups, taux de critique, etc.
- **Chronologie des buffs** — quels buffs étaient actifs et leur impact sur les DPS
- **Historique des combats** — parcourez les combats passés, filtrez par boss ou classe
- **Sélecteur de groupe** — basculer entre plusieurs groupes/instances à la volée
- **Suivi du boss** — nom du boss actuel et dégâts totaux infligés
- **Détection automatique du personnage** — votre personnage est mis en évidence automatiquement
- **Overlay transparent Always-on-Top** — toujours visible au-dessus du jeu, redimensionnable
- **Raccourci reset** — `Ctrl+R` remet à zéro les données DPS
- **10 langues**, mise à jour automatique

</details>

---

<a name="es"></a>
<details>
<summary>🇪🇸 Español</summary>

## aion2t.com DPS Meter

Un overlay transparente ligero que lee los paquetes de red de Aion 2 y muestra el **DPS en tiempo real** para cada miembro del grupo — sin modificar archivos del juego, sin inyección de código.

**[⬇ Descargar v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

> ⚠️ **Requisito: instala [Npcap](https://npcap.com/#download)** marcando «Install Npcap in WinPcap API-compatible Mode» — sin él el meter no puede capturar paquetes.

### Características

- **DPS en tiempo real** — actualización cada 500 ms para todos los miembros del grupo
- **Desglose por habilidades** — haz clic en un jugador para ver estadísticas por habilidad: iconos, golpes, tasa de crítico y más
- **Línea de tiempo de buffs** — qué buffs estaban activos y cómo afectaron al DPS
- **Historial de combates** — consulta combates anteriores, filtra por jefe o clase
- **Selector de grupo** — cambia entre varios grupos/instancias al vuelo
- **Seguimiento de jefes** — nombre del jefe actual y daño total infligido
- **Detección automática del jugador** — tu personaje se resalta automáticamente
- **Overlay transparente siempre visible** — siempre encima del juego, redimensionable
- **Atajo de reinicio** — `Ctrl+R` borra todos los datos de DPS
- **10 idiomas**, actualización automática

</details>

---

<a name="pt"></a>
<details>
<summary>🇧🇷 Português</summary>

## aion2t.com DPS Meter

Um overlay transparente leve que lê os pacotes de rede do Aion 2 e exibe o **DPS em tempo real** para cada membro do grupo — sem modificar arquivos do jogo, sem injeção de código.

**[⬇ Baixar v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

> ⚠️ **Pré-requisito: instale o [Npcap](https://npcap.com/#download)** marcando "Install Npcap in WinPcap API-compatible Mode" — sem ele o meter não captura pacotes.

### Funcionalidades

- **DPS em tempo real** — atualização a cada 500 ms para todos os membros do grupo
- **Detalhamento por habilidade** — clique em um jogador para ver estatísticas por habilidade: ícones, acertos, taxa de crítico e mais
- **Linha do tempo de buffs** — quais buffs estavam ativos e como afetaram o DPS
- **Histórico de combates** — veja combates anteriores, filtre por chefe ou classe
- **Seletor de grupo** — alterne entre vários grupos/instâncias
- **Rastreamento de chefe** — nome do chefe atual e dano total causado
- **Detecção automática do jogador** — seu personagem é destacado automaticamente
- **Overlay transparente sempre visível** — sempre sobre o jogo, redimensionável
- **Atalho de reset** — `Ctrl+R` limpa todos os dados de DPS
- **10 idiomas**, atualização automática

</details>

---

<a name="ja"></a>
<details>
<summary>🇯🇵 日本語</summary>

## aion2t.com DPS Meter

Aion 2のネットワークパケットを読み取り、パーティ全員の**リアルタイムDPS**を表示する軽量透明オーバーレイ — ゲームファイルの変更なし、コードインジェクションなし。

**[⬇ ダウンロード v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

> ⚠️ **前提条件：[Npcap](https://npcap.com/#download) をインストール**してください（インストール時に「Install Npcap in WinPcap API-compatible Mode」にチェック）。これがないとパケットを取得できません。

### 機能

- **リアルタイムDPS** — 全メンバーのダメージを500msごとに更新
- **スキル別内訳** — プレイヤーをクリックしてスキルごとの統計を確認：アイコン、ヒット数、クリット率など
- **バフタイムライン** — どのバフが有効で、DPSにどう影響したかを確認
- **戦闘履歴** — 過去の戦闘を閲覧、ボスやクラスでフィルタリング
- **パーティ選択** — 複数のパーティ/インスタンスを切り替え
- **ボストラッキング** — 現在のボス名と合計ダメージを表示
- **自キャラ自動検出** — 自分のキャラクターが自動でハイライト
- **透明常時最前面オーバーレイ** — ゲームの上に常時表示、サイズ変更可能
- **ホットキーリセット** — `Ctrl+R`でDPSデータをリセット
- **10言語対応**、自動アップデート

</details>

---

<a name="ko"></a>
<details>
<summary>🇰🇷 한국어</summary>

## aion2t.com DPS Meter

Aion 2의 네트워크 패킷을 읽어 파티 전원의 **실시간 DPS**를 표시하는 가벼운 투명 오버레이 — 게임 파일 수정 없음, 코드 주입 없음.

**[⬇ 다운로드 v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

> ⚠️ **필수: [Npcap](https://npcap.com/#download) 설치** — 설치 시 "Install Npcap in WinPcap API-compatible Mode"에 체크하세요. 없으면 패킷을 캡처할 수 없습니다.

### 기능

- **실시간 DPS** — 전체 파티원의 피해량을 500ms마다 업데이트
- **스킬별 분석** — 플레이어 클릭 시 스킬별 통계 확인: 아이콘, 히트 수, 치명타율 등
- **버프 타임라인** — 어떤 버프가 활성화되었고 DPS에 어떤 영향을 미쳤는지 확인
- **전투 기록** — 과거 전투 열람, 보스 또는 직업으로 필터링
- **파티 선택** — 여러 파티/인스턴스 간 전환
- **보스 추적** — 현재 보스 이름과 총 피해량 표시
- **내 캐릭터 자동 감지** — 내 캐릭터가 자동으로 강조 표시됨
- **투명 항상 위 오버레이** — 게임 위에 항상 표시, 크기 조절 가능
- **핫키 초기화** — `Ctrl+R`로 DPS 데이터 초기화
- **10개 언어 지원**, 자동 업데이트

</details>

---

<a name="zh-hans"></a>
<details>
<summary>🇨🇳 简体中文</summary>

## aion2t.com DPS Meter

一款轻量级透明覆盖工具，通过读取 Aion 2 网络数据包，实时显示队伍中每位成员的**DPS** — 不修改游戏文件，不注入代码。

**[⬇ 下载 v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

> ⚠️ **前置要求：安装 [Npcap](https://npcap.com/#download)**，安装时勾选 “Install Npcap in WinPcap API-compatible Mode”，否则无法捕获数据包。

### 功能

- **实时 DPS** — 每 500ms 更新全队伤害数据
- **技能详情** — 点击玩家查看每个技能的统计：图标、命中次数、暴击率等
- **增益时间轴** — 查看哪些增益处于激活状态以及对 DPS 的影响
- **战斗历史** — 浏览过去的战斗记录，按 Boss 或职业筛选
- **队伍选择** — 快速切换多个队伍/副本
- **Boss 追踪** — 显示当前 Boss 名称和累计伤害
- **自动识别本地玩家** — 自动高亮显示自己的角色
- **透明置顶覆盖层** — 始终显示在游戏上方，可自由调整大小
- **快捷键重置** — `Ctrl+R` 清除所有 DPS 数据
- **10 种语言**，自动更新

</details>

---

<a name="zh-hant"></a>
<details>
<summary>🇹🇼 繁體中文</summary>

## aion2t.com DPS Meter

一款輕量級透明覆蓋工具，透過讀取 Aion 2 網路封包，即時顯示隊伍中每位成員的**DPS** — 不修改遊戲檔案，不注入程式碼。

**[⬇ 下載 v1.2.3](https://raw.githubusercontent.com/Grachy/aion2t-dps-meter/master/docs/aion2t-dps-setup-1.2.3-x64.exe)**

> ⚠️ **前置需求：安裝 [Npcap](https://npcap.com/#download)**，安裝時勾選「Install Npcap in WinPcap API-compatible Mode」，否則無法擷取封包。

### 功能

- **即時 DPS** — 每 500ms 更新全隊傷害數據
- **技能詳情** — 點擊玩家查看每個技能的統計：圖示、命中次數、暴擊率等
- **增益時間軸** — 查看哪些增益處於激活狀態以及對 DPS 的影響
- **戰鬥歷史** — 瀏覽過去的戰鬥記錄，依 Boss 或職業篩選
- **隊伍選擇** — 快速切換多個隊伍/副本
- **Boss 追蹤** — 顯示當前 Boss 名稱和累計傷害
- **自動辨識本地玩家** — 自動高亮顯示自己的角色
- **透明置頂覆蓋層** — 始終顯示在遊戲上方，可自由調整大小
- **快捷鍵重置** — `Ctrl+R` 清除所有 DPS 資料
- **10 種語言**，自動更新

</details>

---

<div align="center">
  <sub>Made with ❤️ by <a href="https://aion2t.com/dps-meter">aion2t.com/dps-meter</a></sub>
</div>
