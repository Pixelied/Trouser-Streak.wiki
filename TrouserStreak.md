# TrouserStreak

> [[Home]] · [[TrouserStreak]] · [[TrouserHunting]] · [[TrouserOP-Creative|TrouserOP/Creative]] · [[Commands]]

This page matches the **TrouserStreak** category in the Meteor Client modules menu.

## Index

- [Aim Bot](#aim-bot)
- [AnHero](#anhero)
- [Attribute Swap](#attribute-swap)
- [AutoDrop](#autodrop)
- [AutoLavaCaster](#autolavacaster)
- [AutoMountain](#automountain)
- [AutoStaircase](#autostaircase)
- [AutoTnt](#autotnt)
- [Auto Wither](#auto-wither)
- [BetterAutoSign](#betterautosign)
- [BetterScaffold](#betterscaffold)
- [BlockListMineCommand](#blocklistminecommand)
- [BoatKill](#boatkill)
- [BoatNoclip](#boatnoclip)
- [Book And Quill Dupe](#book-and-quill-dupe)
- [BungeeSpoofer](#bungeespoofer)
- [Crossbow Machine Gun](#crossbow-machine-gun)
- [FreeBoatRide](#freeboatride)
- [FlightAntikick](#flightantikick)
- [InfiniteElytra](#infiniteelytra)
- [Infinite Reach](#infinite-reach)
- [InfiniteTools](#infinitetools)
- [Inventory Dupe](#inventory-dupe)
- [InstaMineNuker](#instaminenuker)
- [InstaSafetyBox](#instasafetybox)
- [ItemTractorBeam](#itemtractorbeam)
- [KnockBackModifier](#knockbackmodifier)
- [LavaAura](#lavaaura)
- [LecternCrash](#lecterncrash)
- [MaceKill](#macekill)
- [MultiUse](#multiuse)
- [Packet Delay](#packet-delay)
- [PlayerJoinedAlarm](#playerjoinedalarm)
- [PortalGodMode](#portalgodmode)
- [ProjectileLauncher](#projectilelauncher)
- [Projectile Teleport](#projectile-teleport)
- [RedstoneNuker](#redstonenuker)
- [RemoteEnderChest](#remoteenderchest)
- [ShulkerDupe](#shulkerdupe)
- [SpearKill](#spearkill)
- [StatsHud](#statshud)
- [StorageLooter](#storagelooter)
- [SuperInstaMine](#superinstamine)
- [Teleport](#teleport)
- [TPAura](#tpaura)
- [TPFly](#tpfly)
- [TrailMaker](#trailmaker)
- [TrouserBuild](#trouserbuild)

## Aim Bot

Locks your view onto the LivingEntity that you were aiming at when the module is activated. (requested by DXRK-0078 in [Issue: 169](https://github.com/etianl/Trouser-Streak/issues/169))

---

## AnHero

Become An Hero! (Credits to etianl :D)

---

## Attribute Swap

Swaps the current main hand item with another item on the hotbar for a single tick when you attack an entity. The attributes from the target item you are swapping to will be applied to the item you are swapping from. (Credits to [DonKisser](https://github.com/DonKisser) for this module! Their inspiration was this video: https://www.youtube.com/watch?v=q99eqD_fBqo)

---

## AutoDrop

Drops the stack in your selected slot, or choose a slot to dump. (Credits to etianl :D)

---

## AutoLavaCaster

Timer based lavacasting bot. Aim at the top of the block you want to cast on and activate the module. (Credits to etianl :D) 

It places lava, then after an amount of time removes the lava, places the water after a specified delay, removes it after a specified delay, it will build the mountain upward, tower you up and repeat. 
 
**AutoLavaCaster Notes:**\
By default the timings are based on the last set of stairs made with AutoMountain! (UseLastMountain mode)
- UseLastMountain timing mode calculates the flow rate correctly if the top of the mountain is a 45 degree angle and the rest is going straight down to the ground.
- Do not disable AutoMountain before done building the mountain you want to cast on, it can break the timing for the above option. Pause by pressing useKey if you intend to make more stairs on that mountain.
- The FortyFiveDegreeStairs timing mode estimates based on 45degree stairs down to sealevel(Y63), or down to Y-60 if you are below Y64.
- The ChooseBottomY timing mode estimates time based on 45degree stairs going down to the Y level you set.
- If you insist upon **not** starting AutoMountain paused, you can get the correct timing for the UseLastLowestBlockfromAutoMountain in AutoLavaCaster by
  1: ENABLE ResetLowestBlockOnDEACTIVATE in AutoLavaCaster and
  2: DISABLE ResetLowestBlockOnACTIVATE in AutoMountain.
  This will return the lowest block placed with AutoMountain until AutoLavacast is used.
- You can reset lowestblock after doing the above by enabling and disabling AutoLavaCaster or by pressing the button in AutoMountain options.
- **Do not use Timer with this module.**
- Rotating your character will break AutoLavaCaster. Disable rotate options in Freecam, Killaura, and any others that will rotate you when casting.
- The timing will break if the server is under 15TPS.
- If using AutoPosition and only slightly standing on a block (as far off the edge as you can get holdingshift) it will break.

---

## AutoMountain

Builds stairs for making lavacasts! (Credits to etianl :D)(Loosely based on the AutoStaircase from [Frostburn Client](https://github.com/evaan/FrostBurn))

Includes a "MountainMakerBot" option! https://www.youtube.com/watch?v=EbZs6FZrNjg

**AutoMountain Controls:**
- MouseTurn option on by default allows stairs building to be controlled by look direction.
- UseKey (Right Click) starts and pauses mountain building.
- Left and RightKeys turn stairs building.
- ForwardKey makes stairs up, Back Key makes stairs down.
- JumpKey adjusts spacing of stairs according to the OnDemandSpacing value.
- Start building, then hold SneakKey and also hold Left or RightKey as well to build stairs diagonally. Release left or right key first to continue building in the direction you were prior.

---

## AutoStaircase

Builds stairs upward in the direction you are facing by running forward and jumping. (Credits to [majorsopa](https://github.com/majorsopa) for writing the original in the [Frostburn Client](https://github.com/evaan/FrostBurn). I just made it work good)

---

## AutoTnt

Automatically ignites tnt you placed. It will either be ignited immediately or after some ticks. (Credits to etianl :D)

---

## Auto Wither

This allows you to build withers with just one click! (Skidded the module from here [Source](https://github.com/Germanminer/MeteorServerUtils/blob/master/src/main/java/com/example/addon/modules/AutoWither.java). Made by [Germanminer](https://github.com/Germanminer)!
Thank them for their efforts!)

---

## BetterAutoSign

Automatically writes signs with the text you specify. Includes a "Sign Aura" option which rewrites all the surrounding signs. (Credits to Meteor-Tweaks for BetterAutoSign, and to [stever9487](https://github.com/stever9487) for the Sign Aura based off of Meteor Rejects' Chest Aura.)

---

## BetterScaffold

Give you more options for scaffolding such as bigger range. (Credits to Meteor-Tweaks)

---

## BlockListMineCommand

Adds a custom Baritone #mine command to your message history containing all the blocks in a blocklist that are near you. Press T then up arrow, then ENTER key to execute the command. BETTER CHAT module is recommended for infinitely long commands. (Credits to etianl :D)

---

## BoatKill

Kills passengers in a boat using funny packets. Is patched in Minecraft 1.21.2. (Credits to [filepile](https://github.com/not-filepile) for writing this and [Nxyi](https://github.com/Nxyi) for making it only kill the passenger!)

---

## BoatNoclip

Allows you to disable clipping of blocks when you are in a boat. Currently only tested to be working in Paper servers of Minecraft version 1.21.11. It likely works in more servers too! (Credits to [agreed](https://github.com/aisiaiiad): [PR179](https://github.com/etianl/Trouser-Streak/pull/179)

---

## Book And Quill Dupe

Overflows data in a book's title to cause dupes and chunk bans. (Credits to [Thorioum](https://github.com/Thorioum)!)

---

## BungeeSpoofer

Allows you to join servers with an exposed bungeecord backend. (Thank you [DAMcraft](https://github.com/DAMcraft/MeteorServerSeeker))

---

## Crossbow Machine Gun

Turns your crossbow into a machine gun. Hold right click to activate! (Credits to [agreed](https://github.com/aisiaiiad) for making this!)

---

## FreeBoatRide

Gives fun boat rides to your passengers. It only works well on Paper servers with no anticheat.\
**Try giving your friend a boat ride, it will be fun I promise.**

---

## FlightAntikick

Moves you down on a tick-based timer. Added in due to the lack of a "Normal" mode antikick for velocity Flight in MeteorClient. Bind it to the same key as Flight. (Credits to etianl :D)

---

## InfiniteElytra

Automatically toggles Elytra on/off to conserve durability and auto-uses rockets maintaining flight. (Written by etianl with inspiration from this video https://www.youtube.com/watch?v=WYIMsWBxIhI)

---

## Infinite Reach

Allows you to do things at a further distance than would normally be allowed. It relys on sending packets to allow you to blink to the target and back while attacking.
(Thank you to [agreed](https://github.com/aisiaiiad) for the origina! I just added handling for things other than attacking)

**Important notes:**
- While using this you may rarely take fall damage.
- If MaceKill is enabled with this you will not blink back to the start position, or it may not work at all if you are attacking with a mace.
- "Clip up" option is not available with vanilla mode because those servers do not allow enough movement packets.
- If "Clip up" is enabled and "Home Teleport" is disabled and you are NOT using a Mace you will likely die to fall damage.

**Fall damage while flying can be avoided if attacking with a Mace because it will always Mace Smash when you are flying above the target.**\
***This allows you to do Mace Smashes from a long range on vanilla servers!***

---

## InfiniteTools

Swaps to a junk version of the same tool you are using to conserve durability. (This was written based on the AttributeSwap module. Thank you to therandomdude for the idea! https://github.com/etianl/Trouser-Streak/issues/134)

---

## Inventory Dupe

Enables a Dupe button which duplicates things in your crafting slots. **Only works on Minecraft servers on version 1.17.** (Credit to ItsVen and Da0neDatGotAway for creation of the dupe, and to B2H990 for making the fabric mod.)

---

## InstaMineNuker

Sends packets to instantly mine the blocks around you until they are gone. There is an option in it to make it only target instamineable blocks. (Credits to etianl and to Meteor Client as well as Meteor Rejects for some borrowed code)

---

## InstaSafetyBox

Places a box around you for safety using the hardest blocks available in your hotbar. (Credits to etianl :D)

---

## ItemTractorBeam

Sucks up items from a very far distance using hunger points. Only works well for items on the same Y level. (Code based off of the InstaKill by Saturn5Vfive!)\
**Use this to get your netherite that is floating in lava! You will not burn if lava position is your Y-1.**

---

## KnockBackModifier

Modifies the direction of the knockback that you inflict. Requires you to be sprinting or using a knockback enchanted item.
This can be used to knock your target towards yourself, or to the side which would greatly affect their accuracy when pvping.

Made by etianl based on the method described by Marlow here: https://www.youtube.com/watch?v=7t0PyqYsac8

---

## LavaAura

Automatically lava buckets an entity's position on a tick delay, or sets the entity on fire. Also has the option of placing on every block face. (Credits to etianl :D)

---

## LecternCrash

Crash 1.18.X vanilla servers and possibly below using lecterns. (Credits to Coderx-Gamer)

---

## MaceKill

Makes Maces do high damage by spoofing a teleport up then back down. Can also bypass totems! (Credits to etianl :D)

---

## MultiUse

Does the item use action more than once per item use. (Credits to [maytrixc](https://github.com/maytrixc))

---

## Packet Delay

Delays sent and received packets by a certain amount of ticks. Part of this code was skidded from Meteor Client's Packet Canceller module. (requested by DXRK-0078 in [Issue: 169](https://github.com/etianl/Trouser-Streak/issues/169))

---

## PlayerJoinedAlarm

Makes noise when a player joins the server or if they enter render distance. (Credits to etianl :D)

---

## PortalGodMode

Makes you invincible after you walk through a portal. You will not be able to move while invincible until you disable the module.

---

## ProjectileLauncher

Teleports you behind yourself then back to your original position to apply high velocity to the item you are using.\
**This allows Bows to instakill once more!**
You could also use this module to launch an ender pearl **very** far.\
There is also a **"Bow Machinegun"** option which can turn your your bow into a machinegun for rapid firing of high velocity arrows like bullets!

Thank you to [agreed](https://github.com/aisiaiiad) for demonstrating the increased velocity working and telling me about it which allowed me to recreate it. Also another small thanks to s1arvion from our Discord server for also confirming it's possible.

Thank you to Saturn5Vfive the code for legacy mode. (The original BowInstaKill method)

---

## Projectile Teleport

Teleports you above the target's position to launch a projectile at high speed toward the top of their head. It can be used as an instakill aura for bows. Press and/or hold the useKey to launch things at people's positions. Works best on Paper servers.

Thank you to [agreed](https://github.com/aisiaiiad) for making this! I only added a couple small things.

---

## RedstoneNuker

It's just the regular Nuker module from Meteor client, customized to only break things that generate redstone signals. Also with included AutoTool. Keeps you safer when placing lots of TNT. (Credits to Meteor Client for the borrowed code.)

---

## RemoteEnderChest

This module allows you to store an ender chest GUI far away from the original chest, allowing you to store or take things out wherever. (Thank you to Mr. Skills93 for the idea. Credits to etianl for the module. :D)

You can even destroy the ender chest and still retain it's menu!

**Opening your inventory, pressing the Escape key, or transitioning through portals will close the GUI and break your link with the Ender Chest!!!**

To allow normal player movement many controls had to be routed around this GUI.
*This can make for some wacky behaviour sometimes*

**Video demonstration: https://www.youtube.com/watch?v=Bv48zq_w58Y**

**Keys that have been routed past the GUI currently:**
- Meteor Module hotkeys
- Attack/Mining
- Use (kinda janky because we had to implement interactItem/Block/Entity)
- Forward
- Back
- Left
- Right
- Jump
- Sneak
- Sprint
- 1-9 keys for hotbar
- Scroll Wheel up/down hotbar cycling
  
**Keys I would like to implement but HAVE NOT:**
- SwapHand (default F)
- DropItem (default Q)
- Chat (default T)
- Some of the F keys, I noticed F5 doesn't work.

---

## ShulkerDupe

Duplicate the contents of a shulker when pressing "Dupe" in the shulker menu. Only works on Vanilla, Forge, and Fabric servers 1.19 and below. (Credits to Allah-Hack, I just made the buttons, and make it dupe slot1 as well.)

---

## SpearKill

Increases spear damage! Lunge mode uses increased velocity and Blink mode delays packets allowing normal movement. Thank you to [Kimtaeho](https://github.com/needitem) for Blink mode! Credits to etianl for the Lunge mode. :D

---

## StatsHud

Adds a text display on screen detailing some things drawn from the Statistics page.

The stats are pulled from the server you are playing on for the character you are playing, which ensures accuracy. (Credits to etianl :D)

---

## StorageLooter

Automatically steals stuff from storage containers, and can put junk items in there too. (Credits to etianl :D)

---

## SuperInstaMine

Based on the Meteor Rejects Instamine. I added an option called "Break Modes (Range)" which allows you to break more than one block at a time. (Credits to Meteor Rejects for the original.)

---

## Teleport

Long range clickTP. (Credits to etianl :D)

---

## TPAura

Uses the logic from the InfiniteReach module to automatically attack or mace smash the nearest entity to you. (Credits to etianl, and to [agreed](https://github.com/aisiaiiad) for InfiniteReach :D)

---

## TPFly

A purely setPosition based flight. Does not use any added velocity. (Credits to etianl :D)

---

## TrailMaker

Leaves blocks behind you in a trail. (Credits to etianl :D)

---

## TrouserBuild

Build according to a 5x5 grid centered on the block you are aiming at. Right click to build. (Credits to etianl, and to Banana for the checkboxes and idea. :D)

---
