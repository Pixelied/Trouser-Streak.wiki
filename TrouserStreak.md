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

**Settings:** General: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| TargetOnlyPlayers | Toggle | Only lock onto Player entities. False only targets LivingEntity. | default: false |
| Seek Target | Toggle | Waits until you have crosshair on a target to lock on. | default: true |
| Targeting range | Number | How far in blocks that targeting is allowed. | default: 256; min: 0; slider: 0,512 |


[Back to top](#trouserstreak)

---

## AnHero

Become An Hero!

**Settings:** General: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Hero Multiplier | Number | The multiplier value for how fast to become an hero. | default: 1; min: 0; slider: 0.5,10 |
| SendAMessage | Toggle | Sends a message before you become an hero. | default: false |
| TheMessage | Text | What is said before you become an hero. | default: "I Regret Nothing." |


[Back to top](#trouserstreak)

---

## AttributeSwap

Swaps attributes of the main hand item with the target slot on attack

**Settings:** General: 5

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| shield-breaker | Toggle | Swap to an axe from your hotbar when attacking to disable the shield of someone who is blocking. | default: false |
| Shield Breaker No Swap | Toggle | Do not attribute swap to another item after shield is broken | default: false |
| target-slot | Number | The hotbar slot to swap to when attacking. | default: 1; min: 1; slider: 1, 9 |
| swap-back | Toggle | Swap back to the original slot after a short delay. | default: true |
| swap-back-delay | Number | Delay in ticks before swapping back to the previous slot. | default: 1; min: 1; slider: 1, 20 |


[Back to top](#trouserstreak)

---

## Auto Wither

Automatically builds a wither.

**Settings:** sgGeneral: 4, sgVisuals: 2, sgColors: 2

### sgGeneral

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Air Place | Toggle | Allow air placing. | default: true |
| Center Skull | Toggle | Place the skull in the center of the wither. | default: true |
| Lock Rotation | Toggle | Locks the rotation of the wither. | default: false |
| Direction | Dropdown | The direction to be locked to (North means the withers arms will be west-east) | default: CardinalDirection.North |


### sgVisuals

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Preview | Toggle | If the blocks should be rendered | default: true |
| Swing | Toggle | Swing hand. | default: true |


### sgColors

| Setting | Kind | Description | Notes |
|---|---|---|---|
| preview-color | Color | fill color for the preview. | — |
| preview-outline-color | Color | outline color for the preview. | — |


[Back to top](#trouserstreak)

---

## auto-drop

Drops the stack in your selected slot automatically

**Settings:** General: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| No Throw Tools | Toggle | No Throw tools | default: false |
| SpecifySlotToDrop | Toggle | Specifies the slot to drop. | default: false |
| DrotSlot# | Number | Drops this Slot if items are in it. | default: 1; min: 1; max: 9; slider: 1,9 |


[Back to top](#trouserstreak)

---

## auto-tnt

Automatically ignites placed TNT with optional tick delay.

**Settings:** General: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| use-tick-delay | Toggle | Waits a configurable number of ticks before igniting each TNT. | default: false |
| tick-delay | Number | Delay in ticks before igniting TNT. | default: 5; min: 1; slider: 1, 40 |
| Reach (blocks) | Number | Tnt must still be within this range to attempt lighting | default: 5.5; min: 1; slider: 1, 10 |


[Back to top](#trouserstreak)

---

## AutoLavaCaster

Make Layers of Cobble on your Stairs! Aim at the top of the block you want to lava on.

**Settings:** Timer Settings: 7, General: 4, Build Options: 7, Render: 4

### Timer Settings

| Setting | Kind | Description | Notes |
|---|---|---|---|
| EstimateLavaTimer | Toggle | ChooseBottomY mode estimates time based stairs going down to the Y level you set in the timer options from your position. | default: true |
| Timer Estimation Mode | Dropdown | FortyFiveDegreeStairs estimates based on 45degree stairs down to sealevel(Y63), or down to Y-60 if you are below Y64. Other two options are self-explanatory. | default: Modes.UseLastMountain |
| BottomYofStairs | Number | The lowest Y level of your staircase. | default: 128; slider: -64, 320 |
| LavaTimerInSeconds | Number | The amount of time to let lava flow, in seconds. Use the .lavacalc Command to get a suggested time. Based on 20ticks/second. | default: 120; min: 10; slider: 15, 900 |
| WaterPlaceDelayInTicks | Number | The amount of time to delay water placement, in ticks. | default: 65; min: 1; slider: 60, 200 |
| PickupWaterDelayInTicks | Number | The amount of time to delay picking up water, in ticks. | default: 30; min: 1; slider: 20, 100 |
| WaterPlaceDelayAFTERStyleChange | Number | The amount of time to delay water placement, in ticks. | default: 115; min: 1; slider: 60, 200 |


### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| AutoPosition | Toggle | Positions you automatically for casting when you are not standing on a block already. May not work correctly in caves. | default: false |
| SneakWhenActive | Toggle | Holds sneak key to help you reach the top block of your Staircase. | default: true |
| YourReach | Number | Your Reach, in blocks. Maybe turn it down if not using the Reach module. | default: 4.6 |
| ResetLowestBlockOnDEACTIVATE | Toggle | CHECK for proper timings for UseLastMountain timing mode when NOT clicking to pause with AutoMountain. | default: false |


### Build Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| IncreaseYlevelPerLayer | Toggle | Increase Y+1 per flow cycle. Keep Blocks in your hotbar for it to work. | default: true |
| Blocks to not use | Block list | Do not use these blocks for mountains. | — |
| SwitchBuildStyletoPlusSign | Toggle | Switches build style to increase flow | default: true |
| LayersUntilSwitchBuildStyle | Number | How many layers until a plus sign is placed to help flow. | default: 2; min: 0; slider: 0,4 |
| LayersUntilStop | Number | How many layers until the bot stops. | default: 4; min: 1; slider: 1,100 |
| Stop at Y level | Number | Halts bot when you reach this Y level | default: 319; slider: -63,319 |
| MountainsOfLava | Toggle | Leaves Lava as the last layer on your Mountain, for added danger when the noobs log back in. | default: false |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| render | Toggle | Renders a block overlay where the next stair will be placed. | default: true |
| shape-mode | Dropdown | How the shapes are rendered. | default: ShapeMode.Both |
| side-color | Color | The color of the sides of the blocks being rendered. | — |
| line-color | Color | The color of the lines of the blocks being rendered. | — |


[Back to top](#trouserstreak)

---

## AutoMountain

Make Mountains!

**Settings:** General: 8, Build Options: 6, Timings: 8, Render: 7

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Blocks to not use | Block list | Do not use these blocks for mountains. | — |
| MountainMakerBot | Toggle | Starts casting on your stairs with AutoLavaCaster when you reach your build limit. Not intended for use in a closed in space. | default: false |
| MouseTurn | Toggle | Changes building direction based on your looking direction | default: true |
| Start Paused | Toggle | AutoMountain is Paused when module activated, for more control. | default: true |
| SwapStackonRunOut | Toggle | Swaps to another stack of blocks in your hotbar when you run out | default: true |
| Pause On Swap (ticks) | Number | Pause for this many ticks when a stack runs out of blocks and you are swapping to the next. | default: 3; min: 1; slider: 1, 60 |
| Disable On Disconnect | Toggle | Toggles the Module off when you disconnect. | default: false |
| ResetLowestBlockOnACTIVATE | Toggle | UNCHECK for proper timings for AutoLavaCaster's UseLastLowestBlockfromAutoMountain timing mode if NOT clicking to pause. LOWEST BLOCK ONLY RESET IF AutoLavaCaster is used or button here is pressed. | default: true |


### Build Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| OnDemandSpacing | Number | Amount of space in blocks between stairs when pressing jumpKey. | default: 1; min: 1; max: 2 |
| Mountain Height | Number | Builds stairs up to this many blocks from your starting Y level | default: 30; slider: 3, 380 |
| UpwardBuildLimit | Number | sets the Y level at which the stairs stop going up | default: 318; slider: -64, 318 |
| DownwardBuildLimit | Number | sets the Y level at which the stairs stop going down | default: -64; slider: -64, 318 |
| InvertDir@UpwardLimitOrCeiling | Toggle | Inverts Direction from up to down, shortly before you reach your set limit or a ceiling. | default: false |
| InvertDir@DownwardLimitOrFloor | Toggle | Inverts Direction from down to up, shortly before you reach your set limit or a floor. | default: false |


### Timings

| Setting | Kind | Description | Notes |
|---|---|---|---|
| TimerMultiplier | Number | The multiplier value for Timer. | default: 1; slider: 0.1, 10 |
| PlacementTickDelay | Number | Delay block placement to slow down the builder. | default: 1; min: 1; slider: 1, 10 |
| DiagonalSwitchDelay | Number | Delays switching direction by this many ticks when building diagonally. | default: 1; slider: 1,10 |
| PauseBasedAntiKick | Toggle | Helps if you're flying, or sending too many packets. | default: false |
| PauseForThisAmountOfTicks | Number | The amount of delay in ticks, when pausing. Useful if you're flying, or sending too many packets. | default: 5; slider: 0, 100 |
| TicksBetweenPause | Number | The amount of delay, in ticks, between pauses. | default: 20; slider: 1, 200 |
| Pause if Server Lagging | Toggle | Pause Builder if server is lagging | default: true |
| How many seconds until pause | Number | Pause Builder if server is lagging for this many seconds. | default: 1; min: 0; slider: 0, 10 |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| render | Toggle | Renders a block overlay where the next stair will be placed. | default: true |
| shape-mode | Dropdown | How the shapes are rendered. | default: ShapeMode.Both |
| side-color | Color | The color of the sides of the blocks being rendered. | — |
| line-color | Color | The color of the lines of the blocks being rendered. | — |
| render highest/lowest block | Toggle | Renders a block overlay where the highest and lowest blocks are. These positions are used for AutoLavacaster timing calculations. | default: false |
| high/low-block-side-color | Color | The color of the sides of the blocks being rendered. | — |
| high/low-block-line-color | Color | The color of the lines of the blocks being rendered. | — |


[Back to top](#trouserstreak)

---

## AutoStaircase

Make stairs!

**Settings:** General: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| ViewAngle | Number | Angle of your view | default: 1; min: 0.1 |
| Build Limit | Number | sets the height at which the stairs stop | default: 319; slider: -64, 319 |
| Timer | Number | The multiplier value for Staircase speed. | default: 1; min: 1 |


[Back to top](#trouserstreak)

---

## Better-auto-sign

Automatically writes signs and can dye them as well. Credits to MeteorTweaks.

**Settings:** Auto Place: 3, sgExtra: 5, sgSign: 8, sgHang: 8, sgSignAura: 4

### Auto Place

| Setting | Kind | Description | Notes |
|---|---|---|---|
| auto-place | Toggle | Places a sign on the last block you placed or interacted with. | default: false |
| place-delay | Number | Delay between sign placements in ticks. | default: 0; min: 0 |
| do-not-place-these-signs | Item list | Which signs to NOT use when auto-placing. | — |


### sgExtra

| Setting | Kind | Description | Notes |
|---|---|---|---|
| both-sides | Toggle | Write on the rear of the signs as well. | default: true |
| Different Text On Rear | Toggle | Writes different text on the rear of the sign. | default: false |
| auto-dye | Toggle | Dye signs that you place | default: false |
| dye-colors | Item list | What color dyes to dye the sign with. | — |
| auto-glow | Toggle | Makes your signs glow | default: false |


### sgSign

| Setting | Kind | Description | Notes |
|---|---|---|---|
| line-one | Text | What to put on the first line of the sign. | default: "Steve" |
| line-two | Text | What to put on the second line of the sign. | default: "did" |
| line-three | Text | What to put on the third line of the sign. | default: "nothing" |
| line-four | Text | What to put on the fourth line of the sign. | default: "wrong." |
| rear-line-one | Text | What to put on the first line of the sign. | default: "WATCH" |
| rear-line-two | Text | What to put on the second line of the sign. | default: "MOUNTAINS" |
| rear-line-three | Text | What to put on the third line of the sign. | default: "OF LAVA INC" |
| rear-line-four | Text | What to put on the fourth line of the sign. | default: "ON YOUTUBE" |


### sgHang

| Setting | Kind | Description | Notes |
|---|---|---|---|
| line-one | Text | What to put on the first line of the hanging sign. | default: "Steve" |
| line-two | Text | What to put on the second line of the hanging sign. | default: "did" |
| line-three | Text | What to put on the third line of the hanging sign. | default: "nothing" |
| line-four | Text | What to put on the fourth line of the hanging sign. | default: "wrong." |
| rear-line-one | Text | What to put on the first line of the hanging sign. | default: "WATCH" |
| rear-line-two | Text | What to put on the second line of the hanging sign. | default: "MOUNTAINS" |
| rear-line-three | Text | What to put on the third line of the hanging sign. | default: "OF LAVA INC" |
| rear-line-four | Text | What to put on the fourth line of the hanging sign. | default: "ON YOUTUBE" |


### sgSignAura

| Setting | Kind | Description | Notes |
|---|---|---|---|
| sign-aura | Toggle | Automatically edits signs for you | default: false |
| sign-aura-rotate | Toggle | Rotates to signs | default: true |
| sign-aura-range | Number | The interact range | default: 4; min: 0; max: 6; slider: 0,6 |
| sign-aura-delay | Number | Delay between editing signs, in ticks | default: 5 |


[Back to top](#trouserstreak)

---

## betterScaffold

Automatically places blocks under you. Credits to MeteorTweaks.

**Settings:** General: 15, Render: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| blocks | Block list | Selected blocks. | default: Blocks.TNT |
| blocks-filter | Dropdown | How to use the block list setting | default: ListMode.Whitelist |
| Placement Mode | Dropdown | Where the blocks go. | default: PlaceMode.BelowFeet |
| Keep Y | Toggle | Only places at the Y level you are at when enabling the module. | default: false |
| Keep Y Reach | Number | How far to attempt to place blocks from the character. | default: 6; min: 0 |
| fast-tower | Toggle | Whether or not to scaffold upwards faster. | default: false |
| swing | Toggle | Renders your client-side swing. | default: false |
| auto-switch | Toggle | Automatically swaps to a block before placing. | default: true |
| rotate | Toggle | Rotates towards the blocks being placed. | default: true |
| air-place | Toggle | Allow air place. | default: true |
| closest-block-range | Number | How far can scaffold place blocks. | default: 4; min: 0 |
| on-surface | Toggle | Places horizontal and vertical blocks when already standing on a block. | default: true |
| horizontal-radius | Number | How far scaffold should place blocks horizontally. | default: 1; min: 1 |
| vertical-radius | Number | How far scaffold should place blocks vertically. | default: 1; min: 1 |
| distance-above-head | Number | How far scaffold should place blocks from the player's head. | default: 2; min: 1 |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| shape-mode | Dropdown | How the shapes are rendered. | default: ShapeMode.Both |
| side-color | Color | The side color of the target block rendering. | — |
| line-color | Color | The line color of the target block rendering. | — |


[Back to top](#trouserstreak)

---

## BlockList#MineCommand

Adds a custom #mine command to your message history containing all the blocks in the blocklist that are in the chunk you are in. Press T then up arrow, then ENTER key to execute the command. BETTER CHAT module is recommended for infinitely long commands.

**Settings:** General: 2, Blocks To Mine: 2

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Unnatural Blocks or Custom Blocklist | Dropdown | Blocklists. | default: Modes.UnnaturalBlocks |
| Block Scan Range (vertical) | Number | How far from the player's Y level to scan for matching blocks in the list. (Will only scan within the game's ) | default: 30; min: 1; slider: 0, 384 |


### Blocks To Mine

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Unnatural Blocks) | Block list | Blocks to add to the #mine command. These blocks never spawn naturally. Edit as needed. | — |
| Custom Block List | Block list | Edit as needed. | — |


[Back to top](#trouserstreak)

---

## boat-noclip

Fly through anything using boats | Tested on 1.21.11 paper, might not work on older versions.

**Settings:** Speed: 4, Flight: 3

### Speed

| Setting | Kind | Description | Notes |
|---|---|---|---|
| speed | Toggle | — | default: true |
| horizontal-speed | Number | — | default: 10; min: 0 |
| horizontal-speed-inside-blocks | Number | — | default: 5; min: 0 |
| vertical-speed | Number | — | default: 6; min: 0 |


### Flight

| Setting | Kind | Description | Notes |
|---|---|---|---|
| fall-speed | Number | — | default: 0; min: 0 |
| anti-fly-kick | Toggle | — | default: true |
| delay | Number | — | default: 40; min: 1 |


[Back to top](#trouserstreak)

---

## BoatKill

Kills people in a boat using funny packets. Patched in Minecraft 1.21.2

**Settings:** General: 1

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Height | Number | Height to use for boatKill | default: 111; min: 1; slider: 1,200 |


[Back to top](#trouserstreak)

---

## Book-And-Quill-Dupe

Overflows data in a book's title to cause dupes and chunk bans. Credits to Thorioum! Only works in servers up to version 1.21, or Vanilla 1.21.1.

**Settings:** Book And Quill Dupe works on server versions 1.20.6+: 3

### Book And Quill Dupe works on server versions 1.20.6+

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Disable on Disconnect | Toggle | Disables module on disconnecting | default: true |
| dont-toss-inventory | Toggle | Use if you don't want to empty your inventory and just want to kick people in radius. | default: false |
| create-chunk-ban | Toggle | Tosses the cursed book on the ground. | default: false |


[Back to top](#trouserstreak)

---

## BungeeSpoofer

Allows you to join servers with an exposed bungeecord backend. ONLY ENABLE THIS IF YOU ACTUALLY WANT TO JOIN A BUNGEESPOOFABLE SERVER!

**Settings:** Credits to DAMcraft, maker of ServerSeeker.: 1

### Credits to DAMcraft, maker of ServerSeeker.

| Setting | Kind | Description | Notes |
|---|---|---|---|
| spoofed-address | Text | The spoofed IP address that will be sent to the server. | default: "127.0.0.1" |


[Back to top](#trouserstreak)

---

## crossbow-machine-gun

Turns your crossbow into a machine gun. Hold right click to activate! Thank you to agreed!

**Settings:** General: 2

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| delay | Number | Delay between shots (in ticks) | default: 0; min: 0 |
| correct-sequence | Toggle | Use correct sequence. | default: true |


[Back to top](#trouserstreak)

---

## FlightAntikick

Moves you down. Only made because Meteor still missing normal mode antikick.

**Settings:** General: 2

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| delay | Number | The amount of delay, in ticks, between movements | default: 20; slider: 0, 60 |
| off-time | Number | The amount of delay, in ticks that you are moved down. | default: 3; slider: 0, 200 |


[Back to top](#trouserstreak)

---

## FreeBoatRide

Works on PAPER servers. Free boat rides for people! It will be fun I promise.

**Settings:** General: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Come home after the ride | Toggle | — | default: true |
| Boat Rides for Friends | Toggle | — | default: true |
| Distance | Number | — | default: 10; min: 1; slider: 1, 10 |


[Back to top](#trouserstreak)

---

## infinite-reach

Gives you super long arms. Lets you Mace Smash at long range in Paper servers.

**Settings:** General: 12, Render: 6, Delay: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| swing arm | Toggle | — | default: true |
| Home Teleport | Toggle | Brings you back home so you never knew you teleported. | default: true |
| Compatibility Mode | Dropdown | Vanilla = 22 blocks reach, Paper = possible 99 blocks reach, able to send more packets | default: Mode.Vanilla |
| Clip up | Toggle | Clips upward to do a Mace Smash and get around obstacles. There isn't enough packets for this in vanilla mode. | default: true |
| # spam packets to send (VANILLA) | Number | How many packets to send before actual movements. | default: 4; min: 1; slider: 1,5 |
| Max Distance (VANILLA) | Number | Maximum range. | default: 22.0; min: 1.0; slider: 1.0,22.0 |
| # spam packets to send (PAPER) | Number | How many packets to send before actual movements. | default: 7; min: 1; slider: 1,10 |
| Max Distance (PAPER) | Number | Maximum range. | default: 59.0; min: 1.0; slider: 1.0,99.0 |
| Horizontal Offset | Number | How much to offset the player after teleports. | default: 0.05; min: 0.01 |
| Y Offset | Number | How much to offset the player after teleports. | default: 0.01; min: 0.01 |
| Only When Mace | Toggle | Only execute the reach attack if you are holding a mace and the target is not blocking. | default: false |
| BoatNoclip skip collision check | Toggle | If BoatNoclip is on and you are in a boat skip collision checks for blocks. | default: true |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Render Entity Box | Toggle | Render Box around target Entity. | default: true |
| entity-side-color | Color | — | — |
| entity-line-color | Color | — | — |
| Render Block Box | Toggle | Render Box around target Block. | default: true |
| block-side-color | Color | — | — |
| block-line-color | Color | — | — |


### Delay

| Setting | Kind | Description | Notes |
|---|---|---|---|
| mining-packet-delay | Number | Ticks between mining packets. | default: 5; min: 1 |
| item-use-delay | Number | Ticks between item uses on blocks. | default: 5; min: 1 |
| attack-delay | Number | Ticks between entity attacks. | default: 5; min: 1 |


[Back to top](#trouserstreak)

---

## InfiniteElytra

Automatically toggles Elytra on/off to conserve durability and auto-uses rockets maintaining flight.

**Settings:** General: 4

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| elytra-on-ticks | Number | Number of ticks to keep Elytra equipped (on). | default: 15; min: 1; slider: 1, 200 |
| elytra-off-ticks | Number | Number of ticks to keep Elytra unequipped (off). | default: 2; min: 1; slider: 1, 200 |
| auto-fire-rockets | Toggle | Number of ticks between rocket fires. | default: true |
| time-between-rockets | Number | Number of ticks between rocket fires. | default: 40; min: 1; slider: 1, 200 |


[Back to top](#trouserstreak)

---

## InfiniteTools

Swaps to a junk version of the same tool you are using to conserve durability of the good tool. Stone is recommended for junk tools. Supports Pickaxes, Axes, Shovels, Hoes, and Swords.

**Settings:** General: 5

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Swap to Weakest Tool | Toggle | Swaps to the weakest tool on your hotbar of the same variety as what you are using. | default: true |
| target-slot | Number | The hotbar slot to swap to when breaking blocks. | default: 1; min: 1; slider: 1, 9 |
| swap-back | Toggle | Swap back to the original slot after a short delay. | default: true |
| swap-back-delay | Number | Delay in ticks before swapping back to the previous slot. | default: 1; min: 1; slider: 1, 20 |
| No swap on these blocks | Block list | If mining these blocks do not swap tools. | — |


[Back to top](#trouserstreak)

---

## InstaMineNuker

Sends packets to break blocks around you.

**Settings:** General: 12, Render: 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Break Mode | Dropdown | the shape of the breaking | default: Modes.Sphere |
| Only break Instamineable blocks | Toggle | Only breaks the Instamineable blocks | default: false |
| List Mode | Dropdown | Whether to break or not break the block list. | default: listModes.blacklist |
| Blocks to Skip | Block list | Skips instamining this block. | — |
| Blocks to Break | Block list | Only instamine these blocks. | — |
| Sphere Range | Number | Your Range, in blocks. | default: 5; slider: 1,5 |
| Box Range | Number | Your Range, in blocks. | default: 4; slider: 1,4 |
| Don't break below feet | Toggle | Don't target blocks below feet | default: true |
| delay | Number | Delay in ticks between breaking blocks. | default: 0 |
| max-blocks-per-tick | Number | Maximum blocks to try to break per tick. | default: 4; min: 1; slider: 1, 100 |
| Swing Hand | Toggle | Do or Do Not swing hand when instamining. | default: true |
| rotate | Toggle | Faces the blocks being mined server side. | default: true |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| nuke-block-mode | Dropdown | How the shapes for broken blocks are rendered. | default: ShapeMode.Both |
| side-color | Color | The side color of the target block rendering. | — |
| line-color | Color | The line color of the target block rendering. | — |


[Back to top](#trouserstreak)

---

## InstaSafetyBox

Makes you safe by building box.

**Settings:** General: 12

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| mode | Dropdown | the shape of the safety box | default: Modes.Sphere |
| Blocks to not use | Block list | Do not use these blocks for building. | — |
| Sphere Range | Number | Your Range, in blocks. | default: 1; slider: 1,5 |
| Box Range | Number | Your Range, in blocks. | default: 1; slider: 1,4 |
| Blocks per Tick | Number | How many blocks to place per tick. | default: 4; slider: 1,10 |
| TickDelay | Number | Delays placement by this many ticks. | default: 1; slider: 0, 10 |
| Rotate Player | Toggle | Rotates the player to the direction of the blocks being placed. | default: true |
| Swing Arm | Toggle | Swings arm or not. | default: true |
| Always choose hardest block | Toggle | Always chooses the hardest block even if you are already holding a valid block. | default: true |
| Toggle on blocks placed | Toggle | Toggles module when all blocks have been attempted to be placed once. | default: true |
| Center player | Toggle | Centers the player or not. | default: true |
| Sneak on slabs | Toggle | Makes the player shorter so you can safety box properly when standing on a slab. | default: true |


[Back to top](#trouserstreak)

---

## ItemTractorBeam

Sucks up items from a very far distance using hunger points. Only works well for items on the same Y level. Only works in Vanilla.

**Settings:** General: 1

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Multiplier | Number | Higher values make success more likely at the cost of more hunger. | default: 90; min: 1; slider: 1,150 |


[Back to top](#trouserstreak)

---

## KnockBackModifier

Modifies the direction of the knockback that you inflict. Requires you to be sprinting or using a knockback enchanted item.

**Settings:** General: 1

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Direction | Dropdown | Direction of the Knockback that is inflicted | default: directionMode.TowardSelf |


[Back to top](#trouserstreak)

---

## lava-aura

Places lava buckets around you repeatedly.

**Settings:** General: 8, FIRE Options: 6, LAVA Options: 4, BurnEverything Options: 4

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| mode | Dropdown | Selects the mode for placing around entities - Lava or Fire. | default: Mode.LAVA |
| fire-mode | Dropdown | Selects the fire mode for placing fire - Flint and Steel or Fire Charge. | default: FireMode.FLINT_AND_STEEL |
| entities | Entity list | Entities to Lava. | — |
| Lava/Burn Friends | Toggle | Lava bucket your friends too | default: false |
| range | Number | Lava/Fire placement range. | default: 6; min: 2; slider: 2, 10 |
| Dont Burn Range | Number | Range around player to not burn. | default: 3; min: 0; slider: 0, 10 |
| Max Targets | Number | Maximum targets to lava at a time | default: 6; min: 1 |
| pause-on-lag | Toggle | Pauses if the server is lagging. | default: true |


### FIRE Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| No Burn Already Burning | Toggle | Do not burn already burning entities | default: true |
| Fire Placement Tick Delay | Number | Tick Delay for fire placement | default: 0; min: 0 |
| Extinguish Fire | Toggle | extinguish fire after placing | default: true |
| Extinguish Fire Tick Delay | Number | Tick Delay for Extinguish Fire | default: 5; min: 0 |
| No Rotations | Toggle | do not rotate to the target to burn them | default: true |
| Ignore Walls | Toggle | burn things through walls | default: true |


### LAVA Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| No Lava Already Burning | Toggle | Do not Lava already burning entities | default: false |
| Lava Placement Tick Delay | Number | Tick Delay for lava placement | default: 0; min: 0 |
| Pickup Lava | Toggle | pickup lava after placing | default: true |
| Lava Pickup Tick Delay | Number | Tick Delay for lava pickup | default: 2; min: 0 |


### BurnEverything Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Lava/Burn-Everything | Toggle | Lava or set fire to all the blocks. Creative mode recommended. | default: false |
| Target Flammable Only | Toggle | Lava or set fire to only the flammable blocks. | default: true |
| Burn Only Above Player Y Level | Toggle | Lava or set fire to only the blocks above your Y level. | default: true |
| Blocks to Skip | Block list | Skips burning these blocks. | — |


[Back to top](#trouserstreak)

---

## LecternCrash

CURRENTLY NOT WORKING | Enable/Disable LecternCrash button. Crashes 1.18.X vanilla servers and possibly below

No exposed settings were found in this module.


[Back to top](#trouserstreak)

---

## MaceKill

Makes the Mace powerful when swung. Can also bypass totem usage.

**Settings:** Values higher than 22fall/4spam only work on Paper/Spigot: 7, Totem Bypass (PAPER ONLY): 3

### Values higher than 22fall/4spam only work on Paper/Spigot

| Setting | Kind | Description | Notes |
|---|---|---|---|
| swing arm | Toggle | — | default: true |
| Disable When Blocked | Toggle | Does not send movement packets if the attack was blocked. (prevents death) | default: true |
| Fall height | Number | Simulates a fall from this distance | default: 22; min: 1; max: 169; slider: 1, 169 |
| # spam packets | Number | 4 required for max vanilla teleport of 22 blocks. 10 blocks distance per packet allowed in Paper. | default: 4; min: 1; slider: 1,17 |
| Use Offset | Toggle | Attempts to prevent fall damage even on packet hiccups. | default: true |
| Horizontal Offset | Number | How much to offset the player after teleports. | default: 0.05; min: 0 |
| Y Offset | Number | You need some of this to prevent death. | default: 0.01; min: 0 |


### Totem Bypass (PAPER ONLY)

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Bypass totems | Toggle | Max ~9 spam packets for this to work. Settings example: 49 fall height, 8 spam packet, 3 attack, 20 height increase. | default: false |
| # of Attacks | Number | This many attacks. | default: 3; min: 0; slider: 1, 3 |
| Height Increase | Number | Blocks distance to increase from the last attack | default: 9; min: 1; max: 100; slider: 1, 100 |


[Back to top](#trouserstreak)

---

## multi-use

Uses an item multiple times per item use

**Settings:** Rate: 1

### Rate

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Extra uses per use | Number | Amount of extra uses per use | default: 1; min: 1 |


[Back to top](#trouserstreak)

---

## packet-delay

Allows you to delay certain packets.

**Settings:** General: 4

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| SEND-packets | Packet list | Client-to-server packets to cancel. | — |
| RECEIVE-packets | Packet list | Server-to-client packets to cancel. | — |
| SEND delay (ticks) | Number | The amount of ticks before packet is sent. | default: 0; min: 0; slider: 0,100 |
| RECEIVE delay (ticks) | Number | The amount of ticks before packet is received. | default: 0; min: 0; slider: 0,100 |


[Back to top](#trouserstreak)

---

## PlayerAlarms

Plays an alarm sounds when a player joins or is now in render distance.

**Settings:** General: 2, Player Joining Server: 7, Player Entering Render Distance: 8

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Alarm on Player in Render Distance | Toggle | rings alarms when player enters render distance | default: true |
| Alarm on Player Joining Server | Toggle | rings alarms when player joins server | default: true |


### Player Joining Server

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Use Names List | Toggle | Watch out for these people | default: false |
| Names To Watch Out For | Text list | Text lines to display | — |
| Amount Of Rings | Number | How many times the alarm will ring when someone joins. | default: 5; min: 1; slider: 1, 10 |
| Delay Between Rings (ticks) | Number | The delay between rings (in ticks). | default: 20; min: 1; slider: 1, 100 |
| Volume | Number | The volume of the sound. | default: 1.0; slider: 0.0, 1.0 |
| Pitch | Number | The pitch of the sound. | default: 1.0; slider: 0.5, 2.0 |
| Sound to play (pick one) | Sound list | The sound to play when a player joins. Just pick one. | — |


### Player Entering Render Distance

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Text Notification | Toggle | Puts a notification in chat about who came into render distance. | default: true |
| Use Names List | Toggle | Watch out for these people | default: false |
| Names To Watch Out For | Text list | Text lines to display | — |
| Amount Of Rings | Number | How many times the alarm will ring when someone joins. | default: 2; min: 1; slider: 1, 10 |
| Delay Between Rings (ticks) | Number | The delay between rings (in ticks). | default: 20; min: 1; slider: 1, 100 |
| Volume | Number | The volume of the sound. | default: 1.0; slider: 0.0, 1.0 |
| Pitch | Number | The pitch of the sound. | default: 1.0; slider: 0.5, 2.0 |
| Sound to play (pick one) | Sound list | The sound to play when a player joins. Just pick one. | — |


[Back to top](#trouserstreak)

---

## PortalGodMode

Makes you invincible after you walk through a portal. You will not be able to move while invincible until you disable the god mode.

No exposed settings were found in this module.


[Back to top](#trouserstreak)

---

## projectile-teleport

Teleport to entities to launch a projectile at them with high velocity. Works best on Paper servers.

**Settings:** General: 3, Targeting: 2, Teleport Options: 6, Bow Options: 2

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| projectile-items | Item list | Which items to apply extra velocity to. | — |
| interact-amount | Number | — | default: 1; min: 0 |
| BoatNoclip skip collision check | Toggle | If BoatNoclip is on and you are in a boat skip collision checks for blocks. | default: true |


### Targeting

| Setting | Kind | Description | Notes |
|---|---|---|---|
| entities | Entity list | Entities to target. | default: EntityType.PLAYER |
| Attack Friends | Toggle | — | default: false |


### Teleport Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| # spam packets | Number | — | default: 8; min: 0 |
| teleport-height | Number | Teleport you up to this high for increased velocity for projectiles. | default: 60.0; min: 5.0 |
| max-distance | Number | Teleport you up to this far to targets. | default: 60.0; min: 5.0 |
| Above target offset | Number | Offset you this much above the target. | default: 0.01; min: 0 |
| Horizontal Offset | Number | Offset you this much from the start position. | default: 0.05; min: 0.001 |
| Y Offset | Number | Offset you this much from the start position. | default: 0.01; min: 0.001 |


### Bow Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Bow Machinegun | Toggle | Automatically fires arrows while holding bow. | default: true |
| charge-ticks | Number | Ticks to charge bow before firing. | default: 4; min: 4; slider: 4,60 |


[Back to top](#trouserstreak)

---

## ProjectileLauncher

Teleports backward on item use (pearl/potion) to safe furthest position.

**Settings:** Legacy Mode (Servers 1.20.6 and below): 2, General: 4, Teleport Options: 9, Bow Options: 2

### Legacy Mode (Servers 1.20.6 and below)

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Legacy Mode | Toggle | Original jitter based BowInstaKill that consumes hunger. DOES NOT WORK ON ALL PAPER SERVERS. May work on super old Paper versions. | default: false |
| Multiplier | Number | Higher values make success more likely at the cost of more hunger. | default: 90; min: 1; slider: 1,300 |


### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| TP Mode | Dropdown | Send you backwards or forward for the extra velocity. | default: tpMode.Reverse |
| Compatibility Mode | Dropdown | Vanilla = 22 blocks, Paper = more blocks | default: Mode.Vanilla |
| projectile-items | Item list | Which items to apply extra velocity to. | — |
| BoatNoclip skip collision check | Toggle | If BoatNoclip is on and you are in a boat skip collision checks for blocks. | default: true |


### Teleport Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Min Distance | Number | The teleport is only valid if it's this far away. | default: 2.0; min: 0.5; slider: 0.5,21.9 |
| # spam packets (VANILLA) | Number | — | default: 4; min: 1; slider: 1,5 |
| Max Distance (VANILLA) | Number | — | default: 21.9; min: 1.0; slider: 1.0,21.9 |
| # spam packets (PAPER) | Number | — | default: 15; min: 1; slider: 1,17 |
| Max Distance (PAPER) | Number | — | default: 149.0; min: 1.0; slider: 1.0,169.0 |
| Horizontal Offset | Number | Offset you this much from the home position. | default: 0.05; min: 0 |
| Y Offset | Number | Offset you this much from the home position. | default: 0.001; min: 0 |
| Horizontal Fallback Direction | Toggle | Use flat horizontal reverse if angled fails (ceiling/floor scenarios). Use forward teleport if reverse fails and vice/versa. | default: true |
| Opposite Fallback Direction | Toggle | Use forward teleport if reverse fails and vice/versa. | default: true |


### Bow Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Bow Machinegun | Toggle | Automatically fires arrows while holding bow. | default: true |
| charge-ticks | Number | Ticks to charge bow before firing. More ticks adds a little velocity. | default: 20; min: 4; slider: 4,60 |


[Back to top](#trouserstreak)

---

## RedstoneNuker

Breaks redstone, to keep you safe when placing TNT.

**Settings:** General: 14, Render: 8, AutoTool: 4

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| shape | Dropdown | The shape of nuking algorithm. | default: Shape.Sphere |
| mode | Dropdown | The way the blocks are broken. | default: Mode.All |
| range | Number | The break range. | default: 4; min: 0 |
| up | Number | The break range. | default: 1; min: 0 |
| down | Number | The break range. | default: 1; min: 0 |
| left | Number | The break range. | default: 1; min: 0 |
| right | Number | The break range. | default: 1; min: 0 |
| forward | Number | The break range. | default: 1; min: 0 |
| back | Number | The break range. | default: 1; min: 0 |
| delay | Number | Delay in ticks between breaking blocks. | default: 0 |
| max-blocks-per-tick | Number | Maximum blocks to try to break per tick. Useful when insta mining. | default: 1; min: 1; slider: 1, 6 |
| sort-mode | Dropdown | The blocks you want to mine first. | — |
| swing-hand | Toggle | Swing hand client side. | default: true |
| blocks | Block list | Blocks to remove. | — |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| bounding-box | Toggle | Enable rendering bounding box for Cube and Uniform Cube. | default: true |
| nuke-box-mode | Dropdown | How the shape for the bounding box is rendered. | default: ShapeMode.Lines |
| side-color | Color | The side color of the bounding box. | — |
| line-color | Color | The line color of the bounding box. | — |
| broken-blocks | Toggle | Enable rendering bounding box for Cube and Uniform Cube. | default: true |
| nuke-block-mode | Dropdown | How the shapes for broken blocks are rendered. | default: ShapeMode.Both |
| side-color | Color | The side color of the target block rendering. | — |
| line-color | Color | The line color of the target block rendering. | — |


### AutoTool

| Setting | Kind | Description | Notes |
|---|---|---|---|
| prefer | Dropdown | Either to prefer Silk Touch, Fortune, or none. | default: EnchantPreference.None |
| anti-break | Toggle | Stops you from breaking your tool. | default: false |
| anti-break-percentage | Number | The durability percentage to stop using a tool. | default: 10; range: 1, 100; slider: 1, 100 |
| switch-back | Toggle | Switches your hand to whatever was selected when releasing your attack key. | default: false |


[Back to top](#trouserstreak)

---

## RemoteEnderChest

Access your enderchest anywhere and move freely while it is open.

**Settings:** EnderChest GUI: 4, RemoteEnderChest: 3

### EnderChest GUI

| Setting | Kind | Description | Notes |
|---|---|---|---|
| hide-screen | Toggle | Ender Chest gui is hidden unless holding GUI Key. | default: true |
| cancel CloseScreenS2CPacket | Toggle | Cancels CloseScreenS2CPacket when using ender chest. May make the GUI stay open more reliably. | default: true |
| screen-x | Number | X offset for ender chest screen. | default: 0; slider: 0, 1024 |
| screen-y | Number | Y offset for ender chest screen. | default: 0; slider: 0, 1024 |


### RemoteEnderChest

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Left Mouse button cooldown. | Number | Restricts button usage to once every this many ticks | default: 0; min: 0 |
| Right Mouse button cooldown. | Number | Restricts button usage to once every this many ticks | default: 5; min: 0 |
| allow-airplace | Toggle | Place blocks at the end of your reach when aiming at the air and GUI is open. | default: false |


[Back to top](#trouserstreak)

---

## shulker-dupe

ShulkerDupe only works in vanilla, forge, and fabric servers version 1.19 and below.

**Settings:** AutoTool: 1

### AutoTool

| Setting | Kind | Description | Notes |
|---|---|---|---|
| UsePickaxeWhenDupe | Toggle | Uses Pickaxe when breaking shulker. | default: true |


[Back to top](#trouserstreak)

---

## SpearKill

Increases spear damage! Lunge mode uses velocity and Blink mode delays packets. Thank you to Kimtaeho for Blink mode!

**Settings:** General: 5, Blink Lunge Options: 3, Blink Options: 4, Lunge Options: 7

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Disable NoFall While Charging | Toggle | Prevents fall damage when lunging downward quickly. | default: true |
| Mode | Dropdown | Lunge=velocity boost, Blink=packet delay. | default: Mode.Lunge |
| Max Targeting Range | Number | How far in blocks that entities can still be targeted. | default: 256; min: 0; slider: 0, 512 |
| Target List Mode | Dropdown | Whitelist = only target these entities, Blacklist = don't target these entities | default: TargetListMode.Blacklist |
| Target Entities | Entity list | Entities to whitelist/blacklist | — |


### Blink Lunge Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Blink+Lunge | Toggle | Combine Blink mode with velocity based lunging. | default: false |
| Lunge Strength | Number | Velocity applied towards target | default: 1.0; min: 0.1; slider: 0.1, 2.0 |
| Lunge Delay | Number | Ticks to charge before lunging | default: 15; min: 1; slider: 1, 30 |


### Blink Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Flush Range | Number | Distance to target when flush occurs (blocks) | default: 3.0; min: 1.0; slider: 1.0, 10.0 |
| Force Flush Distance | Number | Distance to force a flush | default: 9.5; min: 1.0; slider: 1.0, 20.0 |
| Aimbot | Toggle | Lock on to target | default: true |
| Distance Boost | Number | Extra blocks to add to start position (extends the travel distance) | default: 0.0; min: 0.0; slider: 0.0, 10.0 |


### Lunge Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Lunge From Above | Toggle | Lunge to a point above target first, then to target. | default: false |
| Above Height | Number | Blocks above target center. | default: 10.0; min: 5; slider: 5, 50 |
| Above Height Trigger Distance | Number | If within this distance of the above target position, start the lunge toward the target. | default: 3.0; min: 1; slider: 1, 10 |
| SpearVelocity | Number | The amount of velocity applied to the player, in the direction of the target. | default: 5; min: 0; slider: 1, 10 |
| Stop on target | Toggle | Stops the lunge when you reach the target. | default: true |
| Stop Distance | Number | Distance between your hitbox and the entities hitbox to attempt to stop at. | default: 2; min: 0; slider: 0, 10 |
| Lunge Delay Modifier | Number | Wait % amount of time until spear is ready before lunge. | default: 100; min: 0; slider: 0, 100 |


[Back to top](#trouserstreak)

---

## StatsHud

Displays player statistics on screen.

**Settings:** General: 9, Sync: 2, Order and Formatting: 2, Stats: 21

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| scale | Number | Scale of the HUD text (1.0 = normal, 0.5 = half size, 2.0 = double size). | default: 1.0; min: 0.1; slider: 0.1, 10.0 |
| text-color | Color | Color of the HUD text. | — |
| text-shadow | Toggle | — | default: true |
| background | Toggle | Show a background behind the HUD. | default: true |
| background-color | Color | Background color. | — |
| padding | Number | Background padding around text. | default: 2; min: 0; slider: 0, 10 |
| pos-x | Number | X position of the HUD. | default: 10; min: 0; slider: 0, 2000 |
| pos-y | Number | Y position of the HUD. | default: 10; min: 0; slider: 0, 2000 |
| update-interval | Number | Update stats every X ticks (20 ticks = 1 second). | default: 20; min: 1; slider: 1, 200 |


### Sync

| Setting | Kind | Description | Notes |
|---|---|---|---|
| auto-sync | Toggle | Automatically request stats from server by sending a packet. | default: true |
| sync-delay | Number | Delay between sync packets (seconds). | default: 5; min: 1; slider: 1, 300 |


### Order and Formatting

| Setting | Kind | Description | Notes |
|---|---|---|---|
| stat-order | Text list | Order stats appear in HUD. Default: playtime, distancetravelled, blocksbroken, mobskilled, playerkills, itemscrafted, itemsused, itemspickedup, deaths, timesincedeath, timesincesleep | — |
| hourly-rates | Toggle | Show hourly rates for stats. Based on total play time. | default: false |


### Stats

| Setting | Kind | Description | Notes |
|---|---|---|---|
| play-time | Toggle | Show total play time. | default: true |
| distance-travelled | Toggle | Show distance travelled. | default: true |
| blocks-broken | Toggle | Show blocks broken count. | default: true |
| blocks-broken-count-mode | Dropdown | The mode for counting Blocks. | default: bModes.DoNotCount |
| blocks | Block list | — | — |
| mobs-killed | Toggle | Show total mobs killed. | default: true |
| mobs-killed-count-mode | Dropdown | The mode for counting Mobs. | default: eModes.DoNotCount |
| mobs | Entity list | — | — |
| players-killed | Toggle | — | default: true |
| items-crafted | Toggle | Show items crafted count. | default: true |
| items-crafted-count-mode | Dropdown | The mode for counting crafted Items. | default: cModes.DoNotCount |
| items-crafted | Item list | — | — |
| items-used | Toggle | Show items used count. | default: true |
| items-used-count-mode | Dropdown | The mode for counting used Items. | default: uModes.DoNotCount |
| items-used | Item list | — | — |
| items-picked-up | Toggle | Show items picked up count. | default: true |
| items-picked-up-count-mode | Dropdown | The mode for counting Items. | default: iModes.DoNotCount |
| items-picked-up | Item list | — | — |
| deaths | Toggle | — | default: true |
| time-since-death | Toggle | Show time since last death. | default: true |
| time-since-sleep | Toggle | Show time since last sleep. | default: true |


[Back to top](#trouserstreak)

---

## Storage-Looter

Steals stuff from containers around you.

**Settings:** General: 9, Auto Open Options: 8, Steal On Tick Options: 2, Items: 12

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Disable on Disconnect | Toggle | Disables module on disconnecting | default: true |
| Stop Looting on Full Inv | Toggle | Disables looting when inventory is full | default: false |
| Swap Lesser Stacks for Better Stacks | Toggle | Applies to the Food, Block, And Wood item lists as well as equipment selected in the Items with limits list. | default: true |
| Move Overlimit Items to Container | Toggle | If enabled, items over the set limits will be moved to the container if there are empty slots. | default: true |
| Move Junk Items to Container | Toggle | If enabled, items over the set limits will be moved to the container if there are empty slots. | default: true |
| Junk Items | Item list | Select the items to get rid of. | — |
| Items not on a List are Junk | Toggle | If enabled, items not listed in the item lists (excluding the junk list) are treated as junk items. | default: false |
| Containers to loot from | Item list | Select the containers to loot. | — |
| Max Clicks Per Tick | Number | Maximum number of clicks per tick when moving items. | default: 100; slider: 1, 500 |


### Auto Open Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Auto Open Storage Containers | Toggle | Opens and loots storage containers within reach automatically. | default: true |
| delay between opens | Number | Delay in ticks between opening chests. | default: 5; min: 0; slider: 0, 20 |
| held open delay | Number | Delay in ticks for how long the chest is held open. | default: 10; min: 0; slider: 0, 20 |
| Reach Shape | Dropdown | the shape of your reach | default: Modes.Sphere |
| Sphere Range | Number | Your Range, in blocks. | default: 5; min: 1; slider: 1, 5 |
| Box Range | Number | Your Range, in blocks. | default: 4; min: 1; slider: 1, 4 |
| Swing Hand | Toggle | Do or Do Not swing hand when opening chests. | default: false |
| rotate | Toggle | Faces the containers being opened server side. | default: false |


### Steal On Tick Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Steal On Tick | Toggle | Steals the items on tick from already open containers. | default: true |
| AutoSteal Delay | Number | Delay in ticks between stealing items from open containers. | default: 1; slider: 0, 20 |


### Items

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Min Lootable Stack Size % | Number | Minimum percentage to a full stack that is eligible for looting (0-100) | default: 0; slider: 0, 100 |
| Items with limits to loot | Item list | Select the items to loot. | — |
| Hide Item Limits Setting | Toggle | Prevent menu too big. | default: true |
| Item Limits | Text list | List of Limits for Items. Order the limits in order of the Loot Items list and put a note with the limit for the item. | — |
| Blocks to Loot | Item list | Select the blocks to loot. | — |
| Block Limit | Number | Limit on amount of blocks to loot. | default: 384; min: 0; slider: 0, 2304 |
| Wood Items to Loot | Item list | Select the wood items to loot. | — |
| Wood Items Limit | Number | Limit on amount of wood items to loot. | default: 64; min: 0; slider: 0, 2304 |
| Food Items to Loot | Item list | Select the food items to loot. | — |
| Food Items Limit | Number | Limit on amount of food items to loot. | default: 64; min: 0; slider: 0, 2304 |
| Miscellaneous items to Loot | Item list | Select the miscellaneous items to loot. | — |
| Misc Items Limit | Number | Limit on amount of misc items to loot. | default: 64; min: 0; slider: 0, 2304 |


[Back to top](#trouserstreak)

---

## SuperInstaMine

Attempts to instantly mine blocks. Modified to be able to break many blocks at a time.

**Settings:** General: 9, Render: 4

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| List Mode | Dropdown | Whether to break or not break the block list. | default: listModes.blacklist |
| Blocks to Skip | Block list | Skips instamining this block. | — |
| Blocks to Break | Block list | Only instamine this block. | — |
| Break Modes (Range) | Number | The range around the center block to break more blocks | default: 0; min: -1; max: 7; slider: -1,7 |
| AutoOrientBreakDirection | Toggle | For Break Mode 3 and 4. Automatically chooses whether to break upright or horizontal. | default: true |
| Break Direction Mode | Dropdown | For Break Mode 3 and 4. Choose whether to break upright or horizontal. | default: Modes.Vertical |
| delay | Number | The delay between breaks. | default: 0; min: 0 |
| Swing Hand | Toggle | Do or Do Not swing hand when instamining. | default: true |
| rotate | Toggle | Faces the blocks being mined server side. | default: true |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| render | Toggle | Renders a block overlay on the block being broken. | default: true |
| shape-mode | Dropdown | How the shapes are rendered. | default: ShapeMode.Both |
| side-color | Color | The color of the sides of the blocks being rendered. | — |
| line-color | Color | The color of the lines of the blocks being rendered. | — |


[Back to top](#trouserstreak)

---

## teleport

Teleports you to where you are aiming.

**Settings:** General: 3, Render: 6

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| reach | Number | Reach | default: 48; slider: 8,96 |
| timer | Number | The multiplier value for speed of movement. | default: 2; slider: 1,10 |
| tp-ontop-of-liquid | Toggle | TP you ontop of, or through the liquids. | default: true |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| render | Toggle | Renders a block overlay where you will be teleported. | default: true |
| shape-mode | Dropdown | How the shapes are rendered. | default: ShapeMode.Both |
| side-color-solid-block | Color | The color of the sides of the blocks being rendered. | — |
| line-color-solid-block | Color | The color of the lines of the blocks being rendered. | — |
| side-color-non-solid | Color | The color of the sides of the blocks being rendered. | — |
| line-color-non-solid | Color | The color of the lines of the blocks being rendered. | — |


[Back to top](#trouserstreak)

---

## TPAura

Teleport to entities to attack them.

**Settings:** General: 6, Teleport Options: 7, Totem Bypass (PAPER ONLY): 3

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| swing arm | Toggle | — | default: true |
| attack-delay | Number | Ticks between entity attacks. | default: 0; min: 0 |
| entities | Entity list | Entities to attack. | default: EntityType.PLAYER |
| Attack Friends | Toggle | — | default: false |
| Compatibility Mode | Dropdown | Vanilla = 22 blocks reach, Paper = possible 99 blocks reach, able to send more packets | default: Mode.Vanilla |
| BoatNoclip skip collision check | Toggle | If BoatNoclip is on and you are in a boat skip collision checks for blocks. | default: true |


### Teleport Options

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Clip up | Toggle | Clips upward to do a Mace Smash and get around obstacles. There isn't enough packets for this in vanilla mode. | default: true |
| # spam packets to send (VANILLA) | Number | How many packets to send before actual movements. | default: 4; min: 1; slider: 1,5 |
| Max Distance (VANILLA) | Number | Maximum range. | default: 22.0; min: 1.0; slider: 1.0,22.0 |
| # spam packets to send (PAPER) | Number | How many packets to send before actual movements. | default: 8; min: 1; slider: 1,20 |
| Max Distance (PAPER) | Number | Maximum range. | default: 49.0; min: 1.0; slider: 1.0,99.0 |
| Horizontal Offset | Number | How much to offset the player after teleports. | default: 0.05; min: 0.001 |
| Y Offset | Number | How much to offset the player after teleports. | default: 0.01; min: 0.001 |


### Totem Bypass (PAPER ONLY)

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Bypass totems (Mace) | Toggle | Teleport pathway is simplified for this to work. Settings example: 49 distance, 8 spam packet, 2 attack, 20 height increase. | default: false |
| # of Attacks | Number | This many attacks. 3 attacks may not work due to packet limits | default: 2; min: 0; slider: 1, 3 |
| Height Increase | Number | Blocks distance to increase from the last attack | default: 9; min: 1; max: 100; slider: 1, 100 |


[Back to top](#trouserstreak)

---

## TPFly

Teleports you to flyyyyyyyyy!

**Settings:** General: 11

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| mode | Dropdown | the mode | default: Modes.Normal |
| range | Number | The maximum distance you can teleport. | default: 5; min: 1 |
| UpRange | Number | UpwardRange | default: 4; min: 1 |
| DownRange | Number | DownwardRange | default: 4; min: 1 |
| Acceleration | Toggle | Acceleration on/off | default: true |
| Acceleration | Number | The Acceleration. | default: 1; min: 1 |
| UpAcceleration | Number | The upward Acceleration. | default: 1; min: 1 |
| DownAcceleration | Number | The downward Acceleration. | default: 1; min: 1 |
| AntiKick | Toggle | AntiKick on/off | default: true |
| delay | Number | The amount of delay, in ticks, between toggles. | default: 20; slider: 0, 60 |
| off-time | Number | The amount of delay, in ticks, that TPFly is toggled off. | default: 3; slider: 0, 200 |


[Back to top](#trouserstreak)

---

## TrailMaker

Automatically places blocks behind you.

**Settings:** General: 5

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Trail Blocks | Block list | Selected blocks for building trails. If you are holding any of these, they will be placed. | default: Blocks.TNT |
| Height | Number | How tall the block placement should go. | default: 1; min: 1 |
| Width | Number | How wide the block placement should be. | default: 1; min: 1; slider: 1,4 |
| Placement Delay (Seconds) | Number | How long between placements. | default: 0; min: 0 |
| How Long to Attempt Placement (Ticks) | Number | How many ticks to attempt block placing at the location | default: 5; min: 1 |


[Back to top](#trouserstreak)

---

## TrouserBuild

Can build either horizontally and vertically according to a 5x5 grid centered on the block you are aiming at.

**Settings:** General: 6, Render: 4

### General

| Setting | Kind | Description | Notes |
|---|---|---|---|
| Blocks to not use | Block list | Do not use these blocks for building. | — |
| AutoOrientation | Toggle | Automatically chooses whether to build upright or horizontal. | default: true |
| mode | Dropdown | the mode | default: Modes.Vertical |
| Range | Number | Your Range, in blocks. Do not increase past max. Turn it down if not using the Reach module. | default: 3; slider: 1,5 |
| AttemptPlacementLoops | Number | Loops placement at the unoccupied block positions this many times to ensure all blocks are placed serverside. | default: 3; slider: 1, 10 |
| TickDelayPerRow | Number | Delays placement by this many ticks per row from top to bottom. | default: 1; slider: 0, 10 |


### Render

| Setting | Kind | Description | Notes |
|---|---|---|---|
| render | Toggle | Renders a block overlay where the center of the build will be. | default: true |
| shape-mode | Dropdown | How the shapes are rendered. | default: ShapeMode.Both |
| side-color | Color | The color of the sides of the blocks being rendered. | — |
| line-color | Color | The color of the lines of the blocks being rendered. | — |


[Back to top](#trouserstreak)

---
