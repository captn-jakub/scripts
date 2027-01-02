# Polyrhythmic Clocktower

[Blood on the Clocktower](https://wiki.bloodontheclocktower.com) scripts and homebrew creations.


# Homebrew

### <img src="homebrew/the_dude_abides/assets/_meta.png" width=100 align=center /> [The Dude Abides](homebrew/the_dude_abides)


## Characters

### <img src="homebrew/characters/assets/partisant.png" width=100 align=center /> [Partisant (Townsfolk)](homebrew/characters/partisant.json)

**You start knowing 1 in-play Townsfolk. If they die at night, an evil player dies (once). The Demon knows a Partisant is in play.**

Test Script: [Guerrilla Warfare](homebrew/Guerrilla_Warfare.json)

### <img src="homebrew/characters/assets/tank.png" width=100 align=center /> [Tank (Townsfolk)](homebrew/characters/tank.json)

**If more than 1 player dies in the night, you learn this & may choose to die instead.**

The Tank wakes as soon as a second player is marked with the death shroud in a single night. If the Tank chooses to die, the previous 2 players do not die, and no other players die tonight. The previously killed players do not die, so they do not come back to life (they do not gain a new use of their abilities).

Test Script: TBD

### <img src="homebrew/characters/assets/deserter.png" width=100 align=center /> [Deserter (Outsider)](homebrew/characters/deserter.json)

**When there are 4 players alive, you die. If you are executed, a player might die tonight, even if drunk or poisoned.**

Test Script: [Enough Is Enough](homebrew/Enough_Is_Enough.json)

### <img src="homebrew/characters/assets/rampage.png" width=100 align=center /> [Rampage (Minion)](homebrew/characters/rampage.json)

**On your 1st night, choose 3 players: the 1st time you nominate & execute 1 of them, they all might die tonight.**

Test Script: [On a Roll](homebrew/On_a_Roll.json)

### <img src="homebrew/characters/assets/vindicta.png" width=100 align=center /> [Vindicta (Demon)](homebrew/characters/vindicta.json)

**Each night\*, choose a player: they die. If an evil player was executed today, choose another: they die.**

Test Script: [Revenge of the Wicked](homebrew/Revenge_of_the_Wicket.json)


## [Bloodbath](homebrew/Bloodbath.json)

Script containing all above homebrew characters.

Did not give it too much thought, so it's probably bad, but hopefully fun.


# Custom Scripts

Scripts using standard characters only (no homebrew).

| name | author | notes |
| :--- | :---: | :--- |
| [A Few Good Men](custom/A_Few_Good_Men.json) | capt'n jakub | solo Legion<br>[database](https://botcscripts.com/script/6761) |
| [Death Do Us Part](custom/Death_Do_Us_Part.json) | capt'n jakub | all about death |
| [Delegation of Duties](custom/Delegation_of_Duties.json) | capt'n jakub | [database](https://botcscripts.com/script/6763) |
| [Don't Take My Word For It](custom/Dont_Take_My_Word_For_It.json) | capt'n jakub | hard mode: mechanical confirmation all around<br>[database](https://botcscripts.com/script/6764) |
| [Escort Mission](custom/Escort_Mission.json) | capt'n jakub | Hermit-Lunatic-Recluse-Saint |
| [I Know What I'm About, Son](custom/I_Know_What_Im_About_Son.json) | capt'n jakub | Hermit is either Lunatic or Drunk,<br>with the Tinker and Mutant abilities to boot,<br>and a solo Yaggababble:<br>most players can explode at any point |
| [Madness, They Call It Madness](custom/Madness_They_Call_It_Madness.json) | capt'n jakub | everyone's mad about something<br>[database](https://www.botcscripts.com/script/14353) |
| [Miss-a-Line](custom/Miss-a-Line.json) | capt'n jakub | solo Typhon<br>[database](https://botcscripts.com/script/6595) |
| [Must Be Something I Ate](custom/Must_Be_Something_I_Ate.json) | capt'n jakub | extremely ambiguous Cannibal buffet, with Tor to further limit their information at night |
| [One and Done](custom/One_and_Done.json) | capt'n jakub | mostly once per game abilities |
| [Pick-a-Goon](custom/Pick-A-Goon.json) | capt'n jakub | all evil and most good characters choose in the night<br>[database](https://www.botcscripts.com/script/11227) |
| [Stuff Happens](custom/Stuff_Happens.json) | capt'n jakub | Wizard (and Alchemist), Amnesiac, bunch of droisoning<br>[database](https://botcscripts.com/script/6765) |
| [Suspicious Brew](custom/Suspicious_Brew.json) | Puck | solo Kazali |
| [Whose Demon Is It Anyway](custom/Whose_Demon_Is_It_Anyway.json) | Jackson | |


# Contributing

New content can be added via pull request into `main`.

A workflow will run to validate all JSON files against the schema. The schema definition should be periodically pulled from `ThePandemoniumInstitute/botc-release` repo, with the `minItems` and `maxItems` attributes removed to allow storing individual characters in their own files. The workflow also validates the schema itself.

## Content Structure

Custom scripts built with standard (TPI) characters only should be placed in the `custom` directory. 

Homebrew (either full scripts or individual characters) should be placed in a dedicated subdirectory of `homebrew`. 

Scripts for play-testing the homebrew characters should be placed in the `homebrew` directory.

List all new content in the appropriate section above, with a local link to the JSON file, and a link to the almanac and/or the script database, if applicable.