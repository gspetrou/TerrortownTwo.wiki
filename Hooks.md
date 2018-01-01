# Hooks
## Overview
With the exception of [default Garry's Mod hooks](http://wiki.garrysmod.com/page/Category:GM_Hooks), every hook's name is in the format of TTT.ModuleName.HookName. Below is a list of all non-default hooks sorted by module. 

### Index
* Language - Handles language translations
* Map - Handles map entities and player spawning
* Player - Handles player models, movement, spectating, and more
* Roles - Handles the roles given to players
* Rounds - The round system
* Scoreboard - All scoreboard related things

[test](#player-oriented-settings)

***

### (#player-oriented-settings)

***

**TTT.PlayerSettings.SetSpawnModel**
* Server
* Description: This hook is called on initialization to set the player model for the length of the map.
* Return: String, path to the model all of the players should spawn with.

**TTT.PlayerSettings.SetSpawnColor**
* Server
* Description: Called at the start of every round to set everyone's color for that round.
* Return: Color, to set people to at round start.

**TTT.PlayerSettings.SetCustomSpawnModel**
* Server
* Description: Called when a player's model needs to be set. You can give players custom spawn models here by returning a path to a model.
* Arg One: Player, to see if they should get a custom spawn model.
* Return: String, path to a model to give this player.

**TTT.PlayerSettings.SetCustomPlayerColor**
* Server
* Description: Called when a player's color needs to be set. You can give a player a custom color here.
* Arg One: Player, to be given a custom color.
* Return: Color, the player color to give to the player.