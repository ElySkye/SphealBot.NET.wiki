# Instructions
Have the Pokémon hold the swap item as specified
Show it to the bot via $rsv or via a Link Code during Distribution of FlexTrade mode
User's choice if they want to press B to retain the original Pokémon (optional)

## OT Swap
Function: Changes existing Pokémon OT to yours
Swap Item: **Antidote**
Can fix admons (Website mons)
Will also changed "Hatched" Eggs met in Link Trade to Picnic
Nicknames also get cleared

Exceptions:
Destiny Marked ditto is included as I offer that on my own bot. Since it's not for breeding, it will change OT
![image](https://github.com/ElySkye/SphealBot.NET/assets/64053909/e9183be9-e4dd-480e-942c-e1d58e4fd669)

## Double Swap - Inspired from [Sinthrill](https://github.com/Sinthrill/SysSwapBot.NET)
Function: Ball + Tera can be done in a single trade

Example 1: Nickname **Level**, Hold **Grass Tera Shard**
Result: Pokémon's Ball changed to Level & Tera override changed to Grass

Example 2: Nickname **Grass**, Hold **Level Ball**
Result: Same result as above

## Pokéball Select
Function: Allows Ball selection on nicknamed mons from the bot's Distribute folder holding the respective Pokéball
Swap Item: **Pokéball of choice**
If it cannot legally be in that ball, it comes in the original ball without their OT
If no held ball, it will come in the original ball with their OT

## Pokéball Swap
Function: Allows Ball swap for existing Pokémon
Swap Item: **Pokéball of choice**
Pokémon gets in the ball it was holding
Paldea Starters can only be in Poké, Great, Ultra
Any non SV / Event mons cannot be ball swapped

## Tera Select
Function: Allows Tera selection on nicknamed mons from the bot's Distribute folder holding the respective Tera Shard
Swap Item: **Tera Shard of choice**
Ogerpon cannot be Tera swapped
Eggs can only be in their base or secondary types
Can only be done on SV caught/obtained due to HOME tracker as it's done via regular OTSwap

## Tera Swap
Function: Allows Tera type swap for existing Pokémon
Swap Item: **Tera Shard of choice**
Ogerpon cannot be Tera swapped
Egg hatches can only be in their base or secondary types
Pokémon gets the New Tera type according to the shard held

## EV Swap
Function: Perform either depending on held item ➜
Reset EVs | EV Raid Preset | EV Comp Preset | EV Tank Preset
Rather than allowing the user free will on their EVs and getting a bunch of bad requests, I decided to just give a few common "presets" for the users to pick from
Pokémon gets resetted EVs or 252 EVs in 2 stats, last 6 EVs are done themself
Raid Presets are minted to Adamant/Modest respectively

Swap Item(s)
EV Reset ➜ **Tiny Mushroom** [Resets ALL EVs]

EV Raid Atk ➜ **X Attack** [Reset ALL EVs, Apply ATK/HP]
EV Raid SP Atk ➜ **X Sp. Atk** [Reset, Apply SPAtk/HP]

EV Comp Atk ➜ **Muscle Feather** [Reset, Atk/Speed]
EV Comp SP Atk ➜ **Genius Feather** [Reset, SPAtk/Speed]

EV Def Tank ➜ **X Defense** [Reset, HP/Def]
EV Sp Def Tank ➜ **X Sp. Def** [Reset, HP/SPDef]

## Trilogy Swap
Function: Performs a trio of actions ➜
Clear Nickname | Level to 1OO | Evolve Species
Swap Item: **Awakening**
First two functions can be done on any legal mon
Evolve ➜ Evolves the Species, all of its stats/details will be cloned

### Species
Rellor | Pawmo | Bramblin
Kalos Sliggoo | White Basculin
Gimmighoul | Primeape | Bisharp

## Friendship Swap
Function: Like Trilogy, but focuses on Friendship
Sets Friendship to MAX & Gives **Best Friends** + **Partner** Ribbons (Nickname: '**null**' to disable ribbons)
Swap Item: **Soothe Bell**
> Eevee only gets friendship, but you get a candy to evolve it
[Species List](https://pokemondb.net/evolution/friendship)

## Gender Swap
Function: Allows Gender swap for existing Pokémon
Swap Item: Destiny Knot
Pokémon becomes opposite Gender
ONLY works for SV caught/obtained due to HOME tracker

## Power Swap
Function: Maxes out all PP for moves & gives relearn TMs for existing Pokémon
Swap Item: **Energy Powder**
Pokémon gets maxed out PPs & relearn moves

## Size Swap
Function: Allows Scale customization [ONLY SV caught/obtained due to HOME tracker]
Swap Item: **Calcium**
Nickname a number from 0 - 255
Pokémon gets the scale you nicknamed
If none defined, you get random
If Jumbo or Mini, mark gets applied

## Mystery Eggs
Function: Receive a Mystery Egg from the bot's Distribute folder [Command: $rme]
Alternative Method:
Trade Pokémon nicknamed Mystery via $rsv or link code distrbution
Receive a random egg
Eggs will be your OT and met in picnic

## Mark Swap
- not added
## Date Swap
- not added