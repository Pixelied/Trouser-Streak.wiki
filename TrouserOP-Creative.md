# TrouserOP-Creative

> [[Home]] · [[TrouserStreak]] · [[TrouserHunting]] · [[TrouserOP-Creative|TrouserOP/Creative]] · [[Commands]]

This page covers the **TrouserOP/Creative** category from the Meteor Client modules menu.

Module descriptions and setting descriptions are pulled from the source where they exist.
Setting kinds are shown as they appear in practice: toggle, number, dropdown, text, lists, and so on.

## Index

- [Airstrike+](#airstrike)
- [ArmorStandImages](#armorstandimages)
- [auto-command](#auto-command)
- [auto-displays](#auto-displays)
- [auto-names](#auto-names)
- [auto-scoreboard](#auto-scoreboard)
- [auto-texts](#auto-texts)
- [AutoTitles](#autotitles)
- [boom+](#boom)
- [ExplosionAura](#explosionaura)
- [ForceOPBook](#forceopbook)
- [ForceOPSign](#forceopsign)
- [ForceTP](#forcetp)
- [HandOfGod](#handofgod)
- [MVAnnihilator](#mvannihilator)
- [NbtEditor](#nbteditor)
- [OPplayerTPmodule](#opplayertpmodule)
- [OPServerKillModule](#opserverkillmodule)
- [voider+](#voider)

---

## Airstrike+

Rains things down from the sky

<details>
<summary><strong>General</strong></summary>

- **Disable on Disconnect** *(Toggle)* — Disables module on disconnecting _(default: false)_
- **Entity to Spawn** *(Text)* — What is created. Ex: fireball, villager, minecart, lightning_bolt, magma_cube, tnt _(default: "fireball")_
- **Mixer** *(Toggle)* — Mixes entities. _(default: false)_
- **Entity2 to Spawn** *(Text)* — What is created. Ex: fireball, villager, minecart, lightning_bolt, magma_cube, tnt _(default: "wither")_
- **Random Prefix for Name** *(Toggle)* — Makes Boss Stacker module not work. _(default: false)_
- **Custom Name** *(Text)* — Name the Entity _(default: "MOUNTAINSOFLAVAINC")_
- **Custom Name Color** *(Dropdown)* — Color the Name _(default: BoomPlus.ColorModes.red)_
- **Rainbow Name Colors** *(Toggle)* — Name Colors are randomly selected. _(default: true)_
- **radius** *(Number)* — radius they spawn from the player _(default: 30; min: 1; slider: 1, 100)_
- **HeightAboveHead** *(Number)* — How far from your Characters Y level to spawn at. _(default: 20; slider: -63, 319)_
- **speed** *(Number)* — speed of entities _(default: 5; min: 1; max: 10; slider: 1, 10)_
- **delay** *(Number)* — its in ticks _(default: 2; min: 0; slider: 0, 20)_
- **Concurrent Spawns** *(Number)* — How many entities to spawn per tick. _(default: 1; min: 1; slider: 1, 100)_
- **Airstrike Everyone (OP)** *(Toggle)* — REQUIRES OP mode. _(default: false)_

</details>


<details>
<summary><strong>NORMAL Spawn Egg Options</strong></summary>

- **CustomNameVisible** *(Toggle)* — CustomNameVisible or not. _(default: true)_
- **Health Points** *(Number)* — How much health. _(default: 1000; min: 0; slider: 0, 10000)_
- **Absorption Points** *(Number)* — How much absorption. _(default: 1000; min: 0; slider: 0, 10000)_
- **Specify Age** *(Toggle)* — Add an Age NBT tag. _(default: false)_
- **Age** *(Number)* — It's age, 0 is baby. _(default: 1; min: 0; slider: 0, 100)_
- **Invulnerable** *(Toggle)* — Invulnerable or not _(default: true)_
- **Never Despawn** *(Toggle)* — adds PersistenceRequired tag. _(default: true)_
- **NoAI** *(Toggle)* — NoAI _(default: false)_
- **HasVisualFire** *(Toggle)* — HasVisualFire or not _(default: false)_
- **NoGravity** *(Toggle)* — NoGravity or not _(default: false)_
- **Silent** *(Toggle)* — adds Silent tag. _(default: false)_
- **Glowing** *(Toggle)* — Glowing or not _(default: false)_
- **Ignited** *(Toggle)* — Pre-ignite creeper or not. _(default: true)_
- **Charged Creeper** *(Toggle)* — powered creeper or not. _(default: false)_
- **Creeper/TNT Fuse** *(Number)* — In ticks _(default: 20; min: 0; slider: 0, 120)_
- **ExplosionPower/Radius** *(Number)* — For Creepers and Fireballs _(default: 10; min: 1)_
- **Slime/Magma Cube Size** *(Number)* — It's size, 100 is really big. _(default: 1; min: 0; slider: 0, 100)_
- **Specify falling_block** *(Toggle)* — Add an NBT tag defining what is the falling block. _(default: false)_
- **falling_block entity block** *(Block)* — What is created when specifying falling_block as the entity. _(default: Blocks.BEDROCK)_

</details>


<details>
<summary><strong>AIRSTRIKE EVERYONE Command Options</strong></summary>

- **CustomNameVisible** *(Toggle)* — CustomNameVisible or not. _(default: false)_
- **Health Points** *(Number)* — How much health. _(default: 100; min: 0; slider: 0, 10000)_
- **Absorption Points** *(Number)* — How much absorption. _(default: 0; min: 0; slider: 0, 10000)_
- **Specify Age** *(Toggle)* — Add an Age NBT tag. _(default: false)_
- **Age** *(Number)* — It's age, 0 is baby. _(default: 1; min: 0; slider: 0, 100)_
- **Invulnerable** *(Toggle)* — Invulnerable or not _(default: true)_
- **Never Despawn** *(Toggle)* — adds PersistenceRequired tag. _(default: false)_
- **NoAI** *(Toggle)* — NoAI _(default: false)_
- **HasVisualFire** *(Toggle)* — HasVisualFire or not _(default: false)_
- **NoGravity** *(Toggle)* — NoGravity or not _(default: false)_
- **Silent** *(Toggle)* — adds Silent tag. _(default: false)_
- **Glowing** *(Toggle)* — Glowing or not _(default: false)_
- **Ignited** *(Toggle)* — Pre-ignite creeper or not. _(default: true)_
- **Charged Creeper** *(Toggle)* — powered creeper or not. _(default: false)_
- **Creeper/TNT Fuse** *(Number)* — In ticks _(default: 20; min: 0; slider: 0, 120)_
- **ExplosionPower/Radius** *(Number)* — For Creepers and Fireballs _(default: 10; min: 1)_
- **Slime/Magma Cube Size** *(Number)* — It's size, 100 is really big. _(default: 1; min: 0; slider: 0, 100)_
- **Specify falling_block** *(Toggle)* — Add an NBT tag defining what is the falling block. _(default: false)_
- **falling_block entity block** *(Block)* — What is created when specifying falling_block as the entity. _(default: Blocks.BEDROCK)_

</details>

[Back to top](#trouserop-creative)

---

## ArmorStandImages

Draws PNG images in the world using armor stands. Images greater than 100x100 pixels will cause big lag.

<details>
<summary><strong>General</strong></summary>

- **image-path** *(Text)* — Full path to the PNG image file. _(default: "")_
- **scale** *(Number)* — Image scaling (1.0 = original size, 0.5 = half size). _(default: 1.0; min: 0.1; max: 5.0; slider: 0.1, 2.0)_
- **place-keybind** *(Keybind)* — Keybind used to confirm and start/stop placement.

</details>


<details>
<summary><strong>Position Settings</strong></summary>

- **start-position** *(Dropdown)* — Starting position of the image relative to the player. _(default: StartPosition.CENTER)_
- **rotation** *(Number)* — Overall rotation angle of the drawing (degrees). _(default: 0.0; min: 0.0; max: 360.0)_
- **y-offset** *(Number)* — Vertical offset _(default: 0.0; min: -5.0; max: 5.0; slider: -5.0, 5.0)_
- **pixel-spacing** *(Number)* — Spacing of each pixel. _(default: 0.62; min: 0.1; max: 1.0; slider: 0.1, 1.0)_

</details>


<details>
<summary><strong>Timing Settings</strong></summary>

- **command-delay** *(Number)* — Delay between each summon command (ticks, 20 ticks = 1 second). _(default: 0; min: 0; max: 10; slider: 0, 10)_
- **max-per-tick** *(Number)* — Max armor stands summoned per tick (0 = 1 per tick) _(default: 1; min: 1; max: 10; slider: 1, 10)_

</details>


<details>
<summary><strong>Render Settings</strong></summary>

- **show-preview** *(Toggle)* — Shows a 3D preview of the image. _(default: true)_
- **render-pixel-boxes** *(Toggle)* — Renders a box for each individual pixel. _(default: true)_
- **use-real-colors** *(Toggle)* — Uses the actual image colors for the preview. _(default: true)_
- **transparency** *(Number)* — Transparency of the render. _(default: 50; min: 0; max: 255; slider: 0, 255)_
- **preview-color** *(Color)* — Color of the pixel preview boxes.
- **rendered-pixel-size** *(Number)* — Render size of each pixel (blocks). _(default: 0.62; min: 0.1; max: 1.0; slider: 0.1, 1.0)_

</details>

[Back to top](#trouserop-creative)

---

## auto-command

Automatically runs commands when player has/gets operator access

<details>
<summary><strong>General</strong></summary>

- **mode** *(Dropdown)* — Where to get list of commands from _(default: Mode.Manual1)_
- **Loop Commands** *(Toggle)* — Loops the commands executed. _(default: false)_
- **command-delay** *(Number)* — Tick delay between each command _(default: 1; min: 0)_
- **commands** *(Text list)* — List of commands to be sent. Supports Starscript.
- **commands** *(Text list)* — List of commands to be sent. Supports Starscript.
- **commands** *(Text list)* — List of commands to be sent. Supports Starscript.
- **macro-name** *(Text)* — The name of the macro to run _(default: "op")_
- **permission-level** *(Number)* — The permission level to check for before running commands, 3 should usually be enough _(default: 3; max: 4)_
- **disable-on-finish** *(Toggle)* — Disable the module when finished _(default: false)_

</details>

[Back to top](#trouserop-creative)

---

## auto-displays

Automatically spam block or text displays around players. Requires operator access.

<details>
<summary><strong>General</strong></summary>

- **Disable on Disconnect** *(Toggle)* — Disables module on disconnecting _(default: false)_
- **Toggle Module if not OP** *(Toggle)* — Turn this off to prevent the bug of module always being turned off when you join server. _(default: true)_
- **Toggle Module if alone** *(Toggle)* — Turn this on to prevent the module running if there is no one online. _(default: true)_
- **Spawn for Friends** *(Toggle)* — Whether or not to summon displays for friends. _(default: false)_
- **Spawn for yourself** *(Toggle)* — Whether or not to summon displays for yourself. _(default: false)_
- **Kill Entities** *(Toggle)* — Whether to remove existing entities before creating new ones. Reduces lag. _(default: true)_
- **Use Command Delay** *(Toggle)* — Adds delay between commands to prevent kicks _(default: false)_
- **Command Delay** *(Number)* — Ticks between each command _(default: 2; min: 1)_
- **Tick Delay** *(Number)* — Delay in ticks before creating block and text displays. _(default: 3; min: 0)_
- **Kill Delay** *(Number)* — Delay in ticks before removing existing entities. _(default: 20; min: 0)_
- **Display Mode** *(Dropdown)* — The mode for creating displays. _(default: Modes.TEXT)_
- **Compatibility Mode** *(Toggle)* — Use spawn eggs instead of commands (creative only, no OP). _(default: false)_

</details>


<details>
<summary><strong>Block Display Options</strong></summary>

- **Block** *(Block)* — The block to be displayed. _(default: Blocks.BLACK_CONCRETE)_
- **Block Brightness** *(Number)* — Light level of the entity. _(default: 0; min: 0; max: 15)_

</details>


<details>
<summary><strong>Text Display Options</strong></summary>

- **Custom Text** *(Text)* — Too much text will get you kicked.
- **Text Brightness** *(Number)* — Light level of the entity. _(default: 15; min: 0; max: 15)_
- **Background Color** *(Color)* — The background color with transparency.
- **Custom Text Distance** *(Number)* — Distance from the player to render the text display. _(default: 2.5; min: 1; slider: 1, 10)_

</details>

[Back to top](#trouserop-creative)

---

## auto-names

Automatically change player name colors, prefix, suffix in tab and chat. Requires operator access.

<details>
<summary><strong>General</strong></summary>

- **Preset Mode** *(Dropdown)* — Quick presets for name modifications
- **target-self** *(Toggle)* — Apply changes to your own name _(default: true)_
- **apply-to-friends** *(Toggle)* — Whether or not to apply team formatting to friends _(default: true)_

</details>


<details>
<summary><strong>Name Modifications</strong></summary>

- **prefix** *(Text)* — Text to add before player names _(default: "Who is")_
- **suffix** *(Text)* — Text to add after player names _(default: "?")_

</details>


<details>
<summary><strong>Colors</strong></summary>

- **rainbow** *(Toggle)* — Makes the colors cycle smoothly through rainbow colors _(default: false)_
- **rainbow-delay** *(Number)* — Delay between color changes in ticks _(default: 20; min: 1; slider: 1, 100)_
- **prefix-color** *(Text)* — Color for the prefix text _(default: "yellow")_
- **name-color** *(Text)* — Color for the player name _(default: "red")_
- **suffix-color** *(Text)* — Color for the suffix text _(default: "yellow")_

</details>

[Back to top](#trouserop-creative)

---

## auto-scoreboard

Automatically create a scoreboard using Starscript. Requires operator access.

<details>
<summary><strong>General</strong></summary>

- **Permission Level Hold** *(Toggle)* — Prevents the code running until you get the correct permission level. _(default: true)_
- **Use Command Delay** *(Toggle)* — Adds delay between commands to prevent kicks _(default: false)_
- **Command Delay** *(Number)* — Ticks between each command _(default: 2; min: 1)_

</details>


<details>
<summary><strong>Title Options</strong></summary>

- **title** *(Text)* — Title of the scoreboard to create. Supports Starscript. _(default: "Trolled!")_
- **title-color** *(Text)* — Color of the title _(default: "dark_red")_

</details>


<details>
<summary><strong>Content Options</strong></summary>

- **content** *(Text list)* — Content of the scoreboard. Supports Starscript.
- **content-color** *(Text)* — Color of the content _(default: "red")_

</details>

[Back to top](#trouserop-creative)

---

## auto-texts

Spawns invisible armor stands with custom text. Requires creative mode.

<details>
<summary><strong>General</strong> — 1 setting</summary>

- **Disable on Disconnect** *(Toggle)* — Disables module on disconnecting _(default: false)_

</details>


<details>
<summary><strong>Text Options</strong></summary>

- **Texts** *(Text list)* — Text lines to display
- **Rainbow** *(Toggle)* — Randomly cycles through all available colors _(default: false)_
- **Text Color** *(Dropdown)* — Color of the text _(default: ColorModes.red)_

</details>


<details>
<summary><strong>Spawn Settings</strong></summary>

- **Radius** *(Number)* — Spawn radius _(default: 8; min: 1)_
- **Height** *(Number)* — Base spawn height relative to player _(default: 0; slider: -8, 8)_
- **Height Variation** *(Toggle)* — Enable random height variation _(default: false)_
- **Spawn Delay** *(Number)* — Delay between spawns in ticks _(default: 2; min: 0)_
- **Spawn Count** *(Number)* — How many to spawn per tick _(default: 1; min: 1)_

</details>


<details>
<summary><strong>Miscellaneous</strong> — 1 setting</summary>

- **Mute Sounds** *(Toggle)* — Prevents playing armor stand placement sounds _(default: true)_

</details>

[Back to top](#trouserop-creative)

---

## AutoTitles

Creates text across the screens for online players. Requires OP.

<details>
<summary><strong>General</strong></summary>

- **Toggle Module if not OP** *(Toggle)* — Turn this off to prevent the bug of module always being turned off when you join server. _(default: false)_
- **dont-title-yourself** *(Toggle)* — Don't set a title for yourself. _(default: true)_
- **dont-title-friends** *(Toggle)* — Don't set a title for friend. _(default: true)_
- **Use Command Delay** *(Toggle)* — Adds delay between commands to prevent kicks _(default: false)_
- **Command Delay** *(Number)* — Ticks between each command _(default: 2; min: 1)_
- **FadeIn Mode** *(Dropdown)* — the FadeIn value mode _(default: fadeinModes.seconds)_
- **FadeIn Seconds** *(Number)* — How long for the title to fadein, in seconds _(default: 2; min: 1; slider: 1,999999999)_
- **FadeIn Days** *(Number)* — How long for the title to fadein, in days _(default: 1; min: 1; slider: 1,9999)_
- **Duration Mode** *(Dropdown)* — the Duration value mode _(default: durationModes.days)_
- **Duration Seconds** *(Number)* — How long for the title to stay for, in seconds _(default: 999999999; min: 1; slider: 1,999999999)_
- **Duration Days** *(Number)* — How long for the title to stay for, in days _(default: 9999; min: 1; slider: 1,9999)_
- **FadeOut Mode** *(Dropdown)* — the FadeOut value mode _(default: fadeoutModes.days)_
- **FadeOut Seconds** *(Number)* — How long for the title to fadeout, in seconds _(default: 999999999; min: 1; slider: 1,999999999)_
- **FadeOut Days** *(Number)* — How long for the title to fadeout, in days _(default: 9999; min: 1; slider: 1,9999)_

</details>


<details>
<summary><strong>Title Options</strong></summary>

- **title-text** *(Text)* — title text _(default: "Mountains Of Lava Inc.")_
- **Italicized Title** *(Toggle)* — Title is in italics. _(default: false)_
- **Bold Title** *(Toggle)* — Title is bold. _(default: true)_
- **title-colour** *(Text)* — title colour _(default: "white")_

</details>


<details>
<summary><strong>Subitle Options</strong></summary>

- **Make Subitle Line** *(Toggle)* — Makes the Subitle text display _(default: true)_
- **subtitle-text** *(Text)* — subtitle text
- **Italicized Subtitle** *(Toggle)* — Title is in italics. _(default: true)_
- **Bold Subtitle** *(Toggle)* — Title is bold. _(default: true)_
- **subtitle-colour** *(Text)* — title colour _(default: "green")_

</details>


<details>
<summary><strong>Actionbar Options</strong></summary>

- **Make Actionbar Line** *(Toggle)* — Makes the Actionbar text display _(default: true)_
- **actionbar-text** *(Text)* — actionbar text
- **Italicized Actionbar** *(Toggle)* — Actionbar is in italics. _(default: false)_
- **Bold Actionbar** *(Toggle)* — Actionbar is bold. _(default: true)_
- **actionbar-colour** *(Text)* — actionbar colour _(default: "yellow")_

</details>

[Back to top](#trouserop-creative)

---

## boom+

shoots something where you click

<details>
<summary><strong>General</strong></summary>

- **Entity to Spawn** *(Text)* — What is created. Ex: fireball, villager, minecart, lightning_bolt, magma_cube, tnt _(default: "fireball")_
- **Custom Name** *(Text)* — Name the Entity _(default: "MOUNTAINSOFLAVAINC")_
- **Custom Name Color** *(Dropdown)* — Color the Name _(default: ColorModes.red)_
- **OnTarget** *(Toggle)* — spawns on target _(default: false)_
- **speed** *(Number)* — fastness of thing _(default: 5; min: 1)_
- **FULLAUTO** *(Toggle)* — FULL AUTO BABY! _(default: false)_
- **FULLAUTOTickDelay** *(Number)* — Tick Delay for FULLAUTO option. _(default: 2; min: 0)_

</details>


<details>
<summary><strong>Nbt Options</strong></summary>

- **CustomNameVisible** *(Toggle)* — CustomNameVisible or not. _(default: true)_
- **Health Points** *(Number)* — How much health. _(default: 100; min: 0; slider: 0, 100)_
- **Absorption Points** *(Number)* — How much absorption. _(default: 0; min: 0; slider: 0, 100)_
- **Age** *(Number)* — It's age, 0 is baby. _(default: 1; min: 0; slider: 0, 100)_
- **Invulnerable** *(Toggle)* — Invulnerable or not _(default: true)_
- **Never Despawn** *(Toggle)* — adds PersistenceRequired tag. _(default: true)_
- **NoAI** *(Toggle)* — NoAI _(default: false)_
- **HasVisualFire** *(Toggle)* — HasVisualFire or not _(default: false)_
- **NoGravity** *(Toggle)* — NoGravity or not _(default: false)_
- **Silent** *(Toggle)* — adds Silent tag. _(default: false)_
- **Glowing** *(Toggle)* — Glowing or not _(default: false)_
- **Ignited** *(Toggle)* — Pre-ignite creeper or not. _(default: true)_
- **Charged Creeper** *(Toggle)* — powered creeper or not. _(default: false)_
- **Creeper/TNT Fuse** *(Number)* — In ticks _(default: 20; min: 0; slider: 0, 120)_
- **ExplosionPower/Radius** *(Number)* — For Creepers and Fireballs _(default: 10; min: 1)_
- **Slime/Magma Cube Size** *(Number)* — It's size, 100 is really big. _(default: 1; min: 0; slider: 0, 100)_
- **falling_block entity block** *(Block)* — What is created when specifying falling_block as the entity. _(default: Blocks.BEDROCK)_

</details>

[Back to top](#trouserop-creative)

---

## ExplosionAura

You explode as you move. Must be in creative.

<details>
<summary><strong>General</strong></summary>

- **ExplosionTickDelayAroundPlayer** *(Number)* — Tick Delay for exploding around the player. _(default: 5; min: 0)_
- **ExplosionPower** *(Number)* — Explosion Power at the character position. _(default: 10; min: 1)_
- **ClickExplosion** *(Toggle)* — spawns on target _(default: false)_
- **ClickPower** *(Number)* — how big explosion _(default: 10; min: 1)_
- **FULLAUTO** *(Toggle)* — FULL AUTO BABY! _(default: false)_
- **FULLAUTOTickDelay** *(Number)* — Tick Delay for FULLAUTO option. _(default: 2; min: 0)_

</details>

[Back to top](#trouserop-creative)

---

## ForceOPBook

Requires Creative mode! Creates a Book that can run commands in your inventory. Give it to someone with OP and have them click on the page in the book.

<details>
<summary><strong>!!!You need to use WrittenBook mode on MC servers with versions less than 1.21.2!!!</strong> — 1 setting</summary>

- **Book Mode** *(Dropdown)* — the mode _(default: bookModes.WritableBook)_

</details>


<details>
<summary><strong>General</strong></summary>

- **Command Mode** *(Dropdown)* — the mode _(default: Modes.ForceOP)_
- **Command** *(Text)* — What command is run _(default: "/kill @e")_
- **Book Title** *(Text)* — The book's name _(default: "Book and Quill")_
- **Book Author** *(Text)* — The book's author _(default: "Book and Quill")_
- **Text** *(Text)* — What text is on the book's page _(default: "")_

</details>

[Back to top](#trouserop-creative)

---

## ForceOPSign

Requires Creative mode! Creates a ClickEvent sign in your inventory. Give it to someone with OP who is also in creative mode and have them place then click the sign.

<details>
<summary><strong>Command Modes</strong></summary>

- **Version Warning** *(Toggle)* — Warns you about the module not working in MC server versions less than 1.20.5. _(default: true)_
- **AutomatedCompatibility** *(Toggle)* — Makes NBT data compatible for different server versions automatically. _(default: true)_
- **Version Compatibility** *(Dropdown)* — Makes NBT data compatible for different server versions.
- **First Line Mode** *(Dropdown)* — the mode _(default: Modes.ForceOP)_
- **Terminate Server** *(Toggle)* — Terminates the server when the operator clicks the sign. Runs /fill at all player and entity locations and spawns withers. _(default: false)_
- **Command Block Termination** *(Toggle)* — Sets up Command blocks to run the following commands above the sign. _(default: false)_
- **crash out players** *(Toggle)* — Crashes everyone excluding your friends and you. _(default: true)_

</details>


<details>
<summary><strong>Command Parameters</strong></summary>

- **Clone Sign Y Level** *(Number)* — Clones the sign to this Y level above the sign. _(default: 255; slider: -64,319)_
- **Command Block Y Level** *(Number)* — Sets up Command blocks at this Y level above the sign. _(default: 254; slider: -64,319)_
- **dont-crash-friends** *(Toggle)* — Crashes everyone excluding your friends and you. _(default: true)_
- **dont-terminate-friends** *(Toggle)* — Terminate everyone excluding your friends and you. _(default: true)_
- **TerminationBlock PLAYERS** *(Block)* — What is created around the Players (Default: Lava) _(default: Blocks.LAVA)_
- **TerminationTop PLAYERS** *(Number)* — Height /fill'd around Players _(default: 1; slider: 0,90)_
- **TerminationBottom PLAYERS** *(Number)* — Height /fill'd around Players _(default: 1; slider: 0,90)_
- **TerminationWidth PLAYERS** *(Number)* — Width /fill'd around Players _(default: 50; slider: 0,90)_
- **TerminationDepth PLAYERS** *(Number)* — Depth /fill'd around Players _(default: 50; slider: 0,90)_
- **TerminationBlock ENTITIES** *(Block)* — What is created around the Entities (Default: Lava) _(default: Blocks.LAVA)_
- **TerminationTop ENTITIES** *(Number)* — Height /fill'd around Entities _(default: 2; slider: 0,90)_
- **TerminationBottom ENTITIES** *(Number)* — Height /fill'd around Entities _(default: 1; slider: 0,90)_
- **TerminationWidth ENTITIES** *(Number)* — Width /fill'd around Entities _(default: 10; slider: 0,90)_
- **TerminationDepth ENTITIES** *(Number)* — Depth /fill'd around Entities _(default: 10; slider: 0,90)_

</details>


<details>
<summary><strong>Commands</strong></summary>

- **Click Command1** *(Text)* — What command is run _(default: "/kill @e")_
- **Click Command2** *(Text)* — What command is run _(default: "")_
- **Click Command3** *(Text)* — What command is run _(default: "")_
- **Click Command4** *(Text)* — What command is run _(default: "")_

</details>

[Back to top](#trouserop-creative)

---

## ForceTP

Spawns ender pearls to teleport your target wherever you click. Requires Creative mode.

<details>
<summary><strong>UUID Options. Right Click entity to get UUID, or choose playername.</strong></summary>

- **All Players** *(Toggle)* — Spawn pearls for all players in tab list instead of single target. _(default: false)_
- **All Players Include Self** *(Toggle)* — Spawn pearls for all players in tab list and yourself as well. _(default: false)_
- **Only Living Entities** *(Toggle)* — Only grab uuid of living entity when right clicking. _(default: true)_
- **Custom UUID** *(Toggle)* — Use custom player UUID instead of targeted entity _(default: false)_
- **uuid-mode** *(Dropdown)* — UUID or PlayerName. _(default: uuidModes.PlayerName)_
- **Player Name** *(Text)* — Player name to get UUID from _(default: "")_
- **Custom UUID** *(Text)* _(default: "")_

</details>


<details>
<summary><strong>Pearl Options. Left Click to summon a pearl at the location.</strong></summary>

- **teleport-mode** *(Dropdown)* — Where to send the player. _(default: tModes.OnTarget)_
- **Target-Player-uuid-mode** *(Dropdown)* — UUID or PlayerName.
- **Target Player Name** *(Text)* — Player name to get UUID from _(default: "")_
- **Target Player UUID** *(Text)* _(default: "")_
- **range** *(Number)* — Max distance to spawn the ender pearl. _(default: 512; min: 1)_
- **Target Fluid** *(Toggle)* — Summon pearl on fluid or not. _(default: false)_
- **velocity** *(Number)* — Initial pearl velocity towards target _(default: 5; min: 0)_
- **FULLAUTO** *(Toggle)* — FULL AUTO BABY! _(default: true)_
- **FULLAUTOTickDelay** *(Number)* — How many ticks between summoning pearls. _(default: 2; min: 0)_

</details>

[Back to top](#trouserop-creative)

---

## HandOfGod

Modify the world and troll players with automated /fill commands. (Must have OP status)

<details>
<summary><strong>General</strong></summary>

- **Disable on Disconnect** *(Toggle)* — Disables module on disconnecting _(default: false)_
- **Permission Level Hold** *(Toggle)* — Prevents the code running until you get the correct permission level. _(default: true)_
- **AutoSave and CTRL+S shortcut** *(Toggle)* — For saving your progress incase of server shutdown. _(default: true)_
- **AutoSave Delay (Seconds)** *(Number)* — How many seconds between saving the world. _(default: 20; min: 1)_

</details>


<details>
<summary><strong>Click Options</strong></summary>

- **ClickBlock** *(Block)* — What is created when clicking (Default: Lava) _(default: Blocks.LAVA)_
- **Replace Blocks** *(Toggle)* — Replace certain blocks in the selection instead of all blocks _(default: false)_
- **Block to Replace.** *(Block)* — What is replaced when clicking or using the Sweep Away option _(default: Blocks.GRASS_BLOCK)_
- **ClickWidth** *(Number)* — The width of the click fill _(default: 17; min: 1)_
- **ClickHeight** *(Number)* — The height of the click fill _(default: 11; min: 1)_
- **ClickDepth** *(Number)* — The depth of the click fill _(default: 17; min: 1)_
- **Lightning** *(Toggle)* — Lightning on/off _(default: true)_
- **FULLAUTO** *(Toggle)* — FULL AUTO BABY! _(default: false)_
- **FULLAUTOTickDelay** *(Number)* — Tick Delay for FULLAUTO option. _(default: 2; min: 0)_
- **IncludeFluids** *(Toggle)* — Includes fluids when targeting, or not. _(default: false)_
- **Sweep Away** *(Toggle)* — Right Click to sweep the whole world away _(default: false)_
- **SweepBlock** *(Block)* — What is created when sweeping (Default: Air) _(default: Blocks.AIR)_
- **SweepAwayRadius** *(Number)* — radius _(default: 90; slider: 1, 90)_
- **SweepAwayStartingDistance** *(Number)* — Starting distance from character for the sweeper. _(default: 3; slider: 1, 30)_

</details>


<details>
<summary><strong>Player-Centered Options</strong></summary>

- **Replace Blocks** *(Toggle)* — Replace certain blocks in the selection instead of all blocks _(default: false)_
- **Block to Replace.** *(Block)* — What is replaced around the character _(default: Blocks.GRASS_BLOCK)_
- **Replacement Block** *(Block)* — What is put in place of the replaced blocks (Default: Lava) _(default: Blocks.LAVA)_
- **NukeAroundPlayer** *(Toggle)* — Runs /fill air around you every tick. _(default: true)_
- **PlayerWidth** *(Number)* — Width /fill'd around player _(default: 17; min: 1)_
- **PlayerHeight** *(Number)* — Height /fill'd around player _(default: 11; min: 1)_
- **PlayerDepth** *(Number)* — Depth /fill'd around player _(default: 17; min: 1)_
- **TickDelayAroundPlayer** *(Number)* — Tick Delay for running /fill around the player. _(default: 2; min: 0)_
- **MagicEraser** *(Toggle)* — FLY SLOW FOR IT TO WORK CORRECTLY. Runs /fill air in the shape of a wall infront of you every tick. _(default: false)_
- **MagicEraserRadius** *(Number)* — radius _(default: 30; slider: 1, 90)_
- **MagicEraserDistance** *(Number)* — Distance from player which the layer is /fill'ed _(default: 5; slider: 1, 30)_
- **VoiderAura** *(Toggle)* — Runs /fill on a single layer to your specified radius in a range from above your head to beneath your feet. _(default: false)_
- **radius** *(Number)* — radius _(default: 90; slider: 1, 90)_
- **VerticalRange** *(Number)* — How Far vertically from player to void. _(default: 5; slider: 1, 20)_
- **Roofer** *(Toggle)* — Runs /fill on the world at a set height _(default: false)_
- **RooferBlock** *(Block)* — What is created. _(default: Blocks.OBSIDIAN)_
- **radius** *(Number)* — radius _(default: 90; slider: 1, 90)_
- **height** *(Number)* — height _(default: 255; slider: 64, 319)_
- **TickDelay** *(Number)* — Tick Delay for running /fill. _(default: 20; min: 0)_

</details>


<details>
<summary><strong>Troll Other Players!</strong></summary>

- **/fill Around All Other Players** *(Toggle)* — Runs /fill on all player locations around you _(default: false)_
- **Only Render Distance** *(Toggle)* — Run /fill on players only within render distance. _(default: false)_
- **/fill Friends** *(Toggle)* — Runs /fill around friends too _(default: false)_
- **TickDelayAroundOtherPlayers** *(Number)* — Tick Delay for running /fill around other players. _(default: 0; min: 0)_
- **OtherPlayersBlock** *(Block)* — What is created around the players (Default: Lava) _(default: Blocks.LAVA)_
- **Replace Blocks** *(Toggle)* — Replace certain blocks in the selection instead of all blocks _(default: false)_
- **Block to Replace.** *(Block)* — What is replaced around the players. _(default: Blocks.GRASS_BLOCK)_
- **OtherPlayerWidth** *(Number)* — Width /fill'd around player _(default: 17; min: 1)_
- **OtherPlayerHeight** *(Number)* — Height /fill'd around player _(default: 11; min: 1)_
- **OtherPlayerDepth** *(Number)* — Depth /fill'd around player _(default: 17; min: 1)_

</details>


<details>
<summary><strong>Troll Non-Player Entities!</strong></summary>

- **/fill Around All Non-Player Entities** *(Toggle)* — Runs /fill on all entity locations in the world _(default: false)_
- **Only Render Distance** *(Toggle)* — Run /fill on entities only within render distance. _(default: false)_
- **TickDelayAroundEntities** *(Number)* — Tick Delay for running /fill around the entities. _(default: 0; min: 0)_
- **EntitiesBlock** *(Block)* — What is created around the Entities (Default: Lava) _(default: Blocks.LAVA)_
- **Replace Blocks** *(Toggle)* — Replace certain blocks in the selection instead of all blocks _(default: false)_
- **Block to Replace.** *(Block)* — What is replaced around the entities. _(default: Blocks.GRASS_BLOCK)_
- **EntityFillWidth** *(Number)* — Width /fill'd around entities _(default: 2; min: 1)_
- **EntityFillHeight** *(Number)* — Height /fill'd around entities _(default: 2; min: 1)_
- **EntityFillDepth** *(Number)* — Depth /fill'd around Entities _(default: 2; min: 1)_

</details>

[Back to top](#trouserop-creative)

---

## MVAnnihilator

Effortlessly deletes all Multiverse worlds! Made by https://youtube.com/@ogmur

<details>
<summary><strong>General</strong> — 1 setting</summary>

- **delay** *(Number)* — The delay between commands in ticks. _(default: 10; min: 1)_

</details>

[Back to top](#trouserop-creative)

---

## NbtEditor

 CREATIVE MODE REQUIRED. Creates custom entities (spawn eggs) and enchanted items based on your specified options.

<details>
<summary><strong>General</strong></summary>

- **mode** *(Dropdown)* — the mode _(default: Modes.Entity)_
- **Custom Name** *(Text)* — Name the Thing _(default: "MOUNTAINSOFLAVAINC")_
- **Custom Name Color** *(Dropdown)* — Color the Name _(default: BoomPlus.ColorModes.red)_

</details>


<details>
<summary><strong>Nbt Options</strong></summary>

- **Copy Itemstack** *(Toggle)* — Copies the item as well as NBT data. _(default: false)_
- **Entity to Spawn** *(Text)* — What is created. Ex: fireball, villager, minecart, lightning_bolt, magma cube, area effect cloud _(default: "wither")_
- **Item to create.** *(Item)* — Pick one. If you aren't already holding an item this is what you get. _(default: Items.COD)_
- **CustomNameVisible** *(Toggle)* — CustomNameVisible or not. _(default: true)_
- **Health Points** *(Number)* — How much health. _(default: 1000; min: 0; slider: 0, 10000)_
- **Absorption Points** *(Number)* — How much absorption. _(default: 100; min: 0; slider: 0, 10000)_
- **Age** *(Number)* — It's age, 0 is baby. _(default: 1; min: 0; slider: 0, 100)_
- **Invulnerable** *(Toggle)* — Invulnerable or not _(default: false)_
- **Never Despawn** *(Toggle)* — adds PersistenceRequired tag. _(default: false)_
- **NoAI** *(Toggle)* — NoAI _(default: false)_
- **HasVisualFire** *(Toggle)* — HasVisualFire or not _(default: false)_
- **NoGravity** *(Toggle)* — NoGravity or not _(default: false)_
- **Silent** *(Toggle)* — adds Silent tag. _(default: false)_
- **Glowing** *(Toggle)* — Glowing or not _(default: false)_
- **Ignited** *(Toggle)* — Pre-ignite creeper or not. _(default: false)_
- **Charged Creeper** *(Toggle)* — powered creeper or not. _(default: false)_
- **Creeper/TNT Fuse** *(Number)* — In ticks _(default: 20; min: 0; slider: 0, 120)_
- **ExplosionPower/Radius** *(Number)* — For Creepers and Fireballs _(default: 10; min: 1)_
- **Slime/Magma Cube Size** *(Number)* — It's size, 100 is really big. _(default: 1; min: 0; slider: 0, 100)_
- **Potion Options** *(Dropdown)* — the mode _(default: pModes.Splash)_
- **Effects** *(Effect list)* — List of potion effects.
- **Potion Duration(ticks)** *(Number)* — Potion Duration in ticks _(default: 10000; min: 0; slider: 0, 20000)_
- **Potion Amplifier** *(Number)* — Potion Amplifier _(default: 125; min: 0; slider: 0, 255)_
- **Enchants** *(Enchantment list)* — List of enchantments. _(default: Enchantments.KNOCKBACK)_
- **Enchantment Level** *(Number)* — Enchantment Level. _(default: 255; min: 0; slider: 0, 32767)_

</details>


<details>
<summary><strong>Area Effect Cloud Options</strong></summary>

- **Area Effect Cloud Effects** *(Text)* — Cloud Potion Effect. Examples: harming, strong_harming, healing, healing, invisibility, long_invisibility, poison, long_poison, strong_poison _(default: "strong_harming")_
- **Cloud Duration(ticks)** *(Number)* — Cloud Duration in ticks _(default: 10000; min: 0; slider: 0, 20000)_
- **Cloud Radius** *(Number)* — Cloud Radius in blocks _(default: 100; min: 0; slider: 0, 200)_
- **Cloud Particle** *(Text)* — Cloud particles. Examples: note, flame, block cobblestone, item apple, item lava_bucket, block_marker dirt, falling_dust sand _(default: "block_marker fire")_

</details>

[Back to top](#trouserop-creative)

---

## OPplayerTPmodule

**REQUIRES OP** Teleports you to each player on the server with a button press if keybound, or teleport people to you.

<details>
<summary><strong>General</strong></summary>

- **TP Players to you instead** *(Toggle)* — Turn this on to teleport the players to you. _(default: false)_
- **Toggle Module if not OP** *(Toggle)* — Turn this off to prevent the bug of module always being turned off when you join server. _(default: false)_
- **ignore-friends** *(Toggle)* — Doesn't teleport you to friends. _(default: true)_

</details>

[Back to top](#trouserop-creative)

---

## OPServerKillModule

Runs a set of commands to disable a server. Requires OP. (ONLY USE IF YOU'RE 100% SURE)

<details>
<summary><strong>General</strong></summary>

- **AutomatedCompatibility** *(Toggle)* — Makes the commands compatible for versions less than 1.21.11 automatically. _(default: true)_
- **Restrict Singleplayer Use** *(Toggle)* — Does not allow you to screw up your singleplayer worlds. Turn off for 'testing' purposes. _(default: true)_
- **Toggle Module if not OP** *(Toggle)* — Turn this off to prevent the bug of module always being turned off when you join server. _(default: false)_
- **turn off sendCommandFeedback** *(Toggle)* — Makes commands invisible to other operators. _(default: true)_
- **turn off logAdminCommands** *(Toggle)* — Hides the kill command from console logs. _(default: true)_
- **crash-other-players** *(Toggle)* — Crashes everyone else's minecraft client. Don't forget to enable Anti Crash in Rejects! _(default: true)_
- **dont-crash-friends** *(Toggle)* — Crashes everyone excluding your friends and you. _(default: true)_
- **Tick Delay** *(Number)* — The delay between commands sent. _(default: 1; min: 0)_
- **randomTickSpeed (kill value)** *(Number)* — This is what kills server. Max value is best. _(default: 2147483647; min: 0; max: 2147483647; slider: 0, 2147483647)_

</details>

[Back to top](#trouserop-creative)

---

## voider+

Runs /fill on the world from the top down (Must have OP status)

<details>
<summary><strong>General</strong></summary>

- **Disable on Disconnect** *(Toggle)* — Disables module on disconnecting _(default: false)_
- **Toggle Module if not OP** *(Toggle)* — Turn this off to prevent the bug of module always being turned off when you join server. _(default: false)_
- **Block to be used for /fill** *(Text)* — What is created. _(default: "air")_
- **radius** *(Number)* — radius _(default: 45; slider: 1, 90)_
- **UsePlayerY** *(Toggle)* — Use the player's Y level for calculating where voider will start. _(default: true)_
- **maxheight(fromplayerY)** *(Number)* — maxheight _(default: 0; slider: -64, 64)_
- **maxheight** *(Number)* — maxheight _(default: 128; slider: 64, 319)_
- **minheight** *(Number)* — minheight _(default: -64; slider: -64, 128)_
- **VoiderBot3x3** *(Toggle)* — Runs voider nine times in a 3x3 grid pattern to replace a whole lot more _(default: false)_
- **TP forward** *(Toggle)* — Teleports you double your radius forward after voiding to aid in voiding a perfect strip. _(default: false)_
- **Toggle off after TP forward** *(Toggle)* — Turn module off after TP, or not. _(default: false)_

</details>

[Back to top](#trouserop-creative)

---
