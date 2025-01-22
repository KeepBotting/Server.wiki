# RuneScript Scripting Reference

This document aims to bring new developers up to speed with the basics of writing RuneScript as used by Lost City. Before reading, you are expected to have:

* Lost City's [Server](https://github.com/2004Scape/Server?tab=readme-ov-file#getting-started) set up and running for development on your local machine
    * If you need help with this please visit [#setup-help in Discord](https://discord.com/channels/953326730632904844/1128125019675955270) or [make a post on the forum](https://lostcity.rs/)!
* Decent reading comprehension
* Willingness to ask for help if needed
* Most importantly - a winning attitude!

Knowledge of basic programming fundamentals (variables, functions) will help but is by no means required.

## Intro

RuneScript files are written as plain text with the extension `.rs2`. RuneScript files are placed under `./data/src/scripts` in the server's source tree and are further organized by various criteria (area, quest, skill, etc).

## Triggers

RuneScript operates primarily via **triggers**, which describe how and when to execute functions. Triggers will fire when a player interacts with the game world (typically by clicking) and the functions executed by the trigger are responsible for what actions the game engine will take after the player clicks.

Triggers can be placed in any RuneScript file and the order of triggers does not matter, however it still pays to stay organized!

### Types of Triggers

There are several dozen different triggers but they can be divided up into three main types:

* **Specific** triggers fire when the player interacts with a single NPC or loc ID and use the syntax `[trigger,subject]`  

* **Category** triggers fire when the player interacts with any IDs in a particular category. Categories are prefixed with an underscore so the syntax looks like `[trigger,_category]`

* The **global** trigger acts as a fallback and fires if no other triggers exist ("*Nothing interesting happens*"). The global trigger actually uses a category so the syntax is: `[trigger,_]`

Most triggers you will encounter in everyday use are prefixed with either `op` or `ap`:

* `op`: **Operable** within one tile, requires line of walk, restricted to cardinal directions  
* `ap`: **Approachable** within 10 tiles, requires line of sight

In a nutshell `op` triggers are used for interactions within melee distance (one tile away) and `ap` triggers are used for interactions at range (more than one tile away). Actual usage varies a bit but we'll encounter examples of that later.

Breaking down a bit further, triggers can be categorized by entity type:
* Player: `opplayer`/`applayer`
* NPC: `opnpc`/`apnpc`
* Loc: `oploc`/`aploc`
    * "Loc" is an old Jagex term which refers to any interactable (clickable) scenery found in the game. RSPS parlance calls these "objects" but at Lost City, the name "object" refers to ground items.
* Ground item: `opobj`/`apobj`
* Inventory item: `opheldu` (inventory items cannot be `ap`proached)

### Common Triggers

Here are some real-world examples of common triggers you will encounter:

* `[opnpc1,border_guard_alkharid]`
    * This is the trigger that fires when a player clicks on an Al Kharid border guard. It is a **specific** trigger because its subject is not prefixed by an underscore.
    * The trigger being used here is `opnpc1` which is shorthand for performing `op`eration `1` on an `npc`. The `opnpc1` trigger for the border guard is `Talk-to`.

* `[opnpc2,count_draynor]`
    * This is the trigger that fires when a player clicks on Count Draynor.
    * It is also a **specific** trigger - it is unique to Count Draynor and is not shared by any other NPC.
    * This trigger is `opnpc2` which means performing `op`eration `2` on an `npc`. The `opnpc2` trigger for Count Draynor is `Attack`.

* `[oploc1]`