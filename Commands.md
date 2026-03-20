# Commands

> [[Home]] · [[TrouserStreak Modules|TrouserStreak]] · [[TrouserHunting Modules|TrouserHunting]] · [[TrouserOP-Creative Modules|TrouserOP/Creative]] · [[Commands]]

This page covers the commands listed in the README and registered in source.

## Index

### A–C

- [.autovclip](#autovclip)
- [.autovaultclip](#autovaultclip)
- [.autovault-hclip](#autovault-hclip)
- [.castertimer](#castertimer)
- [.cleanram](#cleanram)
- [.crash](#crash)

### L–W

- [.lavacalc](#lavacalc)
- [.text](#text)
- [.vault-hclip](#vault-hclip)
- [.viewnbt](#viewnbt)
- [.world](#world)

---

## .autovclip

Automatically selects the nearest two block gap going either up or down to vclip into. (Credits to the original [AutoVclip](https://github.com/kittenvr/AutoVclip) for minecraft 1.19.2 which inspired me to make this one.)

**Use:** `.autovclip`

[Back to top](#commands)

---

## .autovaultclip

Same as .autovclip but it can teleport further vertical distances. For Paper servers only.

**Use:** `.autovaultclip`

[Back to top](#commands)

---

## .autovault-hclip

Automatically selects the nearest gap going horizontally to clip into. Made based on the .vault-hclip command by [agreed](https://github.com/aisiaiiad)

**Use:** `.autovault-hclip`

[Back to top](#commands)

---

## .castertimer

Tells you how long each AutoLavaCaster cycle has been running for.

**Use:** `.castertimer`

[Back to top](#commands)

---

## .cleanram

Cleans the RAM of useless junk and may be handy for clearing lag. (credits to [ogmur](https://www.youtube.com/@Ogmur) for writing this)

**Use:** `.cleanram`

[Back to top](#commands)

---

## .crash

Crashes the client of a single or all other players using a nasty particle effect. **Requires OP status.** Credits to [aaaasdfghjkllll](https://github.com/aaaasdfghjkllll)

**Use:** `.crash`

[Back to top](#commands)

---

## .lavacalc

Gives you an approximation of how long lava will take to flow from top to bottom across a 45 degree staircase at 20TPS (input numbers), or the last Mountain you made from your Y level.

**Use:** `.lavacalc`

[Back to top](#commands)

---

## .text

Very similar to the **AutoTexts** module. The difference with this one is that it can display many lines one after the other. Thank you to [DedicateDev](https://github.com/DedicateDev)!

**Use:** `.text` followed by one of the subcommands.

**Examples**
```text
.text load mountains
.text save mountains #green [ #dark_red Trolled! #green ]|#gold Mountains of Lava Inc.|#red Youtube: #blue www.youtube.com/@mountainsoflavainc.6913
```

**Notes**
- You can choose load or save a preset set of text.
- Individual lines are seperated by a `|` (pipe character).
- You can use `#red "wordhere"` to format the color of the text.
- You can obfuscate words by using `#obfuscated`.

[Back to top](#commands)

---

## .vault-hclip

Selects a position horizontally to clip into. Made by [agreed](https://github.com/aisiaiiad)!

**Use:** `.vault-hclip`

[Back to top](#commands)

---

## .viewnbt

Returns the nbt data for the item in your hand. There is also a Save option that saves the data to a text file. (Credits to etianl :D)

**Use:** `.viewnbt`

[Back to top](#commands)

---

## .world

Tells you some info about the server like world border coordinates, sometimes the players that have played there (does not work on all servers), and other things. (Credits to etianl :D)

**Use:** `.world`

[Back to top](#commands)
