# TrouserStreak

> [[Home]] · [[TrouserStreak]] · [[TrouserHunting]] · [[TrouserOP-Creative|TrouserOP/Creative]] · [[Commands]]

This page covers the **TrouserStreak** category from the Meteor Client modules menu.

Module descriptions and setting descriptions are pulled from the source where they exist.
Setting kinds are shown as they appear in practice: toggle, number, dropdown, text, lists, and so on.

## Index

- [1.17InventoryDupe](#117inventorydupe) — no exposed settings
- [Aim Bot](#aim-bot) — 3 settings
- [AnHero](#anhero) — 3 settings
- [AttributeSwap](#attributeswap) — 5 settings
- [Auto Wither](#auto-wither) — 8 settings
- [auto-drop](#auto-drop) — 3 settings
- [auto-tnt](#auto-tnt) — 3 settings
- [AutoLavaCaster](#autolavacaster) — 22 settings
- [AutoMountain](#automountain) — 29 settings
- [AutoStaircase](#autostaircase) — 3 settings
- [Better-auto-sign](#better-auto-sign) — 28 settings
- [betterScaffold](#betterscaffold) — 18 settings
- [BlockList#MineCommand](#blocklistminecommand) — 4 settings
- [boat-noclip](#boat-noclip) — 7 settings
- [BoatKill](#boatkill) — 1 setting
- [Book-And-Quill-Dupe](#book-and-quill-dupe) — 3 settings
- [BungeeSpoofer](#bungeespoofer) — 1 setting
- [crossbow-machine-gun](#crossbow-machine-gun) — 2 settings
- [FlightAntikick](#flightantikick) — 2 settings
- [FreeBoatRide](#freeboatride) — 3 settings
- [infinite-reach](#infinite-reach) — 21 settings
- [InfiniteElytra](#infiniteelytra) — 4 settings
- [InfiniteTools](#infinitetools) — 5 settings
- [InstaMineNuker](#instaminenuker) — 15 settings
- [InstaSafetyBox](#instasafetybox) — 12 settings
- [ItemTractorBeam](#itemtractorbeam) — 1 setting
- [KnockBackModifier](#knockbackmodifier) — 1 setting
- [lava-aura](#lava-aura) — 22 settings
- [LecternCrash](#lecterncrash) — no exposed settings
- [MaceKill](#macekill) — 10 settings
- [multi-use](#multi-use) — 1 setting
- [packet-delay](#packet-delay) — 4 settings
- [PlayerAlarms](#playeralarms) — 17 settings
- [PortalGodMode](#portalgodmode) — no exposed settings
- [projectile-teleport](#projectile-teleport) — 13 settings
- [ProjectileLauncher](#projectilelauncher) — 17 settings
- [RedstoneNuker](#redstonenuker) — 26 settings
- [RemoteEnderChest](#remoteenderchest) — 7 settings
- [shulker-dupe](#shulker-dupe) — 1 setting
- [SpearKill](#spearkill) — 19 settings
- [StatsHud](#statshud) — 34 settings
- [Storage-Looter](#storage-looter) — 31 settings
- [SuperInstaMine](#superinstamine) — 13 settings
- [teleport](#teleport) — 9 settings
- [TPAura](#tpaura) — 16 settings
- [TPFly](#tpfly) — 11 settings
- [TrailMaker](#trailmaker) — 5 settings
- [TrouserBuild](#trouserbuild) — 10 settings

---

## 1.17InventoryDupe

InventoryDupe only works on servers with the version 1.17. (Not any version after or before.)

No exposed settings were found in this module.


[Back to top](#trouserstreak)

---

## Aim Bot

Locks onto the targeted entity while the module is on.

**Settings groups:** General: 3

<details>
<summary><strong>General</strong> — 3 settings</summary>

- **TargetOnlyPlayers** *(Toggle)* — Only lock onto Player entities. False only targets LivingEntity. _( default: false )_
- **Seek Target** *(Toggle)* — Waits until you have crosshair on a target to lock on. _( default: true )_
- **Targeting range** *(Number)* — How far in blocks that targeting is allowed. _( default: 256; min: 0; slider: 0,512 )_

</details>


[Back to top](#trouserstreak)

---

## AnHero

Become An Hero!

**Settings groups:** General: 3

<details>
<summary><strong>General</strong> — 3 settings</summary>

- **Hero Multiplier** *(Number)* — The multiplier value for how fast to become an hero. _( default: 1; min: 0; slider: 0.5,10 )_
- **SendAMessage** *(Toggle)* — Sends a message before you become an hero. _( default: false )_
- **TheMessage** *(Text)* — What is said before you become an hero. _( default: "I Regret Nothing." )_

</details>


[Back to top](#trouserstreak)

---

## AttributeSwap

Swaps attributes of the main hand item with the target slot on attack

**Settings groups:** General: 5

<details>
<summary><strong>General</strong> — 5 settings</summary>

- **shield-breaker** *(Toggle)* — Swap to an axe from your hotbar when attacking to disable the shield of someone who is blocking. _( default: false )_
- **Shield Breaker No Swap** *(Toggle)* — Do not attribute swap to another item after shield is broken _( default: false )_
- **target-slot** *(Number)* — The hotbar slot to swap to when attacking. _( default: 1; min: 1; slider: 1, 9 )_
- **swap-back** *(Toggle)* — Swap back to the original slot after a short delay. _( default: true )_
- **swap-back-delay** *(Number)* — Delay in ticks before swapping back to the previous slot. _( default: 1; min: 1; slider: 1, 20 )_

</details>


[Back to top](#trouserstreak)

---

## Auto Wither

Automatically builds a wither.

**Settings groups:** sgGeneral: 4, sgVisuals: 2, sgColors: 2

<details>
<summary><strong>sgGeneral</strong> — 4 settings</summary>

- **Air Place** *(Toggle)* — Allow air placing. _( default: true )_
- **Center Skull** *(Toggle)* — Place the skull in the center of the wither. _( default: true )_
- **Lock Rotation** *(Toggle)* — Locks the rotation of the wither. _( default: false )_
- **Direction** *(Dropdown)* — The direction to be locked to (North means the withers arms will be west-east) _( default: CardinalDirection.North )_

</details>


<details>
<summary><strong>sgVisuals</strong> — 2 settings</summary>

- **Preview** *(Toggle)* — If the blocks should be rendered _( default: true )_
- **Swing** *(Toggle)* — Swing hand. _( default: true )_

</details>


<details>
<summary><strong>sgColors</strong> — 2 settings</summary>

- **preview-color** *(Color)* — fill color for the preview.
- **preview-outline-color** *(Color)* — outline color for the preview.

</details>


[Back to top](#trouserstreak)

---

## auto-drop

Drops the stack in your selected slot automatically

**Settings groups:** General: 3

<details>
<summary><strong>General</strong> — 3 settings</summary>

- **No Throw Tools** *(Toggle)* — No Throw tools _( default: false )_
- **SpecifySlotToDrop** *(Toggle)* — Specifies the slot to drop. _( default: false )_
- **DrotSlot#** *(Number)* — Drops this Slot if items are in it. _( default: 1; min: 1; max: 9; slider: 1,9 )_

</details>


[Back to top](#trouserstreak)

---

## auto-tnt

Automatically ignites placed TNT with optional tick delay.

**Settings groups:** General: 3

<details>
<summary><strong>General</strong> — 3 settings</summary>

- **use-tick-delay** *(Toggle)* — Waits a configurable number of ticks before igniting each TNT. _( default: false )_
- **tick-delay** *(Number)* — Delay in ticks before igniting TNT. _( default: 5; min: 1; slider: 1, 40 )_
- **Reach (blocks)** *(Number)* — Tnt must still be within this range to attempt lighting _( default: 5.5; min: 1; slider: 1, 10 )_

</details>


[Back to top](#trouserstreak)

---

## AutoLavaCaster

Make Layers of Cobble on your Stairs! Aim at the top of the block you want to lava on.

**Settings groups:** Timer Settings: 7, General: 4, Build Options: 7, Render: 4

<details>
<summary><strong>Timer Settings</strong> — 7 settings</summary>

- **EstimateLavaTimer** *(Toggle)* — ChooseBottomY mode estimates time based stairs going down to the Y level you set in the timer options from your position. _( default: true )_
- **Timer Estimation Mode** *(Dropdown)* — FortyFiveDegreeStairs estimates based on 45degree stairs down to sealevel(Y63), or down to Y-60 if you are below Y64. Other two options are self-explanatory. _( default: Modes.UseLastMountain )_
- **BottomYofStairs** *(Number)* — The lowest Y level of your staircase. _( default: 128; slider: -64, 320 )_
- **LavaTimerInSeconds** *(Number)* — The amount of time to let lava flow, in seconds. Use the .lavacalc Command to get a suggested time. Based on 20ticks/second. _( default: 120; min: 10; slider: 15, 900 )_
- **WaterPlaceDelayInTicks** *(Number)* — The amount of time to delay water placement, in ticks. _( default: 65; min: 1; slider: 60, 200 )_
- **PickupWaterDelayInTicks** *(Number)* — The amount of time to delay picking up water, in ticks. _( default: 30; min: 1; slider: 20, 100 )_
- **WaterPlaceDelayAFTERStyleChange** *(Number)* — The amount of time to delay water placement, in ticks. _( default: 115; min: 1; slider: 60, 200 )_

</details>


<details>
<summary><strong>General</strong> — 4 settings</summary>

- **AutoPosition** *(Toggle)* — Positions you automatically for casting when you are not standing on a block already. May not work correctly in caves. _( default: false )_
- **SneakWhenActive** *(Toggle)* — Holds sneak key to help you reach the top block of your Staircase. _( default: true )_
- **YourReach** *(Number)* — Your Reach, in blocks. Maybe turn it down if not using the Reach module. _( default: 4.6 )_
- **ResetLowestBlockOnDEACTIVATE** *(Toggle)* — CHECK for proper timings for UseLastMountain timing mode when NOT clicking to pause with AutoMountain. _( default: false )_

</details>


<details>
<summary><strong>Build Options</strong> — 7 settings</summary>

- **IncreaseYlevelPerLayer** *(Toggle)* — Increase Y+1 per flow cycle. Keep Blocks in your hotbar for it to work. _( default: true )_
- **Blocks to not use** *(Block list)* — Do not use these blocks for mountains.
- **SwitchBuildStyletoPlusSign** *(Toggle)* — Switches build style to increase flow _( default: true )_
- **LayersUntilSwitchBuildStyle** *(Number)* — How many layers until a plus sign is placed to help flow. _( default: 2; min: 0; slider: 0,4 )_
- **LayersUntilStop** *(Number)* — How many layers until the bot stops. _( default: 4; min: 1; slider: 1,100 )_
- **Stop at Y level** *(Number)* — Halts bot when you reach this Y level _( default: 319; slider: -63,319 )_
- **MountainsOfLava** *(Toggle)* — Leaves Lava as the last layer on your Mountain, for added danger when the noobs log back in. _( default: false )_

</details>


<details>
<summary><strong>Render</strong> — 4 settings</summary>

- **render** *(Toggle)* — Renders a block overlay where the next stair will be placed. _( default: true )_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _( default: ShapeMode.Both )_
- **side-color** *(Color)* — The color of the sides of the blocks being rendered.
- **line-color** *(Color)* — The color of the lines of the blocks being rendered.

</details>


[Back to top](#trouserstreak)

---

## AutoMountain

Make Mountains!

**Settings groups:** General: 8, Build Options: 6, Timings: 8, Render: 7

<details>
<summary><strong>General</strong> — 8 settings</summary>

- **Blocks to not use** *(Block list)* — Do not use these blocks for mountains.
- **MountainMakerBot** *(Toggle)* — Starts casting on your stairs with AutoLavaCaster when you reach your build limit. Not intended for use in a closed in space. _( default: false )_
- **MouseTurn** *(Toggle)* — Changes building direction based on your looking direction _( default: true )_
- **Start Paused** *(Toggle)* — AutoMountain is Paused when module activated, for more control. _( default: true )_
- **SwapStackonRunOut** *(Toggle)* — Swaps to another stack of blocks in your hotbar when you run out _( default: true )_
- **Pause On Swap (ticks)** *(Number)* — Pause for this many ticks when a stack runs out of blocks and you are swapping to the next. _( default: 3; min: 1; slider: 1, 60 )_
- **Disable On Disconnect** *(Toggle)* — Toggles the Module off when you disconnect. _( default: false )_
- **ResetLowestBlockOnACTIVATE** *(Toggle)* — UNCHECK for proper timings for AutoLavaCaster's UseLastLowestBlockfromAutoMountain timing mode if NOT clicking to pause. LOWEST BLOCK ONLY RESET IF AutoLavaCaster is used or button here is pressed. _( default: true )_

</details>


<details>
<summary><strong>Build Options</strong> — 6 settings</summary>

- **OnDemandSpacing** *(Number)* — Amount of space in blocks between stairs when pressing jumpKey. _( default: 1; min: 1; max: 2 )_
- **Mountain Height** *(Number)* — Builds stairs up to this many blocks from your starting Y level _( default: 30; slider: 3, 380 )_
- **UpwardBuildLimit** *(Number)* — sets the Y level at which the stairs stop going up _( default: 318; slider: -64, 318 )_
- **DownwardBuildLimit** *(Number)* — sets the Y level at which the stairs stop going down _( default: -64; slider: -64, 318 )_
- **InvertDir@UpwardLimitOrCeiling** *(Toggle)* — Inverts Direction from up to down, shortly before you reach your set limit or a ceiling. _( default: false )_
- **InvertDir@DownwardLimitOrFloor** *(Toggle)* — Inverts Direction from down to up, shortly before you reach your set limit or a floor. _( default: false )_

</details>


<details>
<summary><strong>Timings</strong> — 8 settings</summary>

- **TimerMultiplier** *(Number)* — The multiplier value for Timer. _( default: 1; slider: 0.1, 10 )_
- **PlacementTickDelay** *(Number)* — Delay block placement to slow down the builder. _( default: 1; min: 1; slider: 1, 10 )_
- **DiagonalSwitchDelay** *(Number)* — Delays switching direction by this many ticks when building diagonally. _( default: 1; slider: 1,10 )_
- **PauseBasedAntiKick** *(Toggle)* — Helps if you're flying, or sending too many packets. _( default: false )_
- **PauseForThisAmountOfTicks** *(Number)* — The amount of delay in ticks, when pausing. Useful if you're flying, or sending too many packets. _( default: 5; slider: 0, 100 )_
- **TicksBetweenPause** *(Number)* — The amount of delay, in ticks, between pauses. _( default: 20; slider: 1, 200 )_
- **Pause if Server Lagging** *(Toggle)* — Pause Builder if server is lagging _( default: true )_
- **How many seconds until pause** *(Number)* — Pause Builder if server is lagging for this many seconds. _( default: 1; min: 0; slider: 0, 10 )_

</details>


<details>
<summary><strong>Render</strong> — 7 settings</summary>

- **render** *(Toggle)* — Renders a block overlay where the next stair will be placed. _( default: true )_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _( default: ShapeMode.Both )_
- **side-color** *(Color)* — The color of the sides of the blocks being rendered.
- **line-color** *(Color)* — The color of the lines of the blocks being rendered.
- **render highest/lowest block** *(Toggle)* — Renders a block overlay where the highest and lowest blocks are. These positions are used for AutoLavacaster timing calculations. _( default: false )_
- **high/low-block-side-color** *(Color)* — The color of the sides of the blocks being rendered.
- **high/low-block-line-color** *(Color)* — The color of the lines of the blocks being rendered.

</details>


[Back to top](#trouserstreak)

---

## AutoStaircase

Make stairs!

**Settings groups:** General: 3

<details>
<summary><strong>General</strong> — 3 settings</summary>

- **ViewAngle** *(Number)* — Angle of your view _( default: 1; min: 0.1 )_
- **Build Limit** *(Number)* — sets the height at which the stairs stop _( default: 319; slider: -64, 319 )_
- **Timer** *(Number)* — The multiplier value for Staircase speed. _( default: 1; min: 1 )_

</details>


[Back to top](#trouserstreak)

---

## Better-auto-sign

Automatically writes signs and can dye them as well. Credits to MeteorTweaks.

**Settings groups:** Auto Place: 3, sgExtra: 5, sgSign: 8, sgHang: 8, sgSignAura: 4

<details>
<summary><strong>Auto Place</strong> — 3 settings</summary>

- **auto-place** *(Toggle)* — Places a sign on the last block you placed or interacted with. _( default: false )_
- **place-delay** *(Number)* — Delay between sign placements in ticks. _( default: 0; min: 0 )_
- **do-not-place-these-signs** *(Item list)* — Which signs to NOT use when auto-placing.

</details>


<details>
<summary><strong>sgExtra</strong> — 5 settings</summary>

- **both-sides** *(Toggle)* — Write on the rear of the signs as well. _( default: true )_
- **Different Text On Rear** *(Toggle)* — Writes different text on the rear of the sign. _( default: false )_
- **auto-dye** *(Toggle)* — Dye signs that you place _( default: false )_
- **dye-colors** *(Item list)* — What color dyes to dye the sign with.
- **auto-glow** *(Toggle)* — Makes your signs glow _( default: false )_

</details>


<details>
<summary><strong>sgSign</strong> — 8 settings</summary>

- **line-one** *(Text)* — What to put on the first line of the sign. _( default: "Steve" )_
- **line-two** *(Text)* — What to put on the second line of the sign. _( default: "did" )_
- **line-three** *(Text)* — What to put on the third line of the sign. _( default: "nothing" )_
- **line-four** *(Text)* — What to put on the fourth line of the sign. _( default: "wrong." )_
- **rear-line-one** *(Text)* — What to put on the first line of the sign. _( default: "WATCH" )_
- **rear-line-two** *(Text)* — What to put on the second line of the sign. _( default: "MOUNTAINS" )_
- **rear-line-three** *(Text)* — What to put on the third line of the sign. _( default: "OF LAVA INC" )_
- **rear-line-four** *(Text)* — What to put on the fourth line of the sign. _( default: "ON YOUTUBE" )_

</details>


<details>
<summary><strong>sgHang</strong> — 8 settings</summary>

- **line-one** *(Text)* — What to put on the first line of the hanging sign. _( default: "Steve" )_
- **line-two** *(Text)* — What to put on the second line of the hanging sign. _( default: "did" )_
- **line-three** *(Text)* — What to put on the third line of the hanging sign. _( default: "nothing" )_
- **line-four** *(Text)* — What to put on the fourth line of the hanging sign. _( default: "wrong." )_
- **rear-line-one** *(Text)* — What to put on the first line of the hanging sign. _( default: "WATCH" )_
- **rear-line-two** *(Text)* — What to put on the second line of the hanging sign. _( default: "MOUNTAINS" )_
- **rear-line-three** *(Text)* — What to put on the third line of the hanging sign. _( default: "OF LAVA INC" )_
- **rear-line-four** *(Text)* — What to put on the fourth line of the hanging sign. _( default: "ON YOUTUBE" )_

</details>


<details>
<summary><strong>sgSignAura</strong> — 4 settings</summary>

- **sign-aura** *(Toggle)* — Automatically edits signs for you _( default: false )_
- **sign-aura-rotate** *(Toggle)* — Rotates to signs _( default: true )_
- **sign-aura-range** *(Number)* — The interact range _( default: 4; min: 0; max: 6; slider: 0,6 )_
- **sign-aura-delay** *(Number)* — Delay between editing signs, in ticks _( default: 5 )_

</details>


[Back to top](#trouserstreak)

---

## betterScaffold

Automatically places blocks under you. Credits to MeteorTweaks.

**Settings groups:** General: 15, Render: 3

<details>
<summary><strong>General</strong> — 15 settings</summary>

- **blocks** *(Block list)* — Selected blocks. _( default: Blocks.TNT )_
- **blocks-filter** *(Dropdown)* — How to use the block list setting _( default: ListMode.Whitelist )_
- **Placement Mode** *(Dropdown)* — Where the blocks go. _( default: PlaceMode.BelowFeet )_
- **Keep Y** *(Toggle)* — Only places at the Y level you are at when enabling the module. _( default: false )_
- **Keep Y Reach** *(Number)* — How far to attempt to place blocks from the character. _( default: 6; min: 0 )_
- **fast-tower** *(Toggle)* — Whether or not to scaffold upwards faster. _( default: false )_
- **swing** *(Toggle)* — Renders your client-side swing. _( default: false )_
- **auto-switch** *(Toggle)* — Automatically swaps to a block before placing. _( default: true )_
- **rotate** *(Toggle)* — Rotates towards the blocks being placed. _( default: true )_
- **air-place** *(Toggle)* — Allow air place. _( default: true )_
- **closest-block-range** *(Number)* — How far can scaffold place blocks. _( default: 4; min: 0 )_
- **on-surface** *(Toggle)* — Places horizontal and vertical blocks when already standing on a block. _( default: true )_
- **horizontal-radius** *(Number)* — How far scaffold should place blocks horizontally. _( default: 1; min: 1 )_
- **vertical-radius** *(Number)* — How far scaffold should place blocks vertically. _( default: 1; min: 1 )_
- **distance-above-head** *(Number)* — How far scaffold should place blocks from the player's head. _( default: 2; min: 1 )_

</details>


<details>
<summary><strong>Render</strong> — 3 settings</summary>

- **shape-mode** *(Dropdown)* — How the shapes are rendered. _( default: ShapeMode.Both )_
- **side-color** *(Color)* — The side color of the target block rendering.
- **line-color** *(Color)* — The line color of the target block rendering.

</details>


[Back to top](#trouserstreak)

---

## BlockList#MineCommand

Adds a custom #mine command to your message history containing all the blocks in the blocklist that are in the chunk you are in. Press T then up arrow, then ENTER key to execute the command. BETTER CHAT module is recommended for infinitely long commands.

**Settings groups:** General: 2, Blocks To Mine: 2

<details>
<summary><strong>General</strong> — 2 settings</summary>

- **Unnatural Blocks or Custom Blocklist** *(Dropdown)* — Blocklists. _( default: Modes.UnnaturalBlocks )_
- **Block Scan Range (vertical)** *(Number)* — How far from the player's Y level to scan for matching blocks in the list. (Will only scan within the game's ) _( default: 30; min: 1; slider: 0, 384 )_

</details>


<details>
<summary><strong>Blocks To Mine</strong> — 2 settings</summary>

- **Unnatural Blocks)** *(Block list)* — Blocks to add to the #mine command. These blocks never spawn naturally. Edit as needed.
- **Custom Block List** *(Block list)* — Edit as needed.

</details>


[Back to top](#trouserstreak)

---

## boat-noclip

Fly through anything using boats | Tested on 1.21.11 paper, might not work on older versions.

**Settings groups:** Speed: 4, Flight: 3

<details>
<summary><strong>Speed</strong> — 4 settings</summary>

- **speed** *(Toggle)* _( default: true )_
- **horizontal-speed** *(Number)* _( default: 10; min: 0 )_
- **horizontal-speed-inside-blocks** *(Number)* _( default: 5; min: 0 )_
- **vertical-speed** *(Number)* _( default: 6; min: 0 )_

</details>


<details>
<summary><strong>Flight</strong> — 3 settings</summary>

- **fall-speed** *(Number)* _( default: 0; min: 0 )_
- **anti-fly-kick** *(Toggle)* _( default: true )_
- **delay** *(Number)* _( default: 40; min: 1 )_

</details>


[Back to top](#trouserstreak)

---

## BoatKill

Kills people in a boat using funny packets. Patched in Minecraft 1.21.2

**Settings groups:** General: 1

<details>
<summary><strong>General</strong> — 1 setting</summary>

- **Height** *(Number)* — Height to use for boatKill _( default: 111; min: 1; slider: 1,200 )_

</details>


[Back to top](#trouserstreak)

---

## Book-And-Quill-Dupe

Overflows data in a book's title to cause dupes and chunk bans. Credits to Thorioum! Only works in servers up to version 1.21, or Vanilla 1.21.1.

**Settings groups:** Book And Quill Dupe works on server versions 1.20.6+: 3

<details>
<summary><strong>Book And Quill Dupe works on server versions 1.20.6+</strong> — 3 settings</summary>

- **Disable on Disconnect** *(Toggle)* — Disables module on disconnecting _( default: true )_
- **dont-toss-inventory** *(Toggle)* — Use if you don't want to empty your inventory and just want to kick people in radius. _( default: false )_
- **create-chunk-ban** *(Toggle)* — Tosses the cursed book on the ground. _( default: false )_

</details>


[Back to top](#trouserstreak)

---

## BungeeSpoofer

Allows you to join servers with an exposed bungeecord backend. ONLY ENABLE THIS IF YOU ACTUALLY WANT TO JOIN A BUNGEESPOOFABLE SERVER!

**Settings groups:** Credits to DAMcraft, maker of ServerSeeker.: 1

<details>
<summary><strong>Credits to DAMcraft, maker of ServerSeeker.</strong> — 1 setting</summary>

- **spoofed-address** *(Text)* — The spoofed IP address that will be sent to the server. _( default: "127.0.0.1" )_

</details>


[Back to top](#trouserstreak)

---

## crossbow-machine-gun

Turns your crossbow into a machine gun. Hold right click to activate! Thank you to agreed!

**Settings groups:** General: 2

<details>
<summary><strong>General</strong> — 2 settings</summary>

- **delay** *(Number)* — Delay between shots (in ticks) _( default: 0; min: 0 )_
- **correct-sequence** *(Toggle)* — Use correct sequence. _( default: true )_

</details>


[Back to top](#trouserstreak)

---

## FlightAntikick

Moves you down. Only made because Meteor still missing normal mode antikick.

**Settings groups:** General: 2

<details>
<summary><strong>General</strong> — 2 settings</summary>

- **delay** *(Number)* — The amount of delay, in ticks, between movements _( default: 20; slider: 0, 60 )_
- **off-time** *(Number)* — The amount of delay, in ticks that you are moved down. _( default: 3; slider: 0, 200 )_

</details>


[Back to top](#trouserstreak)

---

## FreeBoatRide

Works on PAPER servers. Free boat rides for people! It will be fun I promise.

**Settings groups:** General: 3

<details>
<summary><strong>General</strong> — 3 settings</summary>

- **Come home after the ride** *(Toggle)* _( default: true )_
- **Boat Rides for Friends** *(Toggle)* _( default: true )_
- **Distance** *(Number)* _( default: 10; min: 1; slider: 1, 10 )_

</details>


[Back to top](#trouserstreak)

---

## infinite-reach

Gives you super long arms. Lets you Mace Smash at long range in Paper servers.

**Settings groups:** General: 12, Render: 6, Delay: 3

<details>
<summary><strong>General</strong> — 12 settings</summary>

- **swing arm** *(Toggle)* _( default: true )_
- **Home Teleport** *(Toggle)* — Brings you back home so you never knew you teleported. _( default: true )_
- **Compatibility Mode** *(Dropdown)* — Vanilla = 22 blocks reach, Paper = possible 99 blocks reach, able to send more packets _( default: Mode.Vanilla )_
- **Clip up** *(Toggle)* — Clips upward to do a Mace Smash and get around obstacles. There isn't enough packets for this in vanilla mode. _( default: true )_
- **# spam packets to send (VANILLA)** *(Number)* — How many packets to send before actual movements. _( default: 4; min: 1; slider: 1,5 )_
- **Max Distance (VANILLA)** *(Number)* — Maximum range. _( default: 22.0; min: 1.0; slider: 1.0,22.0 )_
- **# spam packets to send (PAPER)** *(Number)* — How many packets to send before actual movements. _( default: 7; min: 1; slider: 1,10 )_
- **Max Distance (PAPER)** *(Number)* — Maximum range. _( default: 59.0; min: 1.0; slider: 1.0,99.0 )_
- **Horizontal Offset** *(Number)* — How much to offset the player after teleports. _( default: 0.05; min: 0.01 )_
- **Y Offset** *(Number)* — How much to offset the player after teleports. _( default: 0.01; min: 0.01 )_
- **Only When Mace** *(Toggle)* — Only execute the reach attack if you are holding a mace and the target is not blocking. _( default: false )_
- **BoatNoclip skip collision check** *(Toggle)* — If BoatNoclip is on and you are in a boat skip collision checks for blocks. _( default: true )_

</details>


<details>
<summary><strong>Render</strong> — 6 settings</summary>

- **Render Entity Box** *(Toggle)* — Render Box around target Entity. _( default: true )_
- **entity-side-color** *(Color)*
- **entity-line-color** *(Color)*
- **Render Block Box** *(Toggle)* — Render Box around target Block. _( default: true )_
- **block-side-color** *(Color)*
- **block-line-color** *(Color)*

</details>


<details>
<summary><strong>Delay</strong> — 3 settings</summary>

- **mining-packet-delay** *(Number)* — Ticks between mining packets. _( default: 5; min: 1 )_
- **item-use-delay** *(Number)* — Ticks between item uses on blocks. _( default: 5; min: 1 )_
- **attack-delay** *(Number)* — Ticks between entity attacks. _( default: 5; min: 1 )_

</details>


[Back to top](#trouserstreak)

---

## InfiniteElytra

Automatically toggles Elytra on/off to conserve durability and auto-uses rockets maintaining flight.

**Settings groups:** General: 4

<details>
<summary><strong>General</strong> — 4 settings</summary>

- **elytra-on-ticks** *(Number)* — Number of ticks to keep Elytra equipped (on). _( default: 15; min: 1; slider: 1, 200 )_
- **elytra-off-ticks** *(Number)* — Number of ticks to keep Elytra unequipped (off). _( default: 2; min: 1; slider: 1, 200 )_
- **auto-fire-rockets** *(Toggle)* — Number of ticks between rocket fires. _( default: true )_
- **time-between-rockets** *(Number)* — Number of ticks between rocket fires. _( default: 40; min: 1; slider: 1, 200 )_

</details>


[Back to top](#trouserstreak)

---

## InfiniteTools

Swaps to a junk version of the same tool you are using to conserve durability of the good tool. Stone is recommended for junk tools. Supports Pickaxes, Axes, Shovels, Hoes, and Swords.

**Settings groups:** General: 5

<details>
<summary><strong>General</strong> — 5 settings</summary>

- **Swap to Weakest Tool** *(Toggle)* — Swaps to the weakest tool on your hotbar of the same variety as what you are using. _( default: true )_
- **target-slot** *(Number)* — The hotbar slot to swap to when breaking blocks. _( default: 1; min: 1; slider: 1, 9 )_
- **swap-back** *(Toggle)* — Swap back to the original slot after a short delay. _( default: true )_
- **swap-back-delay** *(Number)* — Delay in ticks before swapping back to the previous slot. _( default: 1; min: 1; slider: 1, 20 )_
- **No swap on these blocks** *(Block list)* — If mining these blocks do not swap tools.

</details>


[Back to top](#trouserstreak)

---

## InstaMineNuker

Sends packets to break blocks around you.

**Settings groups:** General: 12, Render: 3

<details>
<summary><strong>General</strong> — 12 settings</summary>

- **Break Mode** *(Dropdown)* — the shape of the breaking _( default: Modes.Sphere )_
- **Only break Instamineable blocks** *(Toggle)* — Only breaks the Instamineable blocks _( default: false )_
- **List Mode** *(Dropdown)* — Whether to break or not break the block list. _( default: listModes.blacklist )_
- **Blocks to Skip** *(Block list)* — Skips instamining this block.
- **Blocks to Break** *(Block list)* — Only instamine these blocks.
- **Sphere Range** *(Number)* — Your Range, in blocks. _( default: 5; slider: 1,5 )_
- **Box Range** *(Number)* — Your Range, in blocks. _( default: 4; slider: 1,4 )_
- **Don't break below feet** *(Toggle)* — Don't target blocks below feet _( default: true )_
- **delay** *(Number)* — Delay in ticks between breaking blocks. _( default: 0 )_
- **max-blocks-per-tick** *(Number)* — Maximum blocks to try to break per tick. _( default: 4; min: 1; slider: 1, 100 )_
- **Swing Hand** *(Toggle)* — Do or Do Not swing hand when instamining. _( default: true )_
- **rotate** *(Toggle)* — Faces the blocks being mined server side. _( default: true )_

</details>


<details>
<summary><strong>Render</strong> — 3 settings</summary>

- **nuke-block-mode** *(Dropdown)* — How the shapes for broken blocks are rendered. _( default: ShapeMode.Both )_
- **side-color** *(Color)* — The side color of the target block rendering.
- **line-color** *(Color)* — The line color of the target block rendering.

</details>


[Back to top](#trouserstreak)

---

## InstaSafetyBox

Makes you safe by building box.

**Settings groups:** General: 12

<details>
<summary><strong>General</strong> — 12 settings</summary>

- **mode** *(Dropdown)* — the shape of the safety box _( default: Modes.Sphere )_
- **Blocks to not use** *(Block list)* — Do not use these blocks for building.
- **Sphere Range** *(Number)* — Your Range, in blocks. _( default: 1; slider: 1,5 )_
- **Box Range** *(Number)* — Your Range, in blocks. _( default: 1; slider: 1,4 )_
- **Blocks per Tick** *(Number)* — How many blocks to place per tick. _( default: 4; slider: 1,10 )_
- **TickDelay** *(Number)* — Delays placement by this many ticks. _( default: 1; slider: 0, 10 )_
- **Rotate Player** *(Toggle)* — Rotates the player to the direction of the blocks being placed. _( default: true )_
- **Swing Arm** *(Toggle)* — Swings arm or not. _( default: true )_
- **Always choose hardest block** *(Toggle)* — Always chooses the hardest block even if you are already holding a valid block. _( default: true )_
- **Toggle on blocks placed** *(Toggle)* — Toggles module when all blocks have been attempted to be placed once. _( default: true )_
- **Center player** *(Toggle)* — Centers the player or not. _( default: true )_
- **Sneak on slabs** *(Toggle)* — Makes the player shorter so you can safety box properly when standing on a slab. _( default: true )_

</details>


[Back to top](#trouserstreak)

---

## ItemTractorBeam

Sucks up items from a very far distance using hunger points. Only works well for items on the same Y level. Only works in Vanilla.

**Settings groups:** General: 1

<details>
<summary><strong>General</strong> — 1 setting</summary>

- **Multiplier** *(Number)* — Higher values make success more likely at the cost of more hunger. _( default: 90; min: 1; slider: 1,150 )_

</details>


[Back to top](#trouserstreak)

---

## KnockBackModifier

Modifies the direction of the knockback that you inflict. Requires you to be sprinting or using a knockback enchanted item.

**Settings groups:** General: 1

<details>
<summary><strong>General</strong> — 1 setting</summary>

- **Direction** *(Dropdown)* — Direction of the Knockback that is inflicted _( default: directionMode.TowardSelf )_

</details>


[Back to top](#trouserstreak)

---

## lava-aura

Places lava buckets around you repeatedly.

**Settings groups:** General: 8, FIRE Options: 6, LAVA Options: 4, BurnEverything Options: 4

<details>
<summary><strong>General</strong> — 8 settings</summary>

- **mode** *(Dropdown)* — Selects the mode for placing around entities - Lava or Fire. _( default: Mode.LAVA )_
- **fire-mode** *(Dropdown)* — Selects the fire mode for placing fire - Flint and Steel or Fire Charge. _( default: FireMode.FLINT_AND_STEEL )_
- **entities** *(Entity list)* — Entities to Lava.
- **Lava/Burn Friends** *(Toggle)* — Lava bucket your friends too _( default: false )_
- **range** *(Number)* — Lava/Fire placement range. _( default: 6; min: 2; slider: 2, 10 )_
- **Dont Burn Range** *(Number)* — Range around player to not burn. _( default: 3; min: 0; slider: 0, 10 )_
- **Max Targets** *(Number)* — Maximum targets to lava at a time _( default: 6; min: 1 )_
- **pause-on-lag** *(Toggle)* — Pauses if the server is lagging. _( default: true )_

</details>


<details>
<summary><strong>FIRE Options</strong> — 6 settings</summary>

- **No Burn Already Burning** *(Toggle)* — Do not burn already burning entities _( default: true )_
- **Fire Placement Tick Delay** *(Number)* — Tick Delay for fire placement _( default: 0; min: 0 )_
- **Extinguish Fire** *(Toggle)* — extinguish fire after placing _( default: true )_
- **Extinguish Fire Tick Delay** *(Number)* — Tick Delay for Extinguish Fire _( default: 5; min: 0 )_
- **No Rotations** *(Toggle)* — do not rotate to the target to burn them _( default: true )_
- **Ignore Walls** *(Toggle)* — burn things through walls _( default: true )_

</details>


<details>
<summary><strong>LAVA Options</strong> — 4 settings</summary>

- **No Lava Already Burning** *(Toggle)* — Do not Lava already burning entities _( default: false )_
- **Lava Placement Tick Delay** *(Number)* — Tick Delay for lava placement _( default: 0; min: 0 )_
- **Pickup Lava** *(Toggle)* — pickup lava after placing _( default: true )_
- **Lava Pickup Tick Delay** *(Number)* — Tick Delay for lava pickup _( default: 2; min: 0 )_

</details>


<details>
<summary><strong>BurnEverything Options</strong> — 4 settings</summary>

- **Lava/Burn-Everything** *(Toggle)* — Lava or set fire to all the blocks. Creative mode recommended. _( default: false )_
- **Target Flammable Only** *(Toggle)* — Lava or set fire to only the flammable blocks. _( default: true )_
- **Burn Only Above Player Y Level** *(Toggle)* — Lava or set fire to only the blocks above your Y level. _( default: true )_
- **Blocks to Skip** *(Block list)* — Skips burning these blocks.

</details>


[Back to top](#trouserstreak)

---

## LecternCrash

CURRENTLY NOT WORKING | Enable/Disable LecternCrash button. Crashes 1.18.X vanilla servers and possibly below

No exposed settings were found in this module.


[Back to top](#trouserstreak)

---

## MaceKill

Makes the Mace powerful when swung. Can also bypass totem usage.

**Settings groups:** Values higher than 22fall/4spam only work on Paper/Spigot: 7, Totem Bypass (PAPER ONLY): 3

<details>
<summary><strong>Values higher than 22fall/4spam only work on Paper/Spigot</strong> — 7 settings</summary>

- **swing arm** *(Toggle)* _( default: true )_
- **Disable When Blocked** *(Toggle)* — Does not send movement packets if the attack was blocked. (prevents death) _( default: true )_
- **Fall height** *(Number)* — Simulates a fall from this distance _( default: 22; min: 1; max: 169; slider: 1, 169 )_
- **# spam packets** *(Number)* — 4 required for max vanilla teleport of 22 blocks. 10 blocks distance per packet allowed in Paper. _( default: 4; min: 1; slider: 1,17 )_
- **Use Offset** *(Toggle)* — Attempts to prevent fall damage even on packet hiccups. _( default: true )_
- **Horizontal Offset** *(Number)* — How much to offset the player after teleports. _( default: 0.05; min: 0 )_
- **Y Offset** *(Number)* — You need some of this to prevent death. _( default: 0.01; min: 0 )_

</details>


<details>
<summary><strong>Totem Bypass (PAPER ONLY)</strong> — 3 settings</summary>

- **Bypass totems** *(Toggle)* — Max ~9 spam packets for this to work. Settings example: 49 fall height, 8 spam packet, 3 attack, 20 height increase. _( default: false )_
- **# of Attacks** *(Number)* — This many attacks. _( default: 3; min: 0; slider: 1, 3 )_
- **Height Increase** *(Number)* — Blocks distance to increase from the last attack _( default: 9; min: 1; max: 100; slider: 1, 100 )_

</details>


[Back to top](#trouserstreak)

---

## multi-use

Uses an item multiple times per item use

**Settings groups:** Rate: 1

<details>
<summary><strong>Rate</strong> — 1 setting</summary>

- **Extra uses per use** *(Number)* — Amount of extra uses per use _( default: 1; min: 1 )_

</details>


[Back to top](#trouserstreak)

---

## packet-delay

Allows you to delay certain packets.

**Settings groups:** General: 4

<details>
<summary><strong>General</strong> — 4 settings</summary>

- **SEND-packets** *(Packet list)* — Client-to-server packets to cancel.
- **RECEIVE-packets** *(Packet list)* — Server-to-client packets to cancel.
- **SEND delay (ticks)** *(Number)* — The amount of ticks before packet is sent. _( default: 0; min: 0; slider: 0,100 )_
- **RECEIVE delay (ticks)** *(Number)* — The amount of ticks before packet is received. _( default: 0; min: 0; slider: 0,100 )_

</details>


[Back to top](#trouserstreak)

---

## PlayerAlarms

Plays an alarm sounds when a player joins or is now in render distance.

**Settings groups:** General: 2, Player Joining Server: 7, Player Entering Render Distance: 8

<details>
<summary><strong>General</strong> — 2 settings</summary>

- **Alarm on Player in Render Distance** *(Toggle)* — rings alarms when player enters render distance _( default: true )_
- **Alarm on Player Joining Server** *(Toggle)* — rings alarms when player joins server _( default: true )_

</details>


<details>
<summary><strong>Player Joining Server</strong> — 7 settings</summary>

- **Use Names List** *(Toggle)* — Watch out for these people _( default: false )_
- **Names To Watch Out For** *(Text list)* — Text lines to display
- **Amount Of Rings** *(Number)* — How many times the alarm will ring when someone joins. _( default: 5; min: 1; slider: 1, 10 )_
- **Delay Between Rings (ticks)** *(Number)* — The delay between rings (in ticks). _( default: 20; min: 1; slider: 1, 100 )_
- **Volume** *(Number)* — The volume of the sound. _( default: 1.0; slider: 0.0, 1.0 )_
- **Pitch** *(Number)* — The pitch of the sound. _( default: 1.0; slider: 0.5, 2.0 )_
- **Sound to play (pick one)** *(Sound list)* — The sound to play when a player joins. Just pick one.

</details>


<details>
<summary><strong>Player Entering Render Distance</strong> — 8 settings</summary>

- **Text Notification** *(Toggle)* — Puts a notification in chat about who came into render distance. _( default: true )_
- **Use Names List** *(Toggle)* — Watch out for these people _( default: false )_
- **Names To Watch Out For** *(Text list)* — Text lines to display
- **Amount Of Rings** *(Number)* — How many times the alarm will ring when someone joins. _( default: 2; min: 1; slider: 1, 10 )_
- **Delay Between Rings (ticks)** *(Number)* — The delay between rings (in ticks). _( default: 20; min: 1; slider: 1, 100 )_
- **Volume** *(Number)* — The volume of the sound. _( default: 1.0; slider: 0.0, 1.0 )_
- **Pitch** *(Number)* — The pitch of the sound. _( default: 1.0; slider: 0.5, 2.0 )_
- **Sound to play (pick one)** *(Sound list)* — The sound to play when a player joins. Just pick one.

</details>


[Back to top](#trouserstreak)

---

## PortalGodMode

Makes you invincible after you walk through a portal. You will not be able to move while invincible until you disable the god mode.

No exposed settings were found in this module.


[Back to top](#trouserstreak)

---

## projectile-teleport

Teleport to entities to launch a projectile at them with high velocity. Works best on Paper servers.

**Settings groups:** General: 3, Targeting: 2, Teleport Options: 6, Bow Options: 2

<details>
<summary><strong>General</strong> — 3 settings</summary>

- **projectile-items** *(Item list)* — Which items to apply extra velocity to.
- **interact-amount** *(Number)* _( default: 1; min: 0 )_
- **BoatNoclip skip collision check** *(Toggle)* — If BoatNoclip is on and you are in a boat skip collision checks for blocks. _( default: true )_

</details>


<details>
<summary><strong>Targeting</strong> — 2 settings</summary>

- **entities** *(Entity list)* — Entities to target. _( default: EntityType.PLAYER )_
- **Attack Friends** *(Toggle)* _( default: false )_

</details>


<details>
<summary><strong>Teleport Options</strong> — 6 settings</summary>

- **# spam packets** *(Number)* _( default: 8; min: 0 )_
- **teleport-height** *(Number)* — Teleport you up to this high for increased velocity for projectiles. _( default: 60.0; min: 5.0 )_
- **max-distance** *(Number)* — Teleport you up to this far to targets. _( default: 60.0; min: 5.0 )_
- **Above target offset** *(Number)* — Offset you this much above the target. _( default: 0.01; min: 0 )_
- **Horizontal Offset** *(Number)* — Offset you this much from the start position. _( default: 0.05; min: 0.001 )_
- **Y Offset** *(Number)* — Offset you this much from the start position. _( default: 0.01; min: 0.001 )_

</details>


<details>
<summary><strong>Bow Options</strong> — 2 settings</summary>

- **Bow Machinegun** *(Toggle)* — Automatically fires arrows while holding bow. _( default: true )_
- **charge-ticks** *(Number)* — Ticks to charge bow before firing. _( default: 4; min: 4; slider: 4,60 )_

</details>


[Back to top](#trouserstreak)

---

## ProjectileLauncher

Teleports backward on item use (pearl/potion) to safe furthest position.

**Settings groups:** Legacy Mode (Servers 1.20.6 and below): 2, General: 4, Teleport Options: 9, Bow Options: 2

<details>
<summary><strong>Legacy Mode (Servers 1.20.6 and below)</strong> — 2 settings</summary>

- **Legacy Mode** *(Toggle)* — Original jitter based BowInstaKill that consumes hunger. DOES NOT WORK ON ALL PAPER SERVERS. May work on super old Paper versions. _( default: false )_
- **Multiplier** *(Number)* — Higher values make success more likely at the cost of more hunger. _( default: 90; min: 1; slider: 1,300 )_

</details>


<details>
<summary><strong>General</strong> — 4 settings</summary>

- **TP Mode** *(Dropdown)* — Send you backwards or forward for the extra velocity. _( default: tpMode.Reverse )_
- **Compatibility Mode** *(Dropdown)* — Vanilla = 22 blocks, Paper = more blocks _( default: Mode.Vanilla )_
- **projectile-items** *(Item list)* — Which items to apply extra velocity to.
- **BoatNoclip skip collision check** *(Toggle)* — If BoatNoclip is on and you are in a boat skip collision checks for blocks. _( default: true )_

</details>


<details>
<summary><strong>Teleport Options</strong> — 9 settings</summary>

- **Min Distance** *(Number)* — The teleport is only valid if it's this far away. _( default: 2.0; min: 0.5; slider: 0.5,21.9 )_
- **# spam packets (VANILLA)** *(Number)* _( default: 4; min: 1; slider: 1,5 )_
- **Max Distance (VANILLA)** *(Number)* _( default: 21.9; min: 1.0; slider: 1.0,21.9 )_
- **# spam packets (PAPER)** *(Number)* _( default: 15; min: 1; slider: 1,17 )_
- **Max Distance (PAPER)** *(Number)* _( default: 149.0; min: 1.0; slider: 1.0,169.0 )_
- **Horizontal Offset** *(Number)* — Offset you this much from the home position. _( default: 0.05; min: 0 )_
- **Y Offset** *(Number)* — Offset you this much from the home position. _( default: 0.001; min: 0 )_
- **Horizontal Fallback Direction** *(Toggle)* — Use flat horizontal reverse if angled fails (ceiling/floor scenarios). Use forward teleport if reverse fails and vice/versa. _( default: true )_
- **Opposite Fallback Direction** *(Toggle)* — Use forward teleport if reverse fails and vice/versa. _( default: true )_

</details>


<details>
<summary><strong>Bow Options</strong> — 2 settings</summary>

- **Bow Machinegun** *(Toggle)* — Automatically fires arrows while holding bow. _( default: true )_
- **charge-ticks** *(Number)* — Ticks to charge bow before firing. More ticks adds a little velocity. _( default: 20; min: 4; slider: 4,60 )_

</details>


[Back to top](#trouserstreak)

---

## RedstoneNuker

Breaks redstone, to keep you safe when placing TNT.

**Settings groups:** General: 14, Render: 8, AutoTool: 4

<details>
<summary><strong>General</strong> — 14 settings</summary>

- **shape** *(Dropdown)* — The shape of nuking algorithm. _( default: Shape.Sphere )_
- **mode** *(Dropdown)* — The way the blocks are broken. _( default: Mode.All )_
- **range** *(Number)* — The break range. _( default: 4; min: 0 )_
- **up** *(Number)* — The break range. _( default: 1; min: 0 )_
- **down** *(Number)* — The break range. _( default: 1; min: 0 )_
- **left** *(Number)* — The break range. _( default: 1; min: 0 )_
- **right** *(Number)* — The break range. _( default: 1; min: 0 )_
- **forward** *(Number)* — The break range. _( default: 1; min: 0 )_
- **back** *(Number)* — The break range. _( default: 1; min: 0 )_
- **delay** *(Number)* — Delay in ticks between breaking blocks. _( default: 0 )_
- **max-blocks-per-tick** *(Number)* — Maximum blocks to try to break per tick. Useful when insta mining. _( default: 1; min: 1; slider: 1, 6 )_
- **sort-mode** *(Dropdown)* — The blocks you want to mine first.
- **swing-hand** *(Toggle)* — Swing hand client side. _( default: true )_
- **blocks** *(Block list)* — Blocks to remove.

</details>


<details>
<summary><strong>Render</strong> — 8 settings</summary>

- **bounding-box** *(Toggle)* — Enable rendering bounding box for Cube and Uniform Cube. _( default: true )_
- **nuke-box-mode** *(Dropdown)* — How the shape for the bounding box is rendered. _( default: ShapeMode.Lines )_
- **side-color** *(Color)* — The side color of the bounding box.
- **line-color** *(Color)* — The line color of the bounding box.
- **broken-blocks** *(Toggle)* — Enable rendering bounding box for Cube and Uniform Cube. _( default: true )_
- **nuke-block-mode** *(Dropdown)* — How the shapes for broken blocks are rendered. _( default: ShapeMode.Both )_
- **side-color** *(Color)* — The side color of the target block rendering.
- **line-color** *(Color)* — The line color of the target block rendering.

</details>


<details>
<summary><strong>AutoTool</strong> — 4 settings</summary>

- **prefer** *(Dropdown)* — Either to prefer Silk Touch, Fortune, or none. _( default: EnchantPreference.None )_
- **anti-break** *(Toggle)* — Stops you from breaking your tool. _( default: false )_
- **anti-break-percentage** *(Number)* — The durability percentage to stop using a tool. _( default: 10; range: 1, 100; slider: 1, 100 )_
- **switch-back** *(Toggle)* — Switches your hand to whatever was selected when releasing your attack key. _( default: false )_

</details>


[Back to top](#trouserstreak)

---

## RemoteEnderChest

Access your enderchest anywhere and move freely while it is open.

**Settings groups:** EnderChest GUI: 4, RemoteEnderChest: 3

<details>
<summary><strong>EnderChest GUI</strong> — 4 settings</summary>

- **hide-screen** *(Toggle)* — Ender Chest gui is hidden unless holding GUI Key. _( default: true )_
- **cancel CloseScreenS2CPacket** *(Toggle)* — Cancels CloseScreenS2CPacket when using ender chest. May make the GUI stay open more reliably. _( default: true )_
- **screen-x** *(Number)* — X offset for ender chest screen. _( default: 0; slider: 0, 1024 )_
- **screen-y** *(Number)* — Y offset for ender chest screen. _( default: 0; slider: 0, 1024 )_

</details>


<details>
<summary><strong>RemoteEnderChest</strong> — 3 settings</summary>

- **Left Mouse button cooldown.** *(Number)* — Restricts button usage to once every this many ticks _( default: 0; min: 0 )_
- **Right Mouse button cooldown.** *(Number)* — Restricts button usage to once every this many ticks _( default: 5; min: 0 )_
- **allow-airplace** *(Toggle)* — Place blocks at the end of your reach when aiming at the air and GUI is open. _( default: false )_

</details>


[Back to top](#trouserstreak)

---

## shulker-dupe

ShulkerDupe only works in vanilla, forge, and fabric servers version 1.19 and below.

**Settings groups:** AutoTool: 1

<details>
<summary><strong>AutoTool</strong> — 1 setting</summary>

- **UsePickaxeWhenDupe** *(Toggle)* — Uses Pickaxe when breaking shulker. _( default: true )_

</details>


[Back to top](#trouserstreak)

---

## SpearKill

Increases spear damage! Lunge mode uses velocity and Blink mode delays packets. Thank you to Kimtaeho for Blink mode!

**Settings groups:** General: 5, Blink Lunge Options: 3, Blink Options: 4, Lunge Options: 7

<details>
<summary><strong>General</strong> — 5 settings</summary>

- **Disable NoFall While Charging** *(Toggle)* — Prevents fall damage when lunging downward quickly. _( default: true )_
- **Mode** *(Dropdown)* — Lunge=velocity boost, Blink=packet delay. _( default: Mode.Lunge )_
- **Max Targeting Range** *(Number)* — How far in blocks that entities can still be targeted. _( default: 256; min: 0; slider: 0, 512 )_
- **Target List Mode** *(Dropdown)* — Whitelist = only target these entities, Blacklist = don't target these entities _( default: TargetListMode.Blacklist )_
- **Target Entities** *(Entity list)* — Entities to whitelist/blacklist

</details>


<details>
<summary><strong>Blink Lunge Options</strong> — 3 settings</summary>

- **Blink+Lunge** *(Toggle)* — Combine Blink mode with velocity based lunging. _( default: false )_
- **Lunge Strength** *(Number)* — Velocity applied towards target _( default: 1.0; min: 0.1; slider: 0.1, 2.0 )_
- **Lunge Delay** *(Number)* — Ticks to charge before lunging _( default: 15; min: 1; slider: 1, 30 )_

</details>


<details>
<summary><strong>Blink Options</strong> — 4 settings</summary>

- **Flush Range** *(Number)* — Distance to target when flush occurs (blocks) _( default: 3.0; min: 1.0; slider: 1.0, 10.0 )_
- **Force Flush Distance** *(Number)* — Distance to force a flush _( default: 9.5; min: 1.0; slider: 1.0, 20.0 )_
- **Aimbot** *(Toggle)* — Lock on to target _( default: true )_
- **Distance Boost** *(Number)* — Extra blocks to add to start position (extends the travel distance) _( default: 0.0; min: 0.0; slider: 0.0, 10.0 )_

</details>


<details>
<summary><strong>Lunge Options</strong> — 7 settings</summary>

- **Lunge From Above** *(Toggle)* — Lunge to a point above target first, then to target. _( default: false )_
- **Above Height** *(Number)* — Blocks above target center. _( default: 10.0; min: 5; slider: 5, 50 )_
- **Above Height Trigger Distance** *(Number)* — If within this distance of the above target position, start the lunge toward the target. _( default: 3.0; min: 1; slider: 1, 10 )_
- **SpearVelocity** *(Number)* — The amount of velocity applied to the player, in the direction of the target. _( default: 5; min: 0; slider: 1, 10 )_
- **Stop on target** *(Toggle)* — Stops the lunge when you reach the target. _( default: true )_
- **Stop Distance** *(Number)* — Distance between your hitbox and the entities hitbox to attempt to stop at. _( default: 2; min: 0; slider: 0, 10 )_
- **Lunge Delay Modifier** *(Number)* — Wait % amount of time until spear is ready before lunge. _( default: 100; min: 0; slider: 0, 100 )_

</details>


[Back to top](#trouserstreak)

---

## StatsHud

Displays player statistics on screen.

**Settings groups:** General: 9, Sync: 2, Order and Formatting: 2, Stats: 21

<details>
<summary><strong>General</strong> — 9 settings</summary>

- **scale** *(Number)* — Scale of the HUD text (1.0 = normal, 0.5 = half size, 2.0 = double size). _( default: 1.0; min: 0.1; slider: 0.1, 10.0 )_
- **text-color** *(Color)* — Color of the HUD text.
- **text-shadow** *(Toggle)* _( default: true )_
- **background** *(Toggle)* — Show a background behind the HUD. _( default: true )_
- **background-color** *(Color)* — Background color.
- **padding** *(Number)* — Background padding around text. _( default: 2; min: 0; slider: 0, 10 )_
- **pos-x** *(Number)* — X position of the HUD. _( default: 10; min: 0; slider: 0, 2000 )_
- **pos-y** *(Number)* — Y position of the HUD. _( default: 10; min: 0; slider: 0, 2000 )_
- **update-interval** *(Number)* — Update stats every X ticks (20 ticks = 1 second). _( default: 20; min: 1; slider: 1, 200 )_

</details>


<details>
<summary><strong>Sync</strong> — 2 settings</summary>

- **auto-sync** *(Toggle)* — Automatically request stats from server by sending a packet. _( default: true )_
- **sync-delay** *(Number)* — Delay between sync packets (seconds). _( default: 5; min: 1; slider: 1, 300 )_

</details>


<details>
<summary><strong>Order and Formatting</strong> — 2 settings</summary>

- **stat-order** *(Text list)* — Order stats appear in HUD. Default: playtime, distancetravelled, blocksbroken, mobskilled, playerkills, itemscrafted, itemsused, itemspickedup, deaths, timesincedeath, timesincesleep
- **hourly-rates** *(Toggle)* — Show hourly rates for stats. Based on total play time. _( default: false )_

</details>


<details>
<summary><strong>Stats</strong> — 21 settings</summary>

- **play-time** *(Toggle)* — Show total play time. _( default: true )_
- **distance-travelled** *(Toggle)* — Show distance travelled. _( default: true )_
- **blocks-broken** *(Toggle)* — Show blocks broken count. _( default: true )_
- **blocks-broken-count-mode** *(Dropdown)* — The mode for counting Blocks. _( default: bModes.DoNotCount )_
- **blocks** *(Block list)*
- **mobs-killed** *(Toggle)* — Show total mobs killed. _( default: true )_
- **mobs-killed-count-mode** *(Dropdown)* — The mode for counting Mobs. _( default: eModes.DoNotCount )_
- **mobs** *(Entity list)*
- **players-killed** *(Toggle)* _( default: true )_
- **items-crafted** *(Toggle)* — Show items crafted count. _( default: true )_
- **items-crafted-count-mode** *(Dropdown)* — The mode for counting crafted Items. _( default: cModes.DoNotCount )_
- **items-crafted** *(Item list)*
- **items-used** *(Toggle)* — Show items used count. _( default: true )_
- **items-used-count-mode** *(Dropdown)* — The mode for counting used Items. _( default: uModes.DoNotCount )_
- **items-used** *(Item list)*
- **items-picked-up** *(Toggle)* — Show items picked up count. _( default: true )_
- **items-picked-up-count-mode** *(Dropdown)* — The mode for counting Items. _( default: iModes.DoNotCount )_
- **items-picked-up** *(Item list)*
- **deaths** *(Toggle)* _( default: true )_
- **time-since-death** *(Toggle)* — Show time since last death. _( default: true )_
- **time-since-sleep** *(Toggle)* — Show time since last sleep. _( default: true )_

</details>


[Back to top](#trouserstreak)

---

## Storage-Looter

Steals stuff from containers around you.

**Settings groups:** General: 9, Auto Open Options: 8, Steal On Tick Options: 2, Items: 12

<details>
<summary><strong>General</strong> — 9 settings</summary>

- **Disable on Disconnect** *(Toggle)* — Disables module on disconnecting _( default: true )_
- **Stop Looting on Full Inv** *(Toggle)* — Disables looting when inventory is full _( default: false )_
- **Swap Lesser Stacks for Better Stacks** *(Toggle)* — Applies to the Food, Block, And Wood item lists as well as equipment selected in the Items with limits list. _( default: true )_
- **Move Overlimit Items to Container** *(Toggle)* — If enabled, items over the set limits will be moved to the container if there are empty slots. _( default: true )_
- **Move Junk Items to Container** *(Toggle)* — If enabled, items over the set limits will be moved to the container if there are empty slots. _( default: true )_
- **Junk Items** *(Item list)* — Select the items to get rid of.
- **Items not on a List are Junk** *(Toggle)* — If enabled, items not listed in the item lists (excluding the junk list) are treated as junk items. _( default: false )_
- **Containers to loot from** *(Item list)* — Select the containers to loot.
- **Max Clicks Per Tick** *(Number)* — Maximum number of clicks per tick when moving items. _( default: 100; slider: 1, 500 )_

</details>


<details>
<summary><strong>Auto Open Options</strong> — 8 settings</summary>

- **Auto Open Storage Containers** *(Toggle)* — Opens and loots storage containers within reach automatically. _( default: true )_
- **delay between opens** *(Number)* — Delay in ticks between opening chests. _( default: 5; min: 0; slider: 0, 20 )_
- **held open delay** *(Number)* — Delay in ticks for how long the chest is held open. _( default: 10; min: 0; slider: 0, 20 )_
- **Reach Shape** *(Dropdown)* — the shape of your reach _( default: Modes.Sphere )_
- **Sphere Range** *(Number)* — Your Range, in blocks. _( default: 5; min: 1; slider: 1, 5 )_
- **Box Range** *(Number)* — Your Range, in blocks. _( default: 4; min: 1; slider: 1, 4 )_
- **Swing Hand** *(Toggle)* — Do or Do Not swing hand when opening chests. _( default: false )_
- **rotate** *(Toggle)* — Faces the containers being opened server side. _( default: false )_

</details>


<details>
<summary><strong>Steal On Tick Options</strong> — 2 settings</summary>

- **Steal On Tick** *(Toggle)* — Steals the items on tick from already open containers. _( default: true )_
- **AutoSteal Delay** *(Number)* — Delay in ticks between stealing items from open containers. _( default: 1; slider: 0, 20 )_

</details>


<details>
<summary><strong>Items</strong> — 12 settings</summary>

- **Min Lootable Stack Size %** *(Number)* — Minimum percentage to a full stack that is eligible for looting (0-100) _( default: 0; slider: 0, 100 )_
- **Items with limits to loot** *(Item list)* — Select the items to loot.
- **Hide Item Limits Setting** *(Toggle)* — Prevent menu too big. _( default: true )_
- **Item Limits** *(Text list)* — List of Limits for Items. Order the limits in order of the Loot Items list and put a note with the limit for the item.
- **Blocks to Loot** *(Item list)* — Select the blocks to loot.
- **Block Limit** *(Number)* — Limit on amount of blocks to loot. _( default: 384; min: 0; slider: 0, 2304 )_
- **Wood Items to Loot** *(Item list)* — Select the wood items to loot.
- **Wood Items Limit** *(Number)* — Limit on amount of wood items to loot. _( default: 64; min: 0; slider: 0, 2304 )_
- **Food Items to Loot** *(Item list)* — Select the food items to loot.
- **Food Items Limit** *(Number)* — Limit on amount of food items to loot. _( default: 64; min: 0; slider: 0, 2304 )_
- **Miscellaneous items to Loot** *(Item list)* — Select the miscellaneous items to loot.
- **Misc Items Limit** *(Number)* — Limit on amount of misc items to loot. _( default: 64; min: 0; slider: 0, 2304 )_

</details>


[Back to top](#trouserstreak)

---

## SuperInstaMine

Attempts to instantly mine blocks. Modified to be able to break many blocks at a time.

**Settings groups:** General: 9, Render: 4

<details>
<summary><strong>General</strong> — 9 settings</summary>

- **List Mode** *(Dropdown)* — Whether to break or not break the block list. _( default: listModes.blacklist )_
- **Blocks to Skip** *(Block list)* — Skips instamining this block.
- **Blocks to Break** *(Block list)* — Only instamine this block.
- **Break Modes (Range)** *(Number)* — The range around the center block to break more blocks _( default: 0; min: -1; max: 7; slider: -1,7 )_
- **AutoOrientBreakDirection** *(Toggle)* — For Break Mode 3 and 4. Automatically chooses whether to break upright or horizontal. _( default: true )_
- **Break Direction Mode** *(Dropdown)* — For Break Mode 3 and 4. Choose whether to break upright or horizontal. _( default: Modes.Vertical )_
- **delay** *(Number)* — The delay between breaks. _( default: 0; min: 0 )_
- **Swing Hand** *(Toggle)* — Do or Do Not swing hand when instamining. _( default: true )_
- **rotate** *(Toggle)* — Faces the blocks being mined server side. _( default: true )_

</details>


<details>
<summary><strong>Render</strong> — 4 settings</summary>

- **render** *(Toggle)* — Renders a block overlay on the block being broken. _( default: true )_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _( default: ShapeMode.Both )_
- **side-color** *(Color)* — The color of the sides of the blocks being rendered.
- **line-color** *(Color)* — The color of the lines of the blocks being rendered.

</details>


[Back to top](#trouserstreak)

---

## teleport

Teleports you to where you are aiming.

**Settings groups:** General: 3, Render: 6

<details>
<summary><strong>General</strong> — 3 settings</summary>

- **reach** *(Number)* — Reach _( default: 48; slider: 8,96 )_
- **timer** *(Number)* — The multiplier value for speed of movement. _( default: 2; slider: 1,10 )_
- **tp-ontop-of-liquid** *(Toggle)* — TP you ontop of, or through the liquids. _( default: true )_

</details>


<details>
<summary><strong>Render</strong> — 6 settings</summary>

- **render** *(Toggle)* — Renders a block overlay where you will be teleported. _( default: true )_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _( default: ShapeMode.Both )_
- **side-color-solid-block** *(Color)* — The color of the sides of the blocks being rendered.
- **line-color-solid-block** *(Color)* — The color of the lines of the blocks being rendered.
- **side-color-non-solid** *(Color)* — The color of the sides of the blocks being rendered.
- **line-color-non-solid** *(Color)* — The color of the lines of the blocks being rendered.

</details>


[Back to top](#trouserstreak)

---

## TPAura

Teleport to entities to attack them.

**Settings groups:** General: 6, Teleport Options: 7, Totem Bypass (PAPER ONLY): 3

<details>
<summary><strong>General</strong> — 6 settings</summary>

- **swing arm** *(Toggle)* _( default: true )_
- **attack-delay** *(Number)* — Ticks between entity attacks. _( default: 0; min: 0 )_
- **entities** *(Entity list)* — Entities to attack. _( default: EntityType.PLAYER )_
- **Attack Friends** *(Toggle)* _( default: false )_
- **Compatibility Mode** *(Dropdown)* — Vanilla = 22 blocks reach, Paper = possible 99 blocks reach, able to send more packets _( default: Mode.Vanilla )_
- **BoatNoclip skip collision check** *(Toggle)* — If BoatNoclip is on and you are in a boat skip collision checks for blocks. _( default: true )_

</details>


<details>
<summary><strong>Teleport Options</strong> — 7 settings</summary>

- **Clip up** *(Toggle)* — Clips upward to do a Mace Smash and get around obstacles. There isn't enough packets for this in vanilla mode. _( default: true )_
- **# spam packets to send (VANILLA)** *(Number)* — How many packets to send before actual movements. _( default: 4; min: 1; slider: 1,5 )_
- **Max Distance (VANILLA)** *(Number)* — Maximum range. _( default: 22.0; min: 1.0; slider: 1.0,22.0 )_
- **# spam packets to send (PAPER)** *(Number)* — How many packets to send before actual movements. _( default: 8; min: 1; slider: 1,20 )_
- **Max Distance (PAPER)** *(Number)* — Maximum range. _( default: 49.0; min: 1.0; slider: 1.0,99.0 )_
- **Horizontal Offset** *(Number)* — How much to offset the player after teleports. _( default: 0.05; min: 0.001 )_
- **Y Offset** *(Number)* — How much to offset the player after teleports. _( default: 0.01; min: 0.001 )_

</details>


<details>
<summary><strong>Totem Bypass (PAPER ONLY)</strong> — 3 settings</summary>

- **Bypass totems (Mace)** *(Toggle)* — Teleport pathway is simplified for this to work. Settings example: 49 distance, 8 spam packet, 2 attack, 20 height increase. _( default: false )_
- **# of Attacks** *(Number)* — This many attacks. 3 attacks may not work due to packet limits _( default: 2; min: 0; slider: 1, 3 )_
- **Height Increase** *(Number)* — Blocks distance to increase from the last attack _( default: 9; min: 1; max: 100; slider: 1, 100 )_

</details>


[Back to top](#trouserstreak)

---

## TPFly

Teleports you to flyyyyyyyyy!

**Settings groups:** General: 11

<details>
<summary><strong>General</strong> — 11 settings</summary>

- **mode** *(Dropdown)* — the mode _( default: Modes.Normal )_
- **range** *(Number)* — The maximum distance you can teleport. _( default: 5; min: 1 )_
- **UpRange** *(Number)* — UpwardRange _( default: 4; min: 1 )_
- **DownRange** *(Number)* — DownwardRange _( default: 4; min: 1 )_
- **Acceleration** *(Toggle)* — Acceleration on/off _( default: true )_
- **Acceleration** *(Number)* — The Acceleration. _( default: 1; min: 1 )_
- **UpAcceleration** *(Number)* — The upward Acceleration. _( default: 1; min: 1 )_
- **DownAcceleration** *(Number)* — The downward Acceleration. _( default: 1; min: 1 )_
- **AntiKick** *(Toggle)* — AntiKick on/off _( default: true )_
- **delay** *(Number)* — The amount of delay, in ticks, between toggles. _( default: 20; slider: 0, 60 )_
- **off-time** *(Number)* — The amount of delay, in ticks, that TPFly is toggled off. _( default: 3; slider: 0, 200 )_

</details>


[Back to top](#trouserstreak)

---

## TrailMaker

Automatically places blocks behind you.

**Settings groups:** General: 5

<details>
<summary><strong>General</strong> — 5 settings</summary>

- **Trail Blocks** *(Block list)* — Selected blocks for building trails. If you are holding any of these, they will be placed. _( default: Blocks.TNT )_
- **Height** *(Number)* — How tall the block placement should go. _( default: 1; min: 1 )_
- **Width** *(Number)* — How wide the block placement should be. _( default: 1; min: 1; slider: 1,4 )_
- **Placement Delay (Seconds)** *(Number)* — How long between placements. _( default: 0; min: 0 )_
- **How Long to Attempt Placement (Ticks)** *(Number)* — How many ticks to attempt block placing at the location _( default: 5; min: 1 )_

</details>


[Back to top](#trouserstreak)

---

## TrouserBuild

Can build either horizontally and vertically according to a 5x5 grid centered on the block you are aiming at.

**Settings groups:** General: 6, Render: 4

<details>
<summary><strong>General</strong> — 6 settings</summary>

- **Blocks to not use** *(Block list)* — Do not use these blocks for building.
- **AutoOrientation** *(Toggle)* — Automatically chooses whether to build upright or horizontal. _( default: true )_
- **mode** *(Dropdown)* — the mode _( default: Modes.Vertical )_
- **Range** *(Number)* — Your Range, in blocks. Do not increase past max. Turn it down if not using the Reach module. _( default: 3; slider: 1,5 )_
- **AttemptPlacementLoops** *(Number)* — Loops placement at the unoccupied block positions this many times to ensure all blocks are placed serverside. _( default: 3; slider: 1, 10 )_
- **TickDelayPerRow** *(Number)* — Delays placement by this many ticks per row from top to bottom. _( default: 1; slider: 0, 10 )_

</details>


<details>
<summary><strong>Render</strong> — 4 settings</summary>

- **render** *(Toggle)* — Renders a block overlay where the center of the build will be. _( default: true )_
- **shape-mode** *(Dropdown)* — How the shapes are rendered. _( default: ShapeMode.Both )_
- **side-color** *(Color)* — The color of the sides of the blocks being rendered.
- **line-color** *(Color)* — The color of the lines of the blocks being rendered.

</details>


[Back to top](#trouserstreak)

---
