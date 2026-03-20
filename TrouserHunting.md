# TrouserHunting

> [[Home]] · [[TrouserStreak]] · [[TrouserHunting]] · [[TrouserOP-Creative|TrouserOP/Creative]] · [[Commands]]

This page matches the **TrouserHunting** category in the Meteor Client modules menu.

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

## ActivatedSpawnerDetector

Detects if a player was ever near a spawner or trial spawner block. (Credits to etianl :D)

---

## AdvancedItemESP

Detects any individual item you are searching for. (Made based on the MobGearESP module made by [windoid](https://github.com/windoid))

---

## BaseFinder

Automatically detects if un-natural things are in a chunk by checking every block and entity. (Credits to etianl :D, and to Meteor-Rejects for some code from newchunks.)

- The Blocks Lists have been tuned to reduce any false positives while throwing the maximum amount of "good" results for builds. Adjust if you feel you need to.
- The Number of Blocks to Find options is the total amount any of the blocks from one of the lists to find before throwing a base coord.

---

## CaveDisturbanceDetector

Scans for single air blocks within the cave air blocks found in caves and underground structures in 1.13+ chunks. (Credits to etianl :D)

---

## CollectibleESP

Highlights collectible items in item frames and banners! (Credits to [xqyet](https://github.com/xqyet), modified by etianl)

---

## Hole/Tunnel/StairsESP

Detects 1x1 holes going straight down, horizontal tunnels, and staircase tunnels. (Thank you to Meteor Client for some code from TunnelESP)

---

## MobGearESP

ESP Module that highlights mobs likely wearing player gear. (Thank you to [windoid](https://github.com/windoid) for this!)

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

---

## NoSpawnerDetector

Detect Dungeons and Mineshafts which have had their spawners removed. (Credits to etianl :D)

---

## OnlinePlayerActivityDetector

Detects if an online player is nearby if there are blocks missing from a BlockState palette and your render distances are overlapping. It can detect players that are outside of render distance. (Credits to etianl :D)

---

## PortalPatternFinder

Scans for the imprints of Nether Portals within the cave air blocks found in caves and underground structures in 1.13+ chunks. **May be useful for finding portal skips in the Nether**. (Credits to etianl :D)

---

## PotESP

Detects Decorated Pots with un-natural contents. (Credits to etianl :D)

---

## WaypointCoordExploit

Triangulate player locations with the new waypoint system introduced in Minecraft 1.21.6. Walk perpendicular to the waypoint a bit to get the coordinate. There is also a hud element that you can use to display the coordinates. (Credits to etianl :D)

---