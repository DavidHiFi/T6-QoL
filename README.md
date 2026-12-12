> [!IMPORTANT]
> This mod is no longer maintained. I built Quality Of Life as a concept and research project and have moved on to other work. The releases stay up and still run on Plutonium, but no updates or fixes are planned.

<div align="center">

# Quality Of Life

**A major overhaul for Call of Duty: Black Ops II Zombies on Plutonium.**

<h6>
  <a href="#install">Install</a>
  ·
  <a href="#features">Features</a>
  ·
  <a href="https://discord.gg/PETWgTfS9x">Discord</a>
  ·
  <a href="https://github.com/DavidHiFi/T6-QoL/releases">Releases</a>
</h6>

<img src="https://raw.githubusercontent.com/DavidHiFi/.github/main/assets/mocha-bar.svg" width="100%" height="6" alt="">

<br><br>

<a href="https://github.com/DavidHiFi/T6-QoL/stargazers"><img src="https://img.shields.io/github/stars/DavidHiFi/T6-QoL?style=for-the-badge&label=stars&colorA=313244&colorB=b4befe&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNTYgMjU2Ij48cGF0aCBkPSJNMjM1LjI0LDg0LjM4bC0yOC4wNiwyMy42OCw4LjU2LDM1LjM5YTEzLjM0LDEzLjM0LDAsMCwxLTUuMDksMTMuOTEsMTMuNTQwLDEzLjU0MCwwLDAsMS0xNSwuNjlMMTY0LDEzOWwtMzEuNjUsMTkuMDZhMTMuNTEsMTMuNTEsMCwwLDEtMTUtLjY5LDEzLjMyLDEzLjMyMCwwLDAsMS01LjEtMTMuOTFsOC41Ni0zNS4zOUw5Mi43Niw4NC4zOGExMy4zOSwxMy4zOSwwLDAsMSw3LjY2LTIzLjU4bDM2Ljk0LTIuOTIwLDE0LjIxLTMzLjY2YTEzLjUxLDEzLjUxLDAsMCwxLDI0Ljg2LDBsMTQuMjEsMzMuNjYsMzYuOTQsMi45MmExMy4zOSwxMy4zOSwwLDAsMSw3LjY2LDIzLjU4Wk04OC4xMSwxMTEuODlhOCw4LDAsMCwwLTExLjMyLDBMMTguMzQsMTcwLjM0YTgsOCwwLDAsMCwxMS4zMiwxMS4zMmw1OC40NS01OC40NUE4LDgsMCwwLDAsODguMTEsMTExLjg5Wm0tLjUsNjEuMTlMMzQuMzQsMjI2LjM0YTgsOCwwLDAsMCwxMS4zMiwxMS4zMmw1My4yNi01My4yN2E4LDgsMCwwLDAtMTEuMzEtMTEuMzFabTczLTEtNTQuMjksNTQuMjhhOCw4LDAsMCwwLDExLjMyLDExLjMyMGw1NC4yOC01NC4yOGE4LDgsMCwwLDAtMTEuMzEtMTEuMzJaIiBzdHlsZT0iZmlsbDojQ0RENkY0OyIvPjwvc3ZnPg==" alt="GitHub stars"></a>
<a href="https://github.com/DavidHiFi/T6-QoL/releases/latest"><img src="https://img.shields.io/github/v/release/DavidHiFi/T6-QoL?style=for-the-badge&label=release&colorA=313244&colorB=a6e3a1&logo=github&logoColor=cdd6f4" alt="Latest release"></a>
<a href="https://github.com/DavidHiFi/T6-QoL/releases"><img src="https://img.shields.io/github/downloads/DavidHiFi/T6-QoL/total?style=for-the-badge&label=downloads&colorA=313244&colorB=89b4fa&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNTYgMjU2Ij48cGF0aCBkPSJNMjI0LDE0NHY2NGE4LDgsMCwwLDEtOCw4SDQwYTgsOCwwLDAsMS04LThWMTQ0YTgsOCwwLDAsMSwxNiwwdjU2SDIwOFYxNDRhOCw4LDAsMCwxLDE2LDBabS0xMDEuNjYsNS42NmE4LDgsMCwwLDAsMTEuMzIsMGw0MC00MGE4LDgsMCwwLDAtMTEuMzItMTEuMzJMMTM2LDEyNC42OVYzMmE4LDgsMCwwLDAtMTYsMHY5Mi42OUw5My42Niw5OC4zNGE4LDgsMCwwLDAtMTEuMzIsMTEuMzJaIiBzdHlsZT0iZmlsbDojQ0RENkY0OyIvPjwvc3ZnPg==" alt="Total downloads"></a>
<br>
<a href="https://discord.gg/PETWgTfS9x"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2FPETWgTfS9x%3Fwith_counts%3Dtrue&query=%24.approximate_presence_count&suffix=%20online&label=chat&style=for-the-badge&colorA=313244&color=cba6f7&logo=discord&logoColor=cdd6f4" alt="People online in the Discord server"></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-fab387?style=for-the-badge&colorA=313244&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI0NERDZGNCIgZD0iTTMgM2g4LjV2OC41SDN6TTEyLjUgM0gyMXY4LjVoLTguNXpNMyAxMi41aDguNVYyMUgzek0xMi41IDEyLjVIMjFWMjFoLTguNXoiLz48L3N2Zz4=" alt="Platform: Windows and Linux">
<a href="https://github.com/DavidHiFi/T6-QoL/releases/latest"><img src="https://img.shields.io/badge/scanned-VirusTotal-94e2d5?style=for-the-badge&colorA=313244&logo=virustotal&logoColor=cdd6f4" alt="Every release file is scanned on VirusTotal and listed with its SHA-256 checksum"></a>

<br><br>

<p>Adds almost every Campaign and Multiplayer weapon to the Mystery Box, four unreleased DLC5 wonder weapons, bonus Survival maps and an in-game Settings menu. One mod folder, plus an optional HD texture pack.</p>

<a href="https://github.com/DavidHiFi/T6-QoL/releases/latest"><img src="https://img.shields.io/badge/download-latest%20release-a6e3a1?style=for-the-badge&colorA=313244&logo=github&logoColor=cdd6f4" alt="Download the latest release" height="40"></a>
<a href="https://discord.gg/PETWgTfS9x"><img src="https://img.shields.io/badge/join%20the%20discord-Davey%20Jones'%20Locker-b4befe?style=for-the-badge&colorA=313244&logo=discord&logoColor=cdd6f4" alt="Join the Discord server" height="40"></a>

<br><br>

<img width="3840" height="2160" alt="Quality Of Life key art for Black Ops II Zombies" src="https://github.com/user-attachments/assets/32a1cfbd-7ece-4a91-9690-82691bed24b1" />

</div>

## Install

Install Plutonium and run it once so its folders exist, then close it.

1. Download [Blutac Launcher](https://github.com/DavidHiFi/Blutac-Launcher/releases/latest), or the release zip from this repo.
2. In Blutac, open **Game Configuration**, press **Install** on Quality of Life and on the HD texture pack.
3. Or with the release zip: unzip it, run `Windows Install.bat`, choose **INSTALL > The mod** and confirm.
4. Launch Plutonium T6 > **Zombies > Mods > Quality Of Life**.

No admin rights are needed. Both routes install the same mod, and the HD textures come with it.

<details>
<summary><b>What the release installer can also do</b></summary>

<br>

Use the arrow keys to move, Enter to choose and Q to quit. Besides the mod it can add texture and sound packs, controller icons, ReShade, backups, Start menu shortcuts and an uninstaller. The shortcuts point at the extracted folder, so do not move or delete it while you use them.

</details>

## Features

- Campaign, multiplayer and past-game guns in the Mystery Box.
- Four unreleased DLC5 wonder weapons, and the Blundergat on every map.
- Bonus Survival maps for TranZit, Die Rise, Mob of the Dead, Buried and Origins.
- A perk limit of 1 to 12, Wunderfizz everywhere, and solo Easter eggs.
- An in-game Settings menu for mechanics, rules, HUD and audio.
- Timers, a health bar, subtitles, hitmarkers and a Cold War round counter.
- Animated Dark Matter Pack-a-Punch camo, with each map's stock camo a switch away.
- Chat commands for weapons, perks, rounds and cheats, with host grants.

> [!NOTE]
> Still in beta: some of the newest features have not had a full play-through yet. Cloning the repo does not give you a playable mod either, since `mod.iwd` is a build output: use the release.

> [!WARNING]
> The pause menu has no FAST RESTART any more. On current Plutonium builds a scripted `fast_restart` crashes the game about two seconds in, inside the engine where no script can reach it. **RESTART GAME** reloads the map safely, and typing `fast_restart` in the console crashes too.

<details>
<summary><b>Weapons in the Mystery Box</b></summary>

<br>

* **Campaign and Multiplayer guns and equipment in the box:**
  * Storm PSR (every map except Mob of the Dead and Origins)
  * Dragunov, SPAS-12, SWAT-556, FAL OSW, Mk 48, QBB LSW, MP7, Vector K10, MSMC, Peacekeeper, Crossbow
  * XPR-50 (every map except Origins)
  * Titus-6, Tac-45

* **Blundergat on every map:**
  * Mob of the Dead's wonder weapon is in the Mystery Box on every map, one per match. It Pack-a-Punches into the **Sweeper**.

* **DLC5 wonder weapons:**
  * The Wave Gun, Thundergun, Wunderwaffe DG-2 and Winter's Howl are in the box. The Wave Gun is only on Mob of the Dead and Nuketown; the rest are on every map except Origins and Buried.

* **Black Ops 1 guns in the box:**
  * M60, Pack-a-Punching into **The Pig**
  * L96A1, Pack-a-Punching into the **L115 Isolator**
  * Browning HP, Pack-a-Punching into **Bap**
  * RPG-7, Pack-a-Punching into the **Rocket Propelled Grievance**
  * The L96A1 is on every map. The M60 and Browning HP took the stock RPD's and Five-seveN's slots on Origins in the 2026-10-07 gunswap round 2. The RPG-7 stays off Origins, which has one slot left and nothing to pay for it with.
  * Scavenger, Call of the Dead's explosive sniper: its bolt sticks, beeps and blows up three seconds later, and zombies it kills turn to mist. It Pack-a-Punches into the **Hyena Infra-dead**, with a bigger blast and an infrared scope. It appears on Buried, Maze and TranZit's survival maps.

* **Black Ops Cold War guns in the box:**
  * Blast-O-Matic, the Gallo SA12 mastercraft, Pack-a-Punching into the **H-NGM-N**. It appears on every map except Origins, which lacks enough weapon precache slots.

* **Black Ops III gun in the box:**
  * Bloodhound, the Shadows of Evil revolver, Pack-a-Punching into the **Meat Wagon**. It is also a starting pistol on every map, and on TranZit and Origins only that.

* **Black Ops 4 gun:**
  * MagmaGat, the Black Ops 4 Mob of the Dead remaster's wonder weapon, Pack-a-Punching into the **Magmus Operandi**. On Mob of the Dead you earn it through luckass's forge quest, ported with his permission. Hosts can skip the quest with `set mg_disable 1` on the console.

* **Old-school guns in the box:**
  * MM1 Grenade Launcher, Pack-a-Punching into the **Parasitic MIST**
  * Browning HP Dual Wield, Pack-a-Punching into the **Grand Puissances**

* **Smaller weapon changes:**
  * The Pack-a-Punched SPAS-12 loads all 24 shells at once, and the Python loads all six rounds at once.
  * Multiplayer proximity mines (Bouncing Betties) appear in the box on every map, sharing the equipment button with Claymores.
  * The Jet Gun uses a normal weapon slot and works with Mule Kick. It overheats but no longer breaks.
  * Die Rise's Sliquifier can be upgraded into Treyarch's unused **Sl1qu1f13r**.

</details>

<details>
<summary><b>Maps, power-ups and perks</b></summary>

<br>

* **Bonus Survival maps:**
  * **TranZit:** Diner, Power Station, Tunnel, Cornfield
  * **Die Rise:** Shopping Mall, Dragon Rooftop, Sweatshop
  * **Mob of the Dead:** Cell Block, Docks
  * **Buried:** Borough, Maze
  * **Origins:** The Crazy Place, Trenches, Excavation Site, Church

* **Barricades in Survival:** windows start boarded up, zombies tear the boards off, and the Carpenter power-up drops. Brutus never smashes barricades.

* **Der Wunderfizz Machine on all maps:** the random perk machine is available everywhere, not just Origins.

* **Perk limit:** set a cap of 1 to 12 in the pre-game lobby, or MAP MAX to carry every perk the map offers. The default is the stock 4.

* **Better Speed Cola:** a switch on the GAME 1 tab also lets Speed Cola board up windows and drink perk bottles faster.

* **TranZit fixes from Tranzit Enhanced:** turning on the power opens every turbine door (the Pack-a-Punch hatch still needs a Turbine in the lab once), the Pack-a-Punch door stays open after the Turbine goes, the Avogadro always drops a Max Ammo, and classic TranZit gets Town Survival's MP5 wall buy in the Juggernog room.

* **Solo Easter Eggs:** scales the main quests on TranZit, Die Rise, Buried and Mob of the Dead to the player count, and on Origins gives players five to eight the One Inch Punch. Off by default, and only in Classic mode.

* **Instant Pack-a-Punch:** like in Cold War Zombies, turned on or off in the settings menu.

* **Bonfire Sale:** Pack-a-Punch costs 1,000 points instead of 5,000 for thirty seconds. Part of the Custom Power-Ups option, and Survival only on Mob of the Dead and Buried.

</details>

<details>
<summary><b>Look, sound and the in-game menu</b></summary>

<br>

* **Animated Pack-a-Punch camo:** every Pack-a-Punched gun gets the Dark Matter camo on all six maps. Switch it off and each map uses its own stock camo.
* **Ray Gun skin:** Green Run, Die Rise and Nuketown use the newer Ray Gun model for the upgraded gun, the box preview, dropped weapons and other players.
* **Timers and counters:** game and round timers with configurable colours, plus a Cold War round counter.
* **Health bar:** green, then yellow after damage, then red near death, with a second bar for shield health.
* **Subtitles:** optional speaker names on every map in solo and co-op, covering characters, announcers, radios, quest dialogue and more. Easter egg songs show their title, and the sung ones show timed lyrics.
* **Black Ops 4 icons for players 5-8:** up to eight players when the server allows it, playing as Reznov, Mason, Woods and Menendez with their own portraits. Pick one with `.character 5` to `.character 8`.
* **Scoreboard crew emblems**, hitmarkers with selectable sounds, and a third-person switch.
* **In-game menu:** mechanics, gameplay rules, HUD and audio options are all toggleable in game, including a VOICE LINES switch. In co-op each player's visual and voice settings apply to that player only.
* **Pause menu:** INSTANT EXIT leaves straight to the lobby, and QUIT TO DESKTOP closes the game.
* **Knife lunge, mud and tap to interact:** switches on the GAME 3 tab, plus controller support under the Gamepad menu.
* **Cinematic colour grading:** a ReShade preset included with the mod.

</details>

<details>
<summary><b>In-game chat commands</b></summary>

<br>

Use a `.`, `!` or `/` prefix, or bind them to keys. Type `.help` in game for the current list.

The host's CHEATS switch in the lobby or GAME 3 picks the mode, using server `sv_cheats`. With it disabled, cheat commands need a named host grant, even for the host. With it enabled, everyone can use self cheats like `.give`, `.pack`, perks, ammo and movement speed on themselves. Match cheats such as `.god`, `.fly`, round changes and boss spawns stay host-only either way.

The host can run `.grant <player> <command>`, `.ungrant <player> <command>` and `.grants` in both modes. For example, `.grant dave give` permits Dave's `.give`, `.gun` and `.giveweapon`. Grants expire when that player disconnects.

```text
.help                     Show / hide the in-game command list
.give <weapon> [pap]      Give any weapon ('.give list' shows what's available)
.round <n> / .endround    Set or skip the current round
.god / .ghost / .fly      Invincibility, noclip, flight
.infammo / .bclip         Infinite reserves, or a magazine that never empties
.infsprint                Sprint without tiring
.pack / .unpack           Pack-a-Punch or unpack the held weapon
.giveperks / .removeperks Grant or remove perks
.pay <player> <amount>    Send points to another player
.character <1-8>          Pick your own character (each player, not the host's choice)
.shield / .staff <elem>   Spawn a shield or an Origins elemental staff
```

</details>

<details>
<summary><b>Standalone downloads and installing by hand</b></summary>

<br>

Neither download needs the mod installed. The mod already puts the HD textures in place, so you only need these for the art on its own.

| Download | Size | What it is |
|---|---|---|
| [**HD Texture Pack**](https://github.com/DavidHiFi/T6-QoL/releases/latest/download/HD.Texture.Pack.zip) | 514 MB | The same higher-resolution textures the mod carries. Unzip and drop the `images` folder into `%LOCALAPPDATA%\Plutonium\storage\t6\`. |
| [**Controller Icons**](https://github.com/DavidHiFi/T6-QoL/releases/latest/download/Controller.Icons.Pack.zip) | 184 KB | PlayStation 5, Switch and Xbox One prompts. Pick a folder and copy the `.iwi` files into `%LOCALAPPDATA%\Plutonium\storage\t6\images\`. |

On Linux (Wine, Proton, Lutris, Bottles) there is no automated installer, so install by hand:

1. Download the release zip and open the **Mod Files** folder inside it.
2. Drag the **zm_qol** folder into `%LOCALAPPDATA%\Plutonium\storage\t6\mods\` (the same path inside your Plutonium prefix on Linux). It holds `mod.ff`, `mod.iwd`, `mod.json`, `mod.all.sabl` and `mod.all.sabs`.
3. Launch Plutonium T6 > Zombies > Mods > Quality Of Life.

</details>

<details>
<summary><b>Build from source</b></summary>

<br>

Building needs Windows, PowerShell and Python 3. A fresh clone cannot build by itself: the built `mod.ff` and sound banks are not in Git, so rebuild them with `build_ff.bat` or copy them from a release. [CONTRIBUTING.md](CONTRIBUTING.md) has the steps, and a successful build still needs testing in game.

</details>

## Contributing

Bug reports, feature ideas and pull requests are welcome.

<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/how%20to%20contribute-f5c2e7?style=for-the-badge&colorA=313244&logo=github&logoColor=cdd6f4" alt="How to contribute" height="32"></a>

## Star history

Thanks to everyone playing, testing, reporting bugs and supporting the mod.

<a href="https://www.star-history.com/?repos=DavidHiFi%2FT6-QoL&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=DavidHiFi/T6-QoL&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=DavidHiFi/T6-QoL&amp;type=date" />
    <img alt="DavidHiFi/T6-QoL GitHub star history" src="https://api.star-history.com/chart?repos=DavidHiFi/T6-QoL&amp;type=date" />
  </picture>
</a>

## Credits

- **Author:** Myself, [DavidHiFi](https://github.com/DavidHiFi)

<!-- contributors:start -->
- **Contributors:** [SickoHours](https://github.com/SickoHours)
- **AI coding agents:** [Claude Code](https://github.com/anthropics/claude-code), [Codex](https://github.com/openai/codex), [OpenCode](https://github.com/anomalyco/opencode) and Halo Sparks

<p>
  <a href="https://github.com/DavidHiFi"><img src="https://github.com/DavidHiFi.png?size=96" width="48" height="48" alt="DavidHiFi" title="DavidHiFi"></a>
  <a href="https://github.com/SickoHours"><img src="https://github.com/SickoHours.png?size=96" width="48" height="48" alt="SickoHours" title="SickoHours"></a>
  <a href="https://github.com/anthropics/claude-code"><img src="https://github.com/claude.png?size=96" width="48" height="48" alt="Claude Code" title="Claude Code"></a>
</p>
<!-- contributors:end -->

| Who | What |
|---|---|
| **[Synarxis](https://github.com/Synarxis)** (inspiration) | This project wouldn't exist without their kindness and support. |
| **sehteria** ([T6-ZM-Expanded](https://github.com/sehteria/T6-ZM-Expanded)) | The mod this one grew out of: extra weapons and perks on all maps. |
| **SadSlothXL** ([t6-ports](https://github.com/SadSlothXL/t6-ports)) | The Death Machine power-up with its drop, weapon swap and sounds, and the Blast-O-Matic port: models, animations, textures, sounds and camo table. |
| **luckass** ([t6_motd_magmagat](https://github.com/lborruto/t6_motd_magmagat), MIT, used with permission) | The MagmaGat and Magmus Operandi port from the Black Ops 4 Mob of the Dead remaster: models, animations, effects, sounds and weapon behaviour. |
| **VenomModding** ([T5-MissingAssets](https://github.com/VenomModding/T5-MissingAssets)) | The Scavenger's Black Ops 1 effects: muzzle flash, bolt trail, explosion and death mist. |
| **Mario Woopsie** ([MOTD Old School Weapons](https://www.nexusmods.com/callofdutyblackops2/mods/58)) | The MM1 and Browning HP Dual Wield ports: zombies weapon definitions, the Browning's left-hand models and both Pack-a-Punch names. |
| **Halo / SickoHours** ([plutonium-agent-toolkit](https://github.com/SickoHours/plutonium-agent-toolkit)) | The Bloodhound and Meat Wagon port from Black Ops III: models, textures, animations, weapon definitions and sound-alias chain. |
| **Logo2K** ([Zombies Declassified](https://github.com/Logo-2K/zombies-declassified)) | The native T6 Wave Gun package: Treyarch's DLC5 models, animations, effects, weapon defs, sounds and script. |
| **Jbleezy** ([BO2-Reimagined](https://github.com/Jbleezy/BO2-Reimagined)) | The extra Survival locations, the Bouncing Betty carry animations, the two lines that let Pack-a-Punch take the Sliquifier, and confirming which two checks stand between a solo player and Mob of the Dead's Final Flight. |
| **5and5** ([BO2-Remix](https://github.com/5and5/BO2-Remix)) | The Die Rise Semtex wall buy. |
| **Myrix** ([Tranzit Enhanced](https://forum.plutonium.pw/topic/46428/release-zm-tranzit-enhanced)) | The TranZit fixes: turbine doors that open with the power, the Pack-a-Punch door that stays open, the Avogadro's Max Ammo and the Town MP5 wall buy. |
| **Fraaagaaa** ([Strat Tester](https://github.com/Fraaagaaa/Strat-Tester-BO2)) | Every destination in the teleport list except Nuketown's three, which are the map's own respawn points. |
| **B2ORG** ([T6-B2OP-PATCH](https://github.com/B2ORG/T6-B2OP-PATCH))<br><sub>built with **Astrox** and **NoMoleMan**</sub> | The basis for most of the patches, rebuilt against the game's own scripts rather than copied wholesale. |
| **Hadi77KSA** ([Any Player EE Scripts](https://github.com/Hadi77KSA/Plutonium-T6-Any-Player-EE-Scripts))<br><sub>building on work by **CCDeroga**, **teh_bandit**, **DaddyDontStop**, **shyperson0/znchi** and **Stick Gaming/Nathan3197**</sub> | The Solo Easter Eggs option: the quest steps that scale to the number of players on TranZit, Die Rise, Buried and Origins. |
| **Treyarch / Activision** ([*Call of Duty: Black Ops 4*](https://www.callofduty.com/blackops4)) and **Halo / SickoHours** | The four Black Ops 4 Icons characters for players 5-8: Treyarch's models, textures and portraits, converted to Black Ops II skeletons and materials by SickoHours, extracted with [Greyhound](https://github.com/Scobalula/Greyhound) by **Scobalula**, **DTZxPorter** and contributors. |

Built on [Plutonium](https://plutonium.pw), with [OpenAssetTools](https://github.com/Laupetin/OpenAssetTools), [xensik](https://github.com/xensik)'s [gsc-tool](https://github.com/xensik/gsc-tool), [Python](https://www.python.org) and [PowerShell](https://learn.microsoft.com/powershell/). The optional [ReShade](https://reshade.me) install ships unmodified work by **crosire** (ReShade), **Barbatos Bachiko**, **Alex Tuduran**, **Marot Satil** and the **GShade** project, **Ioxa**, **Lord of Lunacy**, **prod80**, and **NVIDIA**.

> Missing or wrong credit? [Open an issue](https://github.com/DavidHiFi/T6-QoL/issues/new) and I'll fix it.

## Disclaimers

Most of this mod's code was written with several AI coding agents (Claude Code, Codex and OpenCode), with me steering and testing. All artwork is human-made. I originally built the mod for personal use and later released it for others to use and improve.

<div align="center">

<br>

<img src="https://raw.githubusercontent.com/DavidHiFi/.github/main/assets/mocha-bar.svg" width="100%" height="6" alt="">

<sub>Made by <a href="https://github.com/DavidHiFi">DavidHiFi</a> · <a href="LICENSE">MIT</a> · Not affiliated with Activision or Treyarch. Needs a legitimate copy of Black Ops II and <a href="https://plutonium.pw">Plutonium</a>.</sub>

</div>
