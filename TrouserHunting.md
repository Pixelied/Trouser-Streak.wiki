# TrouserHunting Modules

> [[Home]] · [[TrouserStreak Modules|TrouserStreak]] · [[TrouserHunting Modules|TrouserHunting]] · [[TrouserOP-Creative Modules|TrouserOP/Creative]] · [[Commands]]

This page covers the **TrouserHunting** module category from the Meteor Client modules menu.

## Index

### A–F

- [ActivatedSpawnerDetector](#activatedspawnerdetector)
- [AdvancedItemESP](#advanceditemesp)
- [BaseFinder](#basefinder)
- [CaveDisturbanceDetector](#cavedisturbancedetector)
- [CollectibleESP](#collectibleesp)

### G–M

- [Hole/Tunnel/StairsESP](#holetunnelstairsesp)
- [MobGearESP](#mobgearesp)

### N–S

- [NewerNewChunks](#newernewchunks)
- [NoSpawnerDetector](#nospawnerdetector)
- [OnlinePlayerActivityDetector](#onlineplayeractivitydetector)
- [PortalPatternFinder](#portalpatternfinder)
- [PotESP](#potesp)

### T–Z

- [WaypointCoordExploit](#waypointcoordexploit)

---

## ActivatedSpawnerDetector

Detects if a player was ever near a spawner or trial spawner block. (Credits to etianl :D)

<details>
<summary><strong>Location Toggles</strong></summary>

| Setting | What it changes |
|---|---|
| `Trial Spawner Detector` | **Toggle** — Detects activated Trial Spawners. |
| `Enable Dungeon` | **Toggle** — Enable detection for dungeons. |
| `Enable Mineshaft` | **Toggle** — Enable detection for mineshafts. |
| `Enable Bastion` | **Toggle** — Enable detection for bastions. |
| `Enable Woodland Mansion` | **Toggle** — Enable detection for woodland mansions. |
| `Enable Fortress` | **Toggle** — Enable detection for fortresses. |
| `Enable Stronghold` | **Toggle** — Enable detection for strongholds. |

</details>

[Back to top](#trouserhunting-modules)

---

## AdvancedItemESP

Detects any individual item you are searching for. (Made based on the MobGearESP module made by [windoid](https://github.com/windoid))

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `fill-opacity` | **Number** — The opacity of the shape fill. |
| `Sword Enchants` | **EnchantmentList** — List of enchantments required. |
| `Armor Enchants` | **EnchantmentList** — List of enchantments required. |
| `Mace Enchants` | **EnchantmentList** — List of enchantments required. |
| `Trident Enchants` | **EnchantmentList** — List of enchantments required. |

</details>

[Back to top](#trouserhunting-modules)

---

## BaseFinder

Automatically detects if un-natural things are in a chunk by checking every block and entity. (Credits to etianl :D, and to Meteor-Rejects for some code from newchunks.)

- The Blocks Lists have been tuned to reduce any false positives while throwing the maximum amount of "good" results for builds. Adjust if you feel you need to.
- The Number of Blocks to Find options is the total amount any of the blocks from one of the lists to find before throwing a base coord.

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Chat feedback` | **Toggle** — Displays info for you. |
| `Detection Y Maximum OffSet` | **Number** — Scans blocks below or at this this many blocks from maximum build limit. |
| `Base Found Message Tick Delay` | **Number** — Delays the allowance of Base Found messages to reduce spam. |

</details>
<details>
<summary><strong>Block Detectors</strong></summary>

| Setting | What it changes |
|---|---|
| `Written Sign Finder` | **Toggle** — Finds signs that have text on them because they are not natural. |
| `Open Portal Finder` | **Toggle** — Finds End/Nether portals that are open because they are usually not natural. |
| `Bubble Column Finder` | **Toggle** — Finds bubble column blocks made by soul sand because they are not natural. |
| `Sky Build Finder` | **Toggle** — If Blocks higher than terrain can naturally generate, flag chunk as possible build. |
| `Sky Build Y Threshold` | **Number** — If Blocks higher than this Y value, flag chunk as possible build. |
| `Bedrock Finder` | **Toggle** — If Bedrock Blocks higher than they can naturally generate in the Overworld or Nether, flag chunk as possible build. |
| `Bedrock Y Threshold` | **Number** — If bedrock higher than this many blocks above minimum build limit, flag chunk as possible build. |
| `Unnatural Spawner Finder` | **Toggle** — If a spawner doesn't have the proper natural companion blocks with it in the chunk, flag as possible build. |
| `Nether Roof Build Finder` | **Toggle** — If anything but mushrooms on the nether roof, flag as possible build. |

</details>
<details>
<summary><strong>Entity Detectors</strong></summary>

| Setting | What it changes |
|---|---|
| `Entity Scan Tick Delay` | **Number** — Delay between scanning all the entities within render distance. |
| `Item Frame Finder` | **Toggle** — Finds item frames that do not contain an elytra because they are not natural. |
| `Ender Pearl Finder` | **Toggle** — Finds ender pearls entities because they are not natural. |
| `NameTag Finder` | **Toggle** — Finds mobs with a nametag because they are not natural. |
| `Villager Finder` | **Toggle** — Finds villagers with a level greater than 1 because they are not natural. |
| `Boat Finder` | **Toggle** — Finds villagers with a level greater than 1 because they are not natural. |
| `Entity Cluster Finder` | **Toggle** — Finds clusters of entities per chunk. |
| `Entities` | **Entity type list** — Select specific entities. |

</details>
<details>
<summary><strong>Blocks To Check For</strong></summary>

| Setting | What it changes |
|---|---|
| `List #1 Activate` | **Toggle** — Activates checks for List #1 |
| `Block List #1 (Default)` | **Block list** — If the total amount of any of these found is greater than the Number specified, throw a base location. |
| `Block List #2 (Default)` | **Block list** — If the total amount of any of these found is greater than the Number specified, throw a base location. |
| `Block List #3 (Default)` | **Block list** — If the total amount of any of these found is greater than the Number specified, throw a base location. |
| `Block List #4 (Default)` | **Block list** — If the total amount of any of these found is greater than the Number specified, throw a base location. |
| `Block List #5 (Default)` | **Block list** — If the total amount of any of these found is greater than the Number specified, throw a base location. |
| `Block List #6 (Default)` | **Block list** — If the total amount of any of these found is greater than the Number specified, throw a base location. |
| `Block List #7 (Extra Custom)` | **Block list** — If the total amount of any of these found is greater than the Number specified, throw a base location. |
| `(List #2) Number Of Blocks to Find` | **Number** — How many blocks it takes, from of any of the listed blocks to throw a base location. |
| `(List #3) Number Of Blocks to Find` | **Number** — How many blocks it takes, from of any of the listed blocks to throw a base location. |
| `(List #4) Number Of Blocks to Find` | **Number** — How many blocks it takes, from of any of the listed blocks to throw a base location. |
| `(List #5) Number Of Blocks to Find` | **Number** — How many blocks it takes, from of any of the listed blocks to throw a base location. |
| `(List #6) Number Of Blocks to Find` | **Number** — How many blocks it takes, from of any of the listed blocks to throw a base location. |
| `(List #7) Number Of Blocks to Find` | **Number** — How many blocks it takes, from of any of the listed blocks to throw a base location. |

</details>
<details>
<summary><strong>Cached Base Data</strong></summary>

| Setting | What it changes |
|---|---|
| `RemoveOnModuleDisabled` | **Toggle** — Removes the cached chunks containing bases when disabling the module. |

</details>

[Back to top](#trouserhunting-modules)

---

## CaveDisturbanceDetector

Scans for single air blocks within the cave air blocks found in caves and underground structures in 1.13+ chunks. (Credits to etianl :D)

[Back to top](#trouserhunting-modules)

---

## CollectibleESP

Highlights collectible items in item frames and banners! (Credits to [xqyet](https://github.com/xqyet), modified by etianl)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Find Banners` | **Toggle** — highlights banners. |
| `Sword Enchants` | **EnchantmentList** — List of enchantments required. |
| `Armor Enchants` | **EnchantmentList** — List of enchantments required. |
| `Mace Enchants` | **EnchantmentList** — List of enchantments required. |
| `Trident Enchants` | **EnchantmentList** — List of enchantments required. |

</details>

[Back to top](#trouserhunting-modules)

---

## Hole/Tunnel/StairsESP

Detects 1x1 holes going straight down, horizontal tunnels, and staircase tunnels. (Thank you to Meteor Client for some code from TunnelESP)

[Back to top](#trouserhunting-modules)

---

## MobGearESP

ESP Module that highlights mobs likely wearing player gear. (Thank you to [windoid](https://github.com/windoid) for this!)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `fill-opacity` | **Number** — The opacity of the shape fill. |
| `Sword Enchants` | **EnchantmentList** — List of enchantments required. |
| `Armor Enchants` | **EnchantmentList** — List of enchantments required. |
| `Mace Enchants` | **EnchantmentList** — List of enchantments required. |
| `Trident Enchants` | **EnchantmentList** — List of enchantments required. |

</details>

[Back to top](#trouserhunting-modules)

---

## NewerNewChunks

NewChunks module with new newchunk estimation exploits, and the ability to save chunk data for later! Comes with several new homebrewed newchunks methods made by yours truly. (Credits to Meteor Rejects, and BleachHack from where it was ported, and to etianl for updating it and adding new things! :D.)

***NewerNewChunks Notes:***
- NewerNewChunks stores your NewChunks data as text files seperately per server and per dimension in the TrouserStreak/NewChunks folder in your Minecraft folder. This enables you to chunk trace multiple different servers and dimensions without mixing NewChunks data.
- If the game crashes, chunk data is saved! No loss in tracing progress.

**Palette Exploit Notes:**
- The **PaletteExploit** option enabled by default detects new chunks by scanning the order of chunk section palettes.
- It also highlights chunks that are being updated from an old version of minecraft.
- Chunk are sometimes defined as "Old" by the server in an area a little larger than the render distance sent to the client. 
- Chunks appear to be defined as new until the person who generated them has unrendered them.
- The chunks that stay loaded due to the spawn chunk region always show up as new for some reason.
- In the Overworld dimension there are rare false positives.
- **PaletteExploit** does not work in Minecraft servers where their version is less than 1.18! For those servers, disable **PaletteExploit** and enable Liquid flow and BlockExploit.

**There is also detection options for chunks generated in old versions!**

**Default Color Descriptions:**\
**Red:** New chunk, never loaded before.\
**Green:** Old chunk, only loaded in 1.18 or after.\
**Yellow-Green:** Old Generation chunk, only loaded in 1.17 or before for OVERWORLD, 1.13 or before in END, or 1.15 or before in NETHER. Has been visited since the update.\
**Orange-Yellow:** Old chunk (1.17 or before) being currently updated to 1.18 or after. You are the first to visit since the update.

**More Detection Methods:**\
*for use if **PaletteExploit** does not work*
- The **LiquidExploit** option estimates possible newchunks based on liquid being just starting to flow for the first time.
- The **BlockUpdateExploit** option helps to estimate possible newchunks based on block update packets. SOME OF THESE CHUNKS MAY BE OLD.
- The **BlockUpdateExploit** option can produce false positives if you are hanging around in the same location for a while. It's best to keep moving for it to work best.\

**Chunk Detection Modes:**
- The **"BlockExploitMode"** will render BlockExploit chunks as their own color instead of a newchunk (Normal mode rendering).
- When using BlockExploitMode mode if the BlockUpdateExploit chunks appear infrequently and are combined with Old Chunks, then the chunks you are in are OLD. If there is alot of BlockUpdateExploit chunks appearing and/or they are mixed with NewChunks then the chunks are NEW.
- The **"IgnoreBlockExploit"** will render BlockExploit chunks as an oldchunk instead of a newchunk.

[Back to top](#trouserhunting-modules)

---

## NoSpawnerDetector

Detect Dungeons and Mineshafts which have had their spawners removed. (Credits to etianl :D)

[Back to top](#trouserhunting-modules)

---

## OnlinePlayerActivityDetector

Detects if an online player is nearby if there are blocks missing from a BlockState palette and your render distances are overlapping. It can detect players that are outside of render distance. (Credits to etianl :D)

[Back to top](#trouserhunting-modules)

---

## PortalPatternFinder

Scans for the imprints of Nether Portals within the cave air blocks found in caves and underground structures in 1.13+ chunks. **May be useful for finding portal skips in the Nether**. (Credits to etianl :D)

[Back to top](#trouserhunting-modules)

---

## PotESP

Detects Decorated Pots with un-natural contents. (Credits to etianl :D)

[Back to top](#trouserhunting-modules)

---

## WaypointCoordExploit

Triangulate player locations with the new waypoint system introduced in Minecraft 1.21.6. Walk perpendicular to the waypoint a bit to get the coordinate. There is also a hud element that you can use to display the coordinates. (Credits to etianl :D)

---

[Back to top](#trouserhunting-modules)

---
