# TrouserHunting

> [[Home]] · [[TrouserStreak]] · [[TrouserHunting]] · [[TrouserOP-Creative|TrouserOP/Creative]] · [[Commands]]

This page covers the **TrouserHunting** category from the Meteor Client modules menu.

Module descriptions and setting descriptions are pulled from the source where they exist.
Setting kinds are shown as they appear in practice: toggle, number, dropdown, text, lists, and so on.

## Index

- [ActivatedSpawnerDetector](#activatedspawnerdetector)
- [AdvancedItemESP](#advanceditemesp)
- [BaseFinder](#basefinder)
- [CaveDisturbanceDetector](#cavedisturbancedetector)
- [CollectibleESP](#collectibleesp)
- [Hole/Tunnel/StairsESP](#holetunnelstairsesp)
- [MobGearESP](#mobgearesp)
- [NewerNewChunks](#newernewchunks)
- [NoSpawnerDetector](#nospawnerdetector)
- [OnlinePlayerActivityDetector](#onlineplayeractivitydetector)
- [PortalPatternFinder](#portalpatternfinder)
- [PotESP](#potesp)
- [WaypointCoordExploit](#waypointcoordexploit)

---

## ActivatedSpawnerDetector

Detects if a player has been near a mob spawner in the past. May be useful for finding player made stashes in dungeons, mineshafts, and other places.

<details>
<summary><strong>Location Toggles</strong></summary>

- **Trial Spawner Detector** *(Toggle)* — Detects activated Trial Spawners. _(default: true)_
- **Show More Location Toggles** *(Toggle)* — Make the options menu bigger or smaller. _(default: false)_
- **Enable Dungeon** *(Toggle)* — Enable detection for dungeons. _(default: true)_
- **Enable Mineshaft** *(Toggle)* — Enable detection for mineshafts. _(default: true)_
- **Enable Bastion** *(Toggle)* — Enable detection for bastions. _(default: true)_
- **Enable Woodland Mansion** *(Toggle)* — Enable detection for woodland mansions. _(default: true)_
- **Enable Fortress** *(Toggle)* — Enable detection for fortresses. _(default: true)_
- **Enable Stronghold** *(Toggle)* — Enable detection for strongholds. _(default: true)_

</details>


<details>
<summary><strong>General</strong></summary>

- **Chat feedback** *(Toggle)* — Display info about spawners in chat. _(default: true)_
- **DisplayCoords** *(Toggle)* — Displays coords of activated spawners in chat. _(default: true)_
- **Stash Message** *(Toggle)* — Toggle the message reminding you about stashes. _(default: true)_
- **Less Stash Spam** *(Toggle)* — Do not display the message reminding you about stashes if NO chests within 16 blocks of spawner. _(default: true)_
- **Check Air Disturbances** *(Toggle)* — Displays spawners as activated if there are disturbances in the air around them. For example if a torch was placed and removed it will detect that. THERE CAN BE SOME FALSE POSITIVES WITH THIS! _(default: false)_
- **Ignore Geodes** *(Toggle)* — Skips air check for spawners near geode blocks to reduce false positives. _(default: true)_
- **Storage Blocks** *(Block list)* — Storage Blocks the module checks for when considering displaying messages and renders.
- **De-Activated Spawner Detector** *(Toggle)* — Detects spawners with torches on them. _(default: true)_
- **Torch Scan distance** *(Number)* — How many blocks from the spawner to look for blocks that make light _(default: 1; min: 1; slider: 1,10)_

</details>


<details>
<summary><strong>Render</strong></summary>

- **Less Render Spam** *(Toggle)* — Do not render big box if NO chests within range of spawner. _(default: true)_
- **Render-Distance(Chunks)** *(Number)* — How many chunks from the character to render the detected spawners. _(default: 32; min: 6; slider: 6,1024)_
- **RemoveOutsideRenderDistance** *(Toggle)* — Removes the cached block positions when they leave the defined render distance. _(default: true)_
- **Tracers** *(Toggle)* — Show tracers to the Spawner. _(default: true)_
- **Tracer to nearest Spawner Only** *(Toggle)* — Show only one tracer to the nearest Spawner. _(default: false)_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **spawner-side-color** *(Color)* — Color of the activated spawner.
- **spawner-line-color** *(Color)* — Color of the activated spawner.
- **trial-side-color** *(Color)* — Color of the activated trial spawner.
- **trial-line-color** *(Color)* — Color of the activated trial spawner.
- **deactivated-spawner-side-color** *(Color)* — Color of the spawner with torches.
- **deactivated-spawner-line-color** *(Color)* — Color of the spawner with torches.
- **spawner-range-rendering** *(Toggle)* — Renders the rough active range of a mob spawner block. _(default: true)_
- **spawner-range-side-color** *(Color)* — Color of the active spawner range.
- **spawner-range-line-color** *(Color)* — Color of the active spawner range.
- **trial-range-side-color** *(Color)* — Color of the active trial spawner range.
- **trial-range-line-color** *(Color)* — Color of the active trial spawner range.

</details>


<details>
<summary><strong>Location Logs</strong> — 1 setting</summary>

- **Enable Location Logging** *(Toggle)* — Logs the locations of detected spawners to a csv file as well as a table in this options menu. _(default: false)_

</details>

[Back to top](#trouserhunting)

---

## AdvancedItemESP

ESP Module that highlights only certain items.

<details>
<summary><strong>sgGeneral</strong></summary>

- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **fill-opacity** *(Number)* — The opacity of the shape fill. _(default: 0.3; range: 0, 1)_
- **fade-distance** *(Number)* — The distance from an entity where the color begins to fade. _(default: 3; min: 0)_
- **item-checker** *(Item list)* — Items to check for. _(default: defaultPlayerItems)_
- **enforce-item-enchants** *(Toggle)* — Requires that armor and tools must be enchanted for module to detect. _(default: true)_
- **find-certain-item-enchants** *(Toggle)* — Requires that armor and tools must be enchanted with these enchants. _(default: false)_
- **Mining Tool Enchants** *(Enchantment list)* — List of enchantments required.
- **Sword Enchants** *(Enchantment list)* — List of enchantments required.
- **Armor Enchants** *(Enchantment list)* — List of enchantments required.
- **Mace Enchants** *(Enchantment list)* — List of enchantments required.
- **Trident Enchants** *(Enchantment list)* — List of enchantments required.
- **Chat feedback** *(Toggle)* — Display info about items in chat _(default: true)_
- **Display coords in chat** *(Toggle)* — Display coords of a detected item _(default: true)_
- **Tracers** *(Toggle)* — Add tracers to item detected _(default: true)_

</details>


<details>
<summary><strong>Colors</strong></summary>

- **items-color** *(Color)* — The item's bounding box and tracer color.
- **distance-colors** *(Toggle)* — Changes the color of tracers depending on distance. _(default: true)_
- **distant-color** *(Color)* — The item's bounding box and tracer color when you are far away.
- **distance-colors-threshold** *(Number)* — The max distance for colors to change. _(default: 128; min: 1; slider: 1, 1024)_

</details>

[Back to top](#trouserhunting)

---

## BaseFinder

Estimates if a build or base may be in the chunk based on the blocks it contains.

<details>
<summary><strong>General</strong></summary>

- **Chat feedback** *(Toggle)* — Displays info for you. _(default: true)_
- **DisplayCoords** *(Toggle)* — Displays coords of bases in chat. _(default: true)_
- **Detection Y Minimum OffSet** *(Number)* — Scans blocks above or at this this many blocks from minimum build limit. _(default: 0; min: 0; slider: 0,319)_
- **Detection Y Maximum OffSet** *(Number)* — Scans blocks below or at this this many blocks from maximum build limit. _(default: 0; min: 0; slider: 0,319)_
- **Base Found Message Tick Delay** *(Number)* — Delays the allowance of Base Found messages to reduce spam. _(default: 5; min: 0; slider: 0,300)_

</details>


<details>
<summary><strong>Block Detectors</strong></summary>

- **Written Sign Finder** *(Toggle)* — Finds signs that have text on them because they are not natural. _(default: true)_
- **Open Portal Finder** *(Toggle)* — Finds End/Nether portals that are open because they are usually not natural. _(default: true)_
- **Bubble Column Finder** *(Toggle)* — Finds bubble column blocks made by soul sand because they are not natural. _(default: true)_
- **Sky Build Finder** *(Toggle)* — If Blocks higher than terrain can naturally generate, flag chunk as possible build. _(default: true)_
- **Sky Build Y Threshold** *(Number)* — If Blocks higher than this Y value, flag chunk as possible build. _(default: 260; min: -64; slider: -64, 319)_
- **Bedrock Finder** *(Toggle)* — If Bedrock Blocks higher than they can naturally generate in the Overworld or Nether, flag chunk as possible build. _(default: true)_
- **Bedrock Y Threshold** *(Number)* — If bedrock higher than this many blocks above minimum build limit, flag chunk as possible build. _(default: 4; min: -64; slider: -64, 384)_
- **Unnatural Spawner Finder** *(Toggle)* — If a spawner doesn't have the proper natural companion blocks with it in the chunk, flag as possible build. _(default: true)_
- **Nether Roof Build Finder** *(Toggle)* — If anything but mushrooms on the nether roof, flag as possible build. _(default: true)_

</details>


<details>
<summary><strong>Entity Detectors</strong></summary>

- **Entity Scan Tick Delay** *(Number)* — Delay between scanning all the entities within render distance. _(default: 20; min: 0; slider: 0,300)_
- **Item Frame Finder** *(Toggle)* — Finds item frames that do not contain an elytra because they are not natural. _(default: true)_
- **Ender Pearl Finder** *(Toggle)* — Finds ender pearls entities because they are not natural. _(default: true)_
- **NameTag Finder** *(Toggle)* — Finds mobs with a nametag because they are not natural. _(default: true)_
- **Villager Finder** *(Toggle)* — Finds villagers with a level greater than 1 because they are not natural. _(default: true)_
- **Boat Finder** *(Toggle)* — Finds villagers with a level greater than 1 because they are not natural. _(default: true)_
- **Entity Cluster Finder** *(Toggle)* — Finds clusters of entities per chunk. _(default: true)_
- **Entities** *(Entity list)* — Select specific entities.
- **Entity Cluster Threshold** *(Number)* — Once this many entities are found in a chunk trigger it as being a base. _(default: 14; min: 1; slider: 1,100)_

</details>


<details>
<summary><strong>Blocks To Check For</strong></summary>

- **List #1 Activate** *(Toggle)* — Activates checks for List #1 _(default: true)_
- **Block List #1 (Default)** *(Block list)* — If the total amount of any of these found is greater than the Number specified, throw a base location.
- **List #2 Activate** *(Toggle)* — Activates checks for List #2 _(default: true)_
- **Block List #2 (Default)** *(Block list)* — If the total amount of any of these found is greater than the Number specified, throw a base location.
- **List #3 Activate** *(Toggle)* — Activates checks for List #3 _(default: true)_
- **Block List #3 (Default)** *(Block list)* — If the total amount of any of these found is greater than the Number specified, throw a base location.
- **List #4 Activate** *(Toggle)* — Activates checks for List #4 _(default: true)_
- **Block List #4 (Default)** *(Block list)* — If the total amount of any of these found is greater than the Number specified, throw a base location.
- **List #5 Activate** *(Toggle)* — Activates checks for List #5 _(default: true)_
- **Block List #5 (Default)** *(Block list)* — If the total amount of any of these found is greater than the Number specified, throw a base location.
- **List #6 Activate** *(Toggle)* — Activates checks for List #6 _(default: true)_
- **Block List #6 (Default)** *(Block list)* — If the total amount of any of these found is greater than the Number specified, throw a base location.
- **List #7 Activate** *(Toggle)* — Activates checks for List #7 _(default: true)_
- **Block List #7 (Extra Custom)** *(Block list)* — If the total amount of any of these found is greater than the Number specified, throw a base location.
- **(List #1) Number Of Blocks to Find** *(Number)* — How many blocks it takes, from of any of the listed blocks to throw a base location. _(default: 1; min: 1; slider: 1,100)_
- **(List #2) Number Of Blocks to Find** *(Number)* — How many blocks it takes, from of any of the listed blocks to throw a base location. _(default: 6; min: 1; slider: 1,100)_
- **(List #3) Number Of Blocks to Find** *(Number)* — How many blocks it takes, from of any of the listed blocks to throw a base location. _(default: 4; min: 1; slider: 1,100)_
- **(List #4) Number Of Blocks to Find** *(Number)* — How many blocks it takes, from of any of the listed blocks to throw a base location. _(default: 2; min: 1; slider: 1,100)_
- **(List #5) Number Of Blocks to Find** *(Number)* — How many blocks it takes, from of any of the listed blocks to throw a base location. _(default: 12; min: 1; slider: 1,100)_
- **(List #6) Number Of Blocks to Find** *(Number)* — How many blocks it takes, from of any of the listed blocks to throw a base location. _(default: 12; min: 1; slider: 1,100)_
- **(List #7) Number Of Blocks to Find** *(Number)* — How many blocks it takes, from of any of the listed blocks to throw a base location. _(default: 1; min: 1; slider: 1,100)_

</details>


<details>
<summary><strong>Cached Base Data</strong></summary>

- **RemoveOnModuleDisabled** *(Toggle)* — Removes the cached chunks containing bases when disabling the module. _(default: true)_
- **RemoveOnLeaveWorldOrChangeDimensions** *(Toggle)* — Removes the cached chunks containing bases when leaving the world or changing dimensions. _(default: true)_
- **RemoveOutsideRenderDistance** *(Toggle)* — Removes the cached chunks when they leave the defined render distance. _(default: true)_

</details>


<details>
<summary><strong>Saved Base Data</strong></summary>

- **SaveBaseData** *(Toggle)* — Saves the cached bases to a file. _(default: false)_
- **LoadBaseData** *(Toggle)* — Loads the saved bases from the file. _(default: false)_
- **AutoReloadBases** *(Toggle)* — Reloads the bases automatically from your savefiles on a delay. _(default: false)_
- **AutoReloadDelayInSeconds** *(Number)* — Reloads the bases automatically from your savefiles on a delay. _(default: 60; slider: 1,300)_

</details>


<details>
<summary><strong>Render</strong></summary>

- **Render-Distance(Chunks)** *(Number)* — How many chunks from the character to render the detected chunks with bases. _(default: 128; min: 6; slider: 6,128)_
- **render-TopY** *(Number)* — The render height. _(default: 256; slider: -128,512)_
- **render-BottomY** *(Number)* — The render height. _(default: 150; slider: -128,512)_
- **Tracers** *(Toggle)* — Show tracers to the base chunks. _(default: true)_
- **Tracer to NearestBase Only** *(Toggle)* — Show only one tracer to the nearest base chunk. _(default: true)_
- **Tracer Distance (in chunks)** *(Number)* — How far from the base chunk to still render a tracer. _(default: 32; slider: 1,1024)_
- **Base-chunks-waypoint-color** *(Color)* — Color of the waypoints indicating chunks that may contain bases or builds.
- **Base-chunks-tracer-color** *(Color)* — Color of tracers to the chunks that may contain bases or builds.

</details>


<details>
<summary><strong>Location Logs</strong></summary>

- **Enable Location Logging** *(Toggle)* — Logs the locations of detected spawners to a table in this options menu. _(default: false)_
- **Log to CSV file** *(Toggle)* — Logs the locations of detected spawners to a csv file. _(default: false)_

</details>

[Back to top](#trouserhunting)

---

## CaveDisturbanceDetector

Scans for single air blocks within the cave air blocks found in caves and underground structures in 1.13+ chunks. There are several false positives.

<details>
<summary><strong>General</strong></summary>

- **Chat feedback** *(Toggle)* — Displays info for you. _(default: false)_
- **DisplayCoords** *(Toggle)* — Displays coords of air disturbances in chat. _(default: true)_
- **False Positive Distance** *(Number)* — If extra normal air within this range of the cave air disturbance then ignore the disturbance _(default: 1; min: 1; slider: 1,10)_

</details>


<details>
<summary><strong>Render</strong></summary>

- **RemoveOutsideRenderDistance** *(Toggle)* — Removes the cached disturbances when they leave render distance. _(default: true)_
- **Render-Distance(Chunks)** *(Number)* — How many chunks from the character to render the detected disturbances. _(default: 32; min: 6; slider: 6,1024)_
- **Tracers** *(Toggle)* — Show tracers to the air disturbances. _(default: true)_
- **Tracer to nearest Disturbance Only** *(Toggle)* — Show only one tracer to the nearest air disturbance. _(default: false)_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **air-disturbance-side-color** *(Color)* — Color of possible air disturbances.
- **air-disturbance-line-color** *(Color)* — Color of possible air disturbances.

</details>

[Back to top](#trouserhunting)

---

## CollectibleESP

Highlights collectible items in item frames and banners!

<details>
<summary><strong>General</strong></summary>

- **Find Banners** *(Toggle)* — highlights banners. _(default: true)_
- **Find Maps** *(Toggle)* — highlights item frames that contain maps. _(default: true)_
- **Find Items in Frames** *(Toggle)* — highlights item frames that contain items. _(default: true)_
- **item-checker** *(Item list)* — Items to check for. _(default: defaultPlayerItems)_
- **enforce-item-enchants** *(Toggle)* — Requires that armor and tools must be enchanted for module to detect. _(default: true)_
- **find-certain-item-enchants** *(Toggle)* — Requires that armor and tools must be enchanted with these enchants. _(default: false)_
- **Mining Tool Enchants** *(Enchantment list)* — List of enchantments required.
- **Sword Enchants** *(Enchantment list)* — List of enchantments required.
- **Armor Enchants** *(Enchantment list)* — List of enchantments required.
- **Mace Enchants** *(Enchantment list)* — List of enchantments required.
- **Trident Enchants** *(Enchantment list)* — List of enchantments required.

</details>


<details>
<summary><strong>Colors</strong></summary>

- **map-color** *(Color)* — fill color for item frames containing maps.
- **map-outline-color** *(Color)* — outline color for item frames containing maps.
- **item-color** *(Color)* — fill color for item frames containing items.
- **item-outline-color** *(Color)* — outline color for item frames containing items.
- **banner-fill** *(Color)* — fill color for banners.
- **banner-outline** *(Color)* — outline color for banners.

</details>

[Back to top](#trouserhunting)

---

## Hole/Tunnel/StairsESP

Finds and highlights holes and tunnels and stairs.

<details>
<summary><strong>General</strong></summary>

- **Detection Mode** *(Dropdown)* — Choose what to detect: holes, tunnels, stairs, or all. _(default: DetectionMode.ALL)_
- **Chunks to process/tick** *(Number)* — Amount of Chunks to process per tick _(default: 10; min: 1; slider: 1, 100)_
- **Detect only Air blocks as passable.** *(Toggle)* — Only marks tunnels or holes if their blocks are air as oppose to if the blocks are passable. _(default: false)_
- **Detection Y Minimum OffSet** *(Number)* — Scans blocks above or at this this many blocks from minimum build limit. _(default: 0; min: 0; slider: 0, 319)_
- **Detection Y Maximum OffSet** *(Number)* — Scans blocks below or at this this many blocks from maximum build limit. _(default: 0; min: 0; slider: 0, 319)_

</details>


<details>
<summary><strong>Hole Parameters</strong> — 1 setting</summary>

- **Min Hole Depth** *(Number)* — Minimum depth for a hole to be detected _(default: 4; min: 1)_

</details>


<details>
<summary><strong>Tunnel Parameters</strong></summary>

- **Min Tunnel Length** *(Number)* — Minimum length for a tunnel to be detected _(default: 3; min: 1)_
- **Min Tunnel Height** *(Number)* — Minimum height of the tunnels to be detected _(default: 2; min: 1)_
- **Max Tunnel Height** *(Number)* — Maximum height of the tunnels to be detected _(default: 3; min: 2)_
- **Detect Diagonal Tunnels.** *(Toggle)* — Detects diagonal tunnels when tunnels are selected to be detected. _(default: true)_
- **Min Diagonal Tunnel Length** *(Number)* — Minimum length for diagonal tunnels to be detected _(default: 3; min: 1)_
- **Min Diagonal Tunnel Width** *(Number)* — Minimum width for diagonal tunnels to be detected _(default: 2; min: 2)_
- **Max Diagonal Tunnel Width** *(Number)* — Maximum width for diagonal tunnels to be detected _(default: 4; min: 2)_

</details>


<details>
<summary><strong>Stairs Parameters</strong></summary>

- **Min Staircase Length** *(Number)* — Minimum length for a staircase to be detected _(default: 3; min: 1)_
- **Min Staircase Height** *(Number)* — Minimum height of the staircase to be detected _(default: 3; min: 2)_
- **Max Staircase Height** *(Number)* — Maximum height of the staircase to be detected _(default: 5; min: 2)_

</details>


<details>
<summary><strong>Rendering</strong></summary>

- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **hole-line-color** *(Color)* — The color of the lines for the holes being rendered.
- **hole-side-color** *(Color)* — The color of the sides for the holes being rendered.
- **tunnel-line-color** *(Color)* — The color of the lines for the tunnels being rendered.
- **tunnel-side-color** *(Color)* — The color of the sides for the tunnels being rendered.
- **staircase-line-color** *(Color)* — The color of the lines for the staircases being rendered.
- **staircase-side-color** *(Color)* — The color of the sides for the staircases being rendered.

</details>


<details>
<summary><strong>World Toggle</strong></summary>

- **Overworld** *(Toggle)* — Detect in the Overworld. _(default: true)_
- **Nether** *(Toggle)* — Detect in the Nether. _(default: true)_
- **End** *(Toggle)* — Detect in the End. _(default: true)_

</details>

[Back to top](#trouserhunting)

---

## MobGearESP

ESP Module that highlights mobs likely wearing player gear.

<details>
<summary><strong>sgGeneral</strong></summary>

- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **fill-opacity** *(Number)* — The opacity of the shape fill. _(default: 0.3; range: 0, 1)_
- **fade-distance** *(Number)* — The distance from an entity where the color begins to fade. _(default: 3; min: 0)_
- **item-checker** *(Item list)* — Player-like items to check for on mob _(default: defaultPlayerItems)_
- **enforce-item-enchants** *(Toggle)* — Requires that armor and tools must be enchanted for module to detect. _(default: true)_
- **find-certain-item-enchants** *(Toggle)* — Requires that armor and tools must be enchanted with these enchants. _(default: false)_
- **Mining Tool Enchants** *(Enchantment list)* — List of enchantments required.
- **Sword Enchants** *(Enchantment list)* — List of enchantments required.
- **Armor Enchants** *(Enchantment list)* — List of enchantments required.
- **Mace Enchants** *(Enchantment list)* — List of enchantments required.
- **Trident Enchants** *(Enchantment list)* — List of enchantments required.
- **Chat feedback** *(Toggle)* — Display info about mobs holding gear in chat _(default: true)_
- **Display coords in chat** *(Toggle)* — Display coords of a detected mob _(default: true)_
- **Display found items in chat** *(Toggle)* — Display items detected by mod in chat _(default: true)_
- **Tracers** *(Toggle)* — Add tracers to mobs detected _(default: true)_

</details>


<details>
<summary><strong>Colors</strong></summary>

- **monsters-color** *(Color)* — The mob's bounding box and tracer color.
- **distance-colors** *(Toggle)* — Changes the color of tracers depending on distance. _(default: true)_
- **distant-color** *(Color)* — The mob's bounding box and tracer color when you are far away.
- **distance-colors-threshold** *(Number)* — The max distance for colors to change. _(default: 128; min: 1; slider: 1, 1024)_

</details>

[Back to top](#trouserhunting)

---

## NewerNewChunks

Detects new chunks by scanning the order of chunk section palettes. Can also check liquid flow, and block ticking packets.

<details>
<summary><strong>Disable PaletteExploit if server version <1.18</strong> — 2 settings</summary>

- **PaletteExploit** *(Toggle)* — Detects new chunks by scanning the order of chunk section palettes. Highlights chunks being updated from an old version. _(default: true)_
- **Detection for chunks that haven't been explored since <=1.17** *(Toggle)* — Marks chunks as their own color if they are currently being updated from old version. _(default: true)_

</details>


<details>
<summary><strong>Detection for chunks that were generated in old versions.</strong></summary>

- **Pre 1.17 Overworld OldChunk Detector** *(Toggle)* — Marks chunks as generated in an old version if they have specific blocks above Y 0 and are in the overworld. _(default: true)_
- **Pre 1.16 Nether OldChunk Detector** *(Toggle)* — Marks chunks as generated in an old version if they are missing blocks found in the new Nether. _(default: true)_
- **Pre 1.13 End OldChunk Detector** *(Toggle)* — Marks chunks as generated in an old version if they have the biome of minecraft:the_end. _(default: true)_

</details>


<details>
<summary><strong>General</strong></summary>

- **Chunk Detection Mode** *(Dropdown)* — Anything other than normal is for old servers where build limits are being increased due to updates. _(default: DetectMode.Normal)_
- **LiquidExploit** *(Toggle)* — Estimates newchunks based on flowing liquids. _(default: false)_
- **BlockUpdateExploit** *(Toggle)* — Estimates newchunks based on block updates. THESE MAY POSSIBLY BE OLD. BlockExploitMode needed to help determine false positives. _(default: false)_

</details>


<details>
<summary><strong>Cached Chunk Data</strong></summary>

- **RemoveOnModuleDisabled** *(Toggle)* — Removes the cached chunks when disabling the module. _(default: true)_
- **RemoveOnLeaveWorldOrChangeDimensions** *(Toggle)* — Removes the cached chunks when leaving the world or changing dimensions. _(default: true)_
- **RemoveOutsideRenderDistance** *(Toggle)* — Removes the cached chunks when they leave the defined render distance. _(default: false)_

</details>


<details>
<summary><strong>Saved Chunk Data</strong></summary>

- **SaveChunkData** *(Toggle)* — Saves the cached chunks to a file. _(default: true)_
- **LoadChunkData** *(Toggle)* — Loads the saved chunks from the file. _(default: true)_
- **AutoReloadChunks** *(Toggle)* — Reloads the chunks automatically from your savefiles on a delay. _(default: false)_
- **AutoReloadDelayInSeconds** *(Number)* — Reloads the chunks automatically from your savefiles on a delay. _(default: 60; slider: 1,300)_

</details>


<details>
<summary><strong>Chunk Alarms</strong></summary>

- **Enable Alarms for NewChunks** *(Toggle)* — rings alarms when newchunks detected _(default: false)_
- **Amount Of Rings** *(Number)* — How many times the alarm will ring when newchunk detected. _(default: 1; min: 1; slider: 1, 10)_
- **Delay Between Rings (ticks)** *(Number)* — The delay between rings (in ticks). _(default: 20; min: 1; slider: 1, 100)_
- **Volume** *(Number)* — The volume of the sound. _(default: 1.0; slider: 0.0, 1.0)_
- **Pitch** *(Number)* — The pitch of the sound. _(default: 1.0; slider: 0.5, 2.0)_
- **Sound to play (pick one)** *(Sound list)* — The sound to play. Just pick one.
- **Enable Alarms for OldChunks** *(Toggle)* — rings alarms when oldchunks detected _(default: false)_
- **Amount Of Rings** *(Number)* — How many times the alarm will ring when oldchunk detected. _(default: 1; min: 1; slider: 1, 10)_
- **Delay Between Rings (ticks)** *(Number)* — The delay between rings (in ticks). _(default: 20; min: 1; slider: 1, 100)_
- **Volume** *(Number)* — The volume of the sound. _(default: 1.0; slider: 0.0, 1.0)_
- **Pitch** *(Number)* — The pitch of the sound. _(default: 1.0; slider: 0.5, 2.0)_
- **Sound to play (pick one)** *(Sound list)* — The sound to play. Just pick one.
- **Enable Alarms for BeingUpdatedChunks** *(Toggle)* — rings alarms when BeingUpdatedChunks detected _(default: false)_
- **Amount Of Rings** *(Number)* — How many times the alarm will ring when BeingUpdatedChunks detected. _(default: 1; min: 1; slider: 1, 10)_
- **Delay Between Rings (ticks)** *(Number)* — The delay between rings (in ticks). _(default: 20; min: 1; slider: 1, 100)_
- **Volume** *(Number)* — The volume of the sound. _(default: 1.0; slider: 0.0, 1.0)_
- **Pitch** *(Number)* — The pitch of the sound. _(default: 1.0; slider: 0.5, 2.0)_
- **Sound to play (pick one)** *(Sound list)* — The sound to play. Just pick one.
- **Enable Alarms for OldVersionChunks** *(Toggle)* — rings alarms when OldVersionChunks detected _(default: false)_
- **Amount Of Rings** *(Number)* — How many times the alarm will ring when OldVersionChunks detected. _(default: 1; min: 1; slider: 1, 10)_
- **Delay Between Rings (ticks)** *(Number)* — The delay between rings (in ticks). _(default: 20; min: 1; slider: 1, 100)_
- **Volume** *(Number)* — The volume of the sound. _(default: 1.0; slider: 0.0, 1.0)_
- **Pitch** *(Number)* — The pitch of the sound. _(default: 1.0; slider: 0.5, 2.0)_
- **Sound to play (pick one)** *(Sound list)* — The sound to play. Just pick one.
- **Enable Alarms for BlockExploitChunks** *(Toggle)* — rings alarms when BlockExploitChunks detected _(default: false)_
- **Amount Of Rings** *(Number)* — How many times the alarm will ring when BlockExploitChunks detected. _(default: 1; min: 1; slider: 1, 10)_
- **Delay Between Rings (ticks)** *(Number)* — The delay between rings (in ticks). _(default: 20; min: 1; slider: 1, 100)_
- **Volume** *(Number)* — The volume of the sound. _(default: 1.0; slider: 0.0, 1.0)_
- **Pitch** *(Number)* — The pitch of the sound. _(default: 1.0; slider: 0.5, 2.0)_
- **Sound to play (pick one)** *(Sound list)* — The sound to play. Just pick one.

</details>


<details>
<summary><strong>Render</strong></summary>

- **Render-Distance(Chunks)** *(Number)* — How many chunks from the character to render the detected chunks. _(default: 128; min: 6; slider: 6,128)_
- **render-height** *(Number)* — The height at which new chunks will be rendered _(default: 0; slider: -112,319)_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **new-chunks-side-color** *(Color)* — Color of the chunks that are completely new.
- **BlockExploitChunks-side-color** *(Color)* — MAY POSSIBLY BE OLD. Color of the chunks that have been triggered via block ticking packets
- **old-chunks-side-color** *(Color)* — Color of the chunks that have been loaded before.
- **being-updated-chunks-side-color** *(Color)* — Color of the chunks that haven't been explored since versions <=1.17.
- **old-version-chunks-side-color** *(Color)* — Color of the chunks that have been loaded before in old versions.
- **new-chunks-line-color** *(Color)* — Color of the chunks that are completely new.
- **BlockExploitChunks-line-color** *(Color)* — MAY POSSIBLY BE OLD. Color of the chunks that have been triggered via block ticking packets
- **old-chunks-line-color** *(Color)* — Color of the chunks that have been loaded before.
- **being-updated-chunks-line-color** *(Color)* — Color of the chunks that haven't been explored since versions <=1.17.
- **old-version-chunks-line-color** *(Color)* — Color of the chunks that have been loaded before in old versions.

</details>

[Back to top](#trouserhunting)

---

## NoSpawnerDetector

Detects Structures and also their lack of mob spawner.

<details>
<summary><strong>General</strong></summary>

- **Chat feedback** *(Toggle)* — Display info about Structure in chat. _(default: true)_
- **DisplayCoords** *(Toggle)* — Displays coords of Structure in chat. _(default: true)_

</details>


<details>
<summary><strong>Location Toggles</strong></summary>

- **Enable Dungeon** *(Toggle)* — Enable detection for dungeons. _(default: true)_
- **No Spawner Detection (Dungeon)** *(Toggle)* — Only display dungeons if NO spawner. _(default: true)_
- **Chest Detection** *(Toggle)* — Only detect dungeons with chests. _(default: true)_
- **Enable Mineshaft** *(Toggle)* — Enable detection for Mineshaft spawners. _(default: true)_
- **No Spawner Detection (Mineshaft)** *(Toggle)* — Only display Mineshaft spawner locations if NO spawner. _(default: true)_

</details>


<details>
<summary><strong>Render</strong></summary>

- **Render-Distance(Chunks)** *(Number)* — How many chunks from the character to render the detected Structure. _(default: 32; min: 6; slider: 6,1024)_
- **RemoveOutsideRenderDistance** *(Toggle)* — Removes the cached block positions when they leave the defined render distance. _(default: true)_
- **Tracers** *(Toggle)* — Show tracers to the Structure. _(default: true)_
- **Tracer to nearest Structure Only** *(Toggle)* — Show only one tracer to the nearest Structure. _(default: false)_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **structure-side-color** *(Color)* — Color of the structure indicator.
- **structure-line-color** *(Color)* — Color of the structure indicator.

</details>


<details>
<summary><strong>Location Logs</strong> — 1 setting</summary>

- **Enable Location Logging** *(Toggle)* — Logs the locations of detected structures to a csv file as well as a table in this options menu. _(default: false)_

</details>

[Back to top](#trouserhunting)

---

## OnlinePlayerActivityDetector

Detects if an online player is still nearby if there are blocks missing from a BlockState palette and your render distances are overlapping.

<details>
<summary><strong>General</strong> — 1 setting</summary>

- **RemoveOutsideRenderDistance** *(Toggle)* — Removes the cached chunks when they leave the defined render distance. _(default: true)_

</details>


<details>
<summary><strong>There may be false positive detection near NewChunks.</strong></summary>

- **Detect Removed Ore Blocks** *(Toggle)* — Detects ores that were mined at the cost of some false positives near New Chunks. _(default: true)_
- **OVERWORLD False Positive blocks** *(Block list)* — Exclude these blocks from the detection.
- **NETHER False Positive blocks** *(Block list)* — Exclude these blocks from the detection.
- **END False Positive blocks** *(Block list)* — Exclude these blocks from the detection.

</details>


<details>
<summary><strong>Render</strong></summary>

- **Render-Distance(Chunks)** *(Number)* — How many chunks from the character to render the detected chunks. _(default: 32; min: 6; slider: 6,1024)_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **side-color** *(Color)* — Color of the chunks.
- **line-color** *(Color)* — Color of the chunks.

</details>

[Back to top](#trouserhunting)

---

## PortalPatternFinder

Scans for the shapes of broken/removed Nether Portals within the cave air blocks found in caves and underground structures in 1.13+ chunks. **May be useful for finding portal skips in the Nether**

<details>
<summary><strong>General</strong></summary>

- **DisplayCoords** *(Toggle)* — Displays coords of portal patterns in chat. _(default: true)_
- **ignore-corner-blocks** *(Toggle)* — Also matches portal patterns that are missing the corner blocks. _(default: true)_
- **False Positive Removal** *(Toggle)* — Removes false positives in relation to the air above and below the portal pattern. _(default: true)_
- **Non-Air Percent** *(Number)* — What percentage of the blocks in the portal shape can be non-air. _(default: 20; min: 0; slider: 0, 100)_
- **Adjacent Air Percent** *(Number)* — What percentage of the blocks in the portal shape that is allowed to have air blocks adjacent to it. _(default: 15; min: 0; slider: 0,100)_
- **Portal Width** *(Number)* — finds portals that are up to this large _(default: 5; min: 4; slider: 4,8)_
- **Portal Height** *(Number)* — finds portals that are up to this large _(default: 5; min: 5; slider: 5,8)_

</details>


<details>
<summary><strong>Render</strong></summary>

- **RemoveOutsideRenderDistance** *(Toggle)* — Removes the cached portal patterns when they leave render distance. _(default: true)_
- **Render-Distance(Chunks)** *(Number)* — How many chunks from the character to render the portal patterns. _(default: 32; min: 6; slider: 6,1024)_
- **Tracers** *(Toggle)* — Show tracers to the portal patterns. _(default: true)_
- **Tracer to nearest Portal Only** *(Toggle)* — Show only one tracer to the nearest portal pattern. _(default: false)_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **possible-portal-side-color** *(Color)* — Color of possible portal locations.
- **possible-portal-line-color** *(Color)* — Color of possible portal locations.

</details>


<details>
<summary><strong>Location Logs</strong> — 1 setting</summary>

- **Enable Location Logging** *(Toggle)* — Logs the locations of detected spawners to a csv file as well as a table in this options menu. _(default: false)_

</details>

[Back to top](#trouserhunting)

---

## PotESP

Finds the dank pots... In Minecraft (Locates decorated pots with un-natural items in them)

<details>
<summary><strong>General</strong></summary>

- **Extra Message** *(Toggle)* — Toggle the message reminding you about pots. _(default: true)_
- **Display Coords** *(Toggle)* — Displays coords of activated spawners in chat. _(default: true)_
- **Junk Items** *(Item list)* — Select the items to no look for. Decorated pots containing these items will not be highlighted.

</details>


<details>
<summary><strong>Render</strong></summary>

- **Render-Distance(Chunks)** *(Number)* — How many chunks from the character to render the detected pots. _(default: 32; min: 6; slider: 6,1024)_
- **RemoveOutsideRenderDistance** *(Toggle)* — Removes the cached pots when they leave the defined render distance. _(default: true)_
- **Tracers** *(Toggle)* — Show tracers to the pots. _(default: true)_
- **Tracer to nearest Pot Only** *(Toggle)* — Show only one tracer to the nearest pot. _(default: false)_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _(default: ShapeMode.Both)_
- **pot-side-color** *(Color)* — Color of the dank pot.
- **pot-line-color** *(Color)* — Color of the dank pot.

</details>

[Back to top](#trouserhunting)

---

## WaypointCoordExploit

Triangulate player locations with the new waypoint system introduced in Minecraft 1.21.6.

<details>
<summary><strong>General</strong></summary>

- **output-mode** *(Dropdown)* — How to display triangulated positions. _(default: OutputMode.CHAT)_
- **create-waypoints** *(Toggle)* — Create Meteor waypoints for triangulated player positions. _(default: true)_
- **Minimum sample delta (degrees)** *(Number)* — The minimum delta required between packet samples for an output. _(default: 1; slider: 0,360)_
- **Minimum move distance** *(Number)* — Minimum distance you must move to record a new sample. _(default: 20; slider: 0, 100)_

</details>

[Back to top](#trouserhunting)

---
