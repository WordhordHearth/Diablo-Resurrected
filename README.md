# Diablo Resurrected · Alpha III

> **Early playtest.** Alpha III (`0.3.0-alpha.2`) is an active playtest build. You may encounter bugs, performance issues, or hardware compatibility problems. If something goes wrong, please [report what happened](#report-a-bug).

An unofficial fan project for the original **Diablo** and **Hellfire**. Return to Tristram, customize your hero across all six classes, descend into the original sixteen dungeon floors, the **Hellfire Hive**, and seasonal dungeons, and press **G** mid-fight to switch seamlessly between classic graphics and the new 3D world.

[![Snowy Midwinter Tristram town square with illuminated rolling winter mist and frozen creek](screenshots/midwinter-tristram.jpg)](screenshots/midwinter-tristram.jpg)

## Join the Windows playtest

**[Download Alpha III for Windows (`0.3.0-alpha.2`)](https://github.com/WordhordHearth/Diablo-Resurrected/releases/download/v0.3.0-alpha.2/Diablo-Resurrected-Setup.zip)** · 806 MiB · [Release notes](https://github.com/WordhordHearth/Diablo-Resurrected/releases/tag/v0.3.0-alpha.2) | [All releases (newest builds)](https://github.com/WordhordHearth/Diablo-Resurrected/releases) | [Join the Discord](https://discord.gg/EDPBuQXEks)

> **Already have Alpha I, Alpha II, or `0.3.0-alpha.1` installed?** Open your existing `DiabloLauncher.exe` and choose **Update** to upgrade directly to the newest release (your saves and hotkeys carry over automatically, and updates from `0.3.0-alpha.1` reuse converted game assets with no re-import).

## What's new in Alpha III

- **Expanded Resurrected Mode & Combat:** New **Gloves, Boots, and Belt** slots (4–16 slot potion belt), **Wands, Spell Tomes, and Focusing Orbs**, **Weapon Arts**, out-of-combat dungeon running, **Necrotic Rot** (replacing permanent Black Death HP loss), and structured item tooltips.
- **Midwinter Event & House of Lost Things:** 3D snowy Christmas Tristram, **Father Nicholas**, *The Other Boot* quest, the frost-breach entrance on Catacombs Level 5, the **House of Lost Things** dungeon with **Krampus**, and **8 seasonal uniques**.
- **Barnaby's Barbershop, Battle Scars & Armor Dyes:** Re-customize your hero anytime in town, accumulate dynamic 3D battle scars, unlock the Caves Level 12 **Scar Hive** quest, earn achievements, and unlock **14 armor dyes**.
- **Hydraulic Water System:** Simulated Tristram creek with live wakes, ripples, 3D fish schools, winter ice, spatial audio, and interactive rippling dungeon pools and wells.
- **Real-Time Gore, Dismemberment & Visual Overhaul:** Physics-driven dismemberment and ragdolls, configurable GPU blood & splatter, overhauled spell/weapon VFX, dynamic gear wear, volumetric lighting, and ambient Tristram wildlife & farmstead.
- **Modern Controls, Performance & Launcher:** **Modern Controls (WASD + Mouse)**, **12-slot hotkeys** with weapon auto-swap, huge dungeon load and shadow FPS gains, ~70% smaller downloads, and hotkeys that persist across reinstalls.

### Midwinter Tristram & hydraulic creek

| Snowy Tristram & illuminated winter mist | Simulated Tristram creek & winter ice |
|:---:|:---:|
| [![Snowy Midwinter Tristram town square with rolling winter mist](screenshots/midwinter-tristram.jpg)](screenshots/midwinter-tristram.jpg) | [![Hero with torch beside the wooden bridge over the icy simulated Tristram creek](screenshots/hydraulic-creek.jpg)](screenshots/hydraulic-creek.jpg) |

### House of Lost Things (Midwinter dungeon)

| Catacombs Level 5 frost breach | Inside Krampus's lair |
|:---:|:---:|
| [![Frost-rimmed breach in Catacombs Level 5 leading to the House of Lost Things](screenshots/catacombs-frost-breach.jpg)](screenshots/catacombs-frost-breach.jpg) | [![Krampus's House of Lost Things with roaring brazier, cauldron, and hanging cages](screenshots/lost-things-lair.jpg)](screenshots/lost-things-lair.jpg) |

### Barnaby's Barbershop & in-town customization

| Barnaby's Barbershop in snowy Tristram (5× zoom) | Live 3D Barbershop customization |
|:---:|:---:|
| [![Barnaby's Barbershop doorway with striped barber pole, holiday wreath, and snow footprints](screenshots/barbershop-town.jpg)](screenshots/barbershop-town.jpg) | [![Live 3D Barbershop interior customization for face, hair, scars, and armor dyes](screenshots/barbershop-editor.jpg)](screenshots/barbershop-editor.jpg) |

### Real-time gore & modern controls

| Real-time dismemberment & GPU blood splatter | Modern 12-slot hotkeys & Weapon Arts |
|:---:|:---:|
| [![Real-time physics dismemberment and dynamic blood splatter in the Cathedral](screenshots/gore-dismemberment.jpg)](screenshots/gore-dismemberment.jpg) | [![Modern 12-slot hotkeys panel and Weapon Arts alongside the Spells and Skills book](screenshots/modern-hotkeys.jpg)](screenshots/modern-hotkeys.jpg) |

---

## Installation

**Update Diablo II: Resurrected before Setup.** Modern graphics require an up-to-date **Battle.net** or **Steam** installation of Diablo II: Resurrected. In Battle.net, select **Diablo II: Resurrected**, open the gear beside **Play**, and choose **Check for Updates** (or verify updates in Steam).

1. Have **Diablo**, **Hellfire**, and **Diablo II: Resurrected** (Battle.net or Steam) installed — all three are required by Setup. Modern graphics require a Vulkan-capable GPU.
2. Extract the ZIP to a folder of your choice (such as `C:\Games\Diablo`), open **DiabloLauncher.exe**, and choose **Setup**.
3. Select your **Diablo** folder (`DIABDAT.MPQ`), your **Hellfire** folder (`hellfire.mpq`), and your **Diablo II: Resurrected** folder (`C:\Program Files (x86)\Diablo II Resurrected` or your Steam library folder). Allow about 30 minutes for the first conversion. Slower PCs may take longer.
4. When the launcher says **Ready to Play**, choose **Play**. The game installs inside the launcher's **Game** subfolder, and your saves and hotkeys persist in `%LOCALAPPDATA%\Wordhord\Games\Diablo\`.

### Choose your game folders

Open **Setup** and use **Browse** beside each required game. Your drive letter and library folders can differ from the examples below.

| Setup field | Example on Windows | How to recognize the folder |
|---|---|---|
| Diablo (required) | `D:\Games\Classic\Diablo` | Open the folder containing **DIABDAT.MPQ**. In GOG Galaxy, select Diablo and use **Manage installation → Show folder**. |
| Hellfire (required) | `D:\Games\Classic\Diablo\hellfire` | Open the folder containing **hellfire.mpq**, **hfmonk.mpq**, **hfmusic.mpq**, and **hfvoice.mpq**. |
| Diablo II: Resurrected (required) | `D:\Games\Diablo II Resurrected` | Supports **Battle.net** (`Play → Gear → Show in Explorer`) and **Steam** (`Manage → Browse local files`). Select the game root folder containing **D2R.exe**, **.build.info**, and **Data**. |

[![Launcher Setup with valid Diablo, Hellfire, and Diablo II: Resurrected folder selections](screenshots/launcher-folders.png)](screenshots/launcher-folders.png)

### Ready to play

The launcher creates its own **Game** subfolder automatically. When installation finishes, the home screen shows **Ready To Play**. Choose **Play** to enter the game.

[![Ready to Play with Play, Verify, Update and Setup in the center, and Discord, News and Report a Bug at the lower right](screenshots/launcher-play.png)](screenshots/launcher-play.png)

## Quality of life

- **Modern & classic controls:** Play with **WASD + Mouse** and **12-slot hotkeys** (with weapon auto-swap), classic point-and-click, or a **controller**. Hotkeys and settings persist across reinstalls.
- **Shop & trade smoothly:** Browse Griswold's Diablo II–style grid, compare items with what you're wearing, move and equip gear while trading or browsing your stash, and sell any sellable item at any merchant.
- **Organize your loot:** Store gear across **100 stash pages** and Ctrl-click to move items between your stash and inventory.
- **Stay ready for combat:** Swap between two equipped weapon sets, carry up to **16 potions** in expanded Resurrected belts, run in town (and out of combat in dungeons in Resurrected Mode), and set automatic gold pickup separately for town and dungeon.
- **Clearer character & spell tools:** Structured tooltips with Weapon Art and unique passive sections, attribute cap hover breakdowns, and a grouped quick-spell picker for learned spells, class skills, staff charges, and scrolls.
- **Customize your view:** Zoom in up to **5×**, adjust live **UI Scale (75%–150%)** and **Resolution Scale (75%–100%)**, press **G** to switch between classic and modern graphics mid-fight, and press **F4** to take a screenshot.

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

## Character creation, dynamic weather & Hellfire Hive

| 3D Act I character select | Full 6-class character creation |
|:---:|:---:|
| [![Act I 3D character selection screen](screenshots/character-select.jpg)](screenshots/character-select.jpg) | [![Character creation screen inside the tavern](screenshots/character-creation.jpg)](screenshots/character-creation.jpg) |

| Night storm & hooded lantern (5× zoom) | Drifting ground mist & pitch torch |
|:---:|:---:|
| [![Tristram during a heavy night storm outside Griswold's forge with rain, puddles, roof-eave runoff, and hooded lantern](screenshots/tristram-storm.jpg)](screenshots/tristram-storm.jpg) | [![Tristram in drifting ground mist with burning pitch torch](screenshots/tristram-mist.jpg)](screenshots/tristram-mist.jpg) |

[![Exploring the Hellfire Hive in full 3D](screenshots/hive-dungeon.jpg)](screenshots/hive-dungeon.jpg)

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

## Between dungeon runs

Compare gear at Griswold's forge, preview a repair quote, and move loot between your inventory and a **100-page stash**.

| Griswold's shop | Paged stash |
|:---:|:---:|
| [![Shop inventory at the blacksmith](screenshots/forge.jpg)](screenshots/forge.jpg) | [![The stash open beside the player inventory](screenshots/stash.jpg)](screenshots/stash.jpg) |

## Choose your rules

Create a Warrior, Rogue, Sorcerer, Monk, Bard, or Barbarian — and toggle **Resurrected Mode**, **Solo Self-Found (SSF)**, **Hardcore**, or **Ironman**.

- **Solo Self-Found (SSF)** gives your hero a personal stash. You can still shop in town.
- **Hardcore** gives your hero one life. Fallen heroes remain as ghosts.
- **Ironman** combines Hardcore and SSF. Stock up before your first descent. Afterward you can walk back for quests and expansion access, but town services and your stash close.

| Choose Ironman | Fallen Hardcore hero |
|:---:|:---:|
| [![Choosing Ironman at character creation](screenshots/ironman.jpg)](screenshots/ironman.jpg) | [![A fallen Hardcore hero at the campfire](screenshots/fallen.jpg)](screenshots/fallen.jpg) |

<details>
<summary>Previous milestones (Alpha II &amp; Alpha I)</summary>

- **Alpha II (`v0.2.0-alpha.1` – `v0.2.0-alpha.3`):** Full 6-class character creation (hairstyles, beards, eyebrows, makeup, jewelry, lore markings, cloth dyes), rebuilt 3D Act I character selection, dynamic Tristram rain/storm/mist weather with torches & hooded lanterns, full 3D Hellfire Hive, volumetric dungeon fire, Battle.net + Steam D2R support, Verify & Repair, 5× zoom, UI Scale, and controller support.
- **Alpha I (`v0.1.0-alpha.*`):** Initial 3D Vulkan renderer, Tristram + 16 dungeon floors, Classic/Modern live toggle (`G`), Griswold grid shop, 100-page stash, weapon swap, and controller support.
- See the full version history on the [Releases page](https://github.com/WordhordHearth/Diablo-Resurrected/releases).

</details>

## Report a bug

If Setup stops, choose **Open log** in the error window. The log is saved on your PC and includes local folder paths — review it before sharing. Keep the **Game** folder so **Resume** can reuse completed steps.

For in-game or startup issues, runtime diagnostics are written to `%LOCALAPPDATA%\Wordhord\Games\Diablo\Logs\Runtime-Latest.log`. Use the bug icon in the launcher or game to prepare a report, then share it in the [playtest Discord](https://discord.gg/EDPBuQXEks) or open a **[new GitHub issue](https://github.com/WordhordHearth/Diablo-Resurrected/issues/new)**. Include your class, dungeon floor, graphics mode, GPU, and what you were doing when it happened. For visual problems, **F4** takes a screenshot.

## License

Copyright (c) 2026 Arakion LLC (Wordhord). See [LICENSE](LICENSE) for full terms and third-party open-source notices.