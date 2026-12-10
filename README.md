# Diablo Resurrected · Alpha II

> **Early playtest.** Alpha II is an active playtest build. You may encounter bugs, performance issues, or hardware compatibility problems. If something goes wrong, please [report what happened](#report-a-bug).

An unofficial fan project for the original **Diablo** and **Hellfire**. Return to Tristram, customize your hero across all six classes, descend into the original sixteen dungeon floors and the **Hellfire Hive**, and press **G** mid-fight to switch seamlessly between classic graphics and the new 3D world.

[![Act I character selection screen with campfire, watchtower, stormy valley, and hero roster](screenshots/character-select.jpg)](screenshots/character-select.jpg)

## Join the Windows playtest

**[Download Alpha II for Windows](https://github.com/WordhordHearth/Diablo-Resurrected/releases/download/v0.2.0-alpha.3/Diablo-Resurrected-Setup.zip)** · 469 MiB. [Release notes](https://github.com/WordhordHearth/Diablo-Resurrected/releases/tag/v0.2.0-alpha.3) | [Join the Discord](https://discord.gg/EDPBuQXEks)

> **Already have Alpha I or an earlier Alpha II installed?** Open your existing `DiabloLauncher.exe` and choose **Update** to upgrade directly to `0.2.0-alpha.3` (your saves carry over automatically, and updates from `0.2.0-alpha.2` reuse converted game assets automatically).

## What's new in Alpha II

- **Full 6-Class Character Creation:** Customize Warrior, Rogue, Sorcerer, Monk, Bard, and Barbarian with **10 hairstyles per class**, **9 male beards**, **5 3D eyebrow styles**, selectable faces, skin tones, eye colors, makeup, jewelry, lore markings, cloth dye colors, and upgraded hair and skin shaders.
- **Rebuilt Act I Character Selection:** A new 3D Act I character selection screen with stormy clouds, valley mist, unified class heights, **Resurrected / SSF / Hardcore / Ironman** mode badges, and an in-place character delete confirmation.
- **Dynamic Weather in Tristram:** Tristram shifts naturally through clear night skies, drifting ground mist, rain, and thunderstorms — with wet roofs, roof-eave runoff, puddles, mud bootprints, thunder and lightning, and your hero carrying a burning pitch torch or storm lantern through bad weather.
- **Hellfire Hive, 3D Runestones & Volumetric Dungeon Fire:** Full 3D visuals for the Hellfire Hive dungeon, redesigned Hellfire entrances in Tristram, native 3D Hellfire runestones, and volumetric fluid fire on Cathedral Burning Crosses and Catacombs torches/braziers. *(Crypt dungeon visuals are included as early work-in-progress placeholders and will receive a full art pass in a later update.)*
- **Broader Compatibility, Performance & Polish:** Full **Battle.net and Steam** Diablo II: Resurrected support, non-AVX2 CPU and AMD Radeon Vulkan fixes, non-destructive Verify & Repair, major 4K town and dungeon frame-rate improvements, a 3D opening-gate loading screen, rebuilt Settings menu, live **UI Scale (75%–150%)**, **5× world zoom**, town running, and controller support.

### Character selection & customization

| Rebuilt Act I character select | Full 6-class character creation |
|:---:|:---:|
| [![Act I 3D character selection screen](screenshots/character-select.jpg)](screenshots/character-select.jpg) | [![Character creation screen inside the tavern](screenshots/character-creation.jpg)](screenshots/character-creation.jpg) |

### Dynamic weather in Tristram

| Night storm & hooded lantern (5× zoom) | Drifting ground mist & pitch torch |
|:---:|:---:|
| [![Tristram during a heavy night storm outside Griswold's forge with rain, puddles, roof-eave runoff, and hooded lantern](screenshots/tristram-storm.jpg)](screenshots/tristram-storm.jpg) | [![Tristram in drifting ground mist with burning pitch torch](screenshots/tristram-mist.jpg)](screenshots/tristram-mist.jpg) |

### Into the Hellfire Hive

[![Exploring the Hellfire Hive in full 3D](screenshots/hive-dungeon.jpg)](screenshots/hive-dungeon.jpg)

---

## Installation

**Update Diablo II: Resurrected before Setup.** Modern graphics require an up-to-date **Battle.net** or **Steam** installation of Diablo II: Resurrected. In Battle.net, select **Diablo II: Resurrected**, open the gear beside **Play**, and choose **Check for Updates** (or verify updates in Steam).

1. Have the original **Diablo** installed. For modern graphics, also install **Diablo II: Resurrected** (Battle.net or Steam). **Hellfire** is optional. Modern graphics require a Vulkan-capable GPU.
2. Extract the ZIP to a folder of your choice (such as `C:\Games\Diablo`), open **DiabloLauncher.exe**, and choose **Setup**.
3. Select your Diablo folder containing `DIABDAT.MPQ`, your Hellfire folder if you own the expansion, and your Diablo II: Resurrected folder (`C:\Program Files (x86)\Diablo II Resurrected` or your Steam library folder) for modern graphics. Allow about 30 minutes for the first conversion. Slower PCs may take longer.
4. When the launcher says **Ready to Play**, choose **Play**. The game installs inside the launcher's **Game** subfolder.

### Choose your game folders

Open **Setup** and use **Browse** beside each game you own. Your drive letter and library folders can differ from the examples below.

| Setup field | Example on Windows | How to recognize the folder |
|---|---|---|
| Diablo | `D:\Games\Classic\Diablo` | Open the folder containing **DIABDAT.MPQ**. In GOG Galaxy, select Diablo and use **Manage installation → Show folder**. |
| Hellfire (optional) | `D:\Games\Classic\Diablo\hellfire` | Open the folder containing **hellfire.mpq**, **hfmonk.mpq**, **hfmusic.mpq**, and **hfvoice.mpq**. Leave this field blank to play without Hellfire. |
| Diablo II: Resurrected (modern graphics) | `D:\Games\Diablo II Resurrected` | Supports **Battle.net** (`Play → Gear → Show in Explorer`) and **Steam** (`Manage → Browse local files`). Select the game root folder containing **D2R.exe**, **.build.info**, and **Data**. |

[![Launcher Setup with valid Diablo, Hellfire, and Diablo II: Resurrected folder selections](screenshots/launcher-folders.png)](screenshots/launcher-folders.png)

### Ready to play

The launcher creates its own **Game** subfolder automatically. When installation finishes, the home screen shows **Ready To Play**. Choose **Play** to enter the game.

[![Ready to Play with Play, Verify, Update and Setup in the center, and Discord, News and Report a Bug at the lower right](screenshots/launcher-play.png)](screenshots/launcher-play.png)

## Quality of life

Alpha II includes dozens of quality-of-life improvements, with more planned:
- **Shop & trade smoothly:** Browse Griswold's Diablo II–style grid, compare items with what you're wearing, move and equip gear while trading or browsing your stash, and sell any sellable item at any merchant.
- **Organize your loot:** Store gear across **100 stash pages** and Ctrl-click to move items between your stash and inventory.
- **Stay ready for combat:** Swap between two equipped weapon sets, carry eight potions in a two-row belt, run in town, and set automatic gold pickup separately for town and dungeon.
- **Clearer character & spell tools:** Hover over attributes for base values, caps, and class-specific effects, and use the grouped quick-spell picker for learned spells, class skills, staff charges, and scrolls.
- **Customize your view & controls:** Zoom in up to **5×**, adjust live **UI Scale (75%–150%)** and **Resolution Scale (75%–100%)**, play with keyboard/mouse or a **controller**, press **G** to switch between classic and modern graphics mid-fight, and press **F4** to take a screenshot.

## Known limitations

- **Hardware support is still being tested.** Modern graphics require a Vulkan-capable GPU, and formal minimum hardware specs are still being established. If you report slowdowns, please include your GPU, resolution, and where they happened.
- **Crypt visuals are early placeholders.** While the Hellfire Hive now has full 3D visuals, the Hellfire Crypt currently uses rough placeholder art and will receive a full visual overhaul in a future update.
- **The Caves can hitch.** You may see brief pauses in lava-heavy areas, and the lava flow animation is queued for another visual pass.
- **Some equipment looks different when worn.** Certain items' inventory icons and equipped 3D models still differ and are queued for an item consistency pass.

## One dungeon, two views

The same spot on Cathedral floor 4, captured in both graphics modes.

| Classic | Modern |
|:---:|:---:|
| [![Cathedral floor 4 in classic graphics](screenshots/cathedral-classic.jpg)](screenshots/cathedral-classic.jpg) | [![The same spot on Cathedral floor 4 in modern graphics](screenshots/cathedral-modern.jpg)](screenshots/cathedral-modern.jpg) |

## Beneath Tristram

| Cathedral · Bard | Catacombs · Rogue |
|:---:|:---:|
| [![Bard exploring the Cathedral](screenshots/cathedral.jpg)](screenshots/cathedral.jpg) | [![Rogue exploring the Catacombs](screenshots/catacombs.jpg)](screenshots/catacombs.jpg) |

| Caves · Monk | Hell · Barbarian |
|:---:|:---:|
| [![Monk at a lava bank in the Caves](screenshots/caves.jpg)](screenshots/D1R_Caves_Basic.png) | [![Barbarian on the bone-lined floors of Hell](screenshots/hell.jpg)](screenshots/hell.jpg) |

| The Butcher's room | The Skeleton King's tomb |
|:---:|:---:|
| [![The Butcher waits with his cleaver inside his bloodstained room](screenshots/butcher.jpg)](screenshots/butcher.jpg) | [![The Skeleton King in his tomb](screenshots/leoric.jpg)](screenshots/leoric.jpg) |

## A Brief Starting Look

| Along the river | Trading at the forge |
|:---:|:---:|
| [![A Barbarian on the riverbank in Tristram](screenshots/barbarian-river.jpg)](screenshots/barbarian-river.jpg) | [![The Barbarian shopping at the forge](screenshots/barbarian-shop.jpg)](screenshots/barbarian-shop.jpg) |

| Into the Cathedral | First encounters |
|:---:|:---:|
| [![Exploring a torchlit Cathedral chamber](screenshots/barbarian-descent.jpg)](screenshots/barbarian-descent.jpg) | [![The Barbarian fighting beside a stone tomb](screenshots/barbarian-fight.jpg)](screenshots/barbarian-fight.jpg) |

## Between dungeon runs

Compare gear at Griswold's forge, preview a repair quote, and move loot between your inventory and a **100-page stash**. Swap between two weapon sets and carry eight potions in the expanded belt.

| Griswold's shop | Paged stash |
|:---:|:---:|
| [![Shop inventory at the blacksmith](screenshots/forge.jpg)](screenshots/forge.jpg) | [![The stash open beside the player inventory](screenshots/stash.jpg)](screenshots/stash.jpg) |

## Choose your rules

Create a Warrior, Rogue, or Sorcerer — or add Hellfire for the Monk, Bard, and Barbarian.

- **Solo Self-Found (SSF)** gives your hero a personal stash. You can still shop in town.
- **Hardcore** gives your hero one life. Fallen heroes remain as ghosts.
- **Ironman** combines Hardcore and SSF. Stock up before your first descent. Afterward you can walk back for quests and expansion access, but town services and your stash close.

| Choose Ironman | Fallen Hardcore hero |
|:---:|:---:|
| [![Choosing Ironman at character creation](screenshots/ironman.jpg)](screenshots/ironman.jpg) | [![A fallen Hardcore hero at the campfire](screenshots/fallen.jpg)](screenshots/fallen.jpg) |

## Report a bug

If Setup stops, choose **Open log** in the error window. The log is saved on your PC and includes local folder paths. Review it before sharing. Keep the **Game** folder so **Resume** can reuse completed steps.

Use the bug icon in the launcher or game to prepare a report. Review it, then share it in the [playtest Discord](https://discord.gg/EDPBuQXEks) or paste it into a **[new GitHub issue](https://github.com/WordhordHearth/Diablo-Resurrected/issues/new)**. Include your class, dungeon floor, graphics mode, and what you were doing when it happened. For visual problems, **F4** takes a screenshot.
