# About this module
This module handles the rounds system in the game mode.

## Enumerations:

**Round States**

* ROUND_WAITING = 0
* ROUND_PREP = 1
* ROUND_ACTIVE = 2
* ROUND_POST = 3

**Win States**

* WIN_NONE = 0
* WIN_TIME = 1
* WIN_INNOCENT = 2
* WIN_TRAITOR = 3

## Console Variables:

|ConVar|Default Value|Flags/Realm|Description|
|---|---|---|---|
|_ttt_roundtime_seconds_|600|Replicated, Archived|How long does the round last in seconds.|
|_ttt_rounds_per_map_|7|Replicated, Archived|How many rounds per map|
|_ttt_dev_preventwin_|0|Server|Should we allow rounds to end.|
|_ttt_dev_preventstart_|0|Server|Should we allow rounds to start.|
|_ttt_post_time_|30|Server, Archived|How long post time lasts in seconds.|
|_ttt_prep_time_initial_|60|Server, Archived|How much prep time is there for the first round in seconds.|
|_ttt_prep_time_|30|Server, Archived|How much prep time is there in seconds for any round but the first.|

## Hooks:

**TTT.Rounds.Initialize** - _Shared_
 - **Desc:** Called when the rounds system is being initialized.

**TTT.Rounds.StateChanged** - _Shared_
 - **Desc:** Called when the round state changed.
 - **Arg One:** WIN_ enum, the win type.

**TTT.Rounds.RoundEnded** - _Shared_
 - **Desc:** Called when the round ended.
 - **Arg One:** WIN_ enum, the win type.

**TTT.Rounds.MapEnded** - _Shared_
 - **Desc:** Called when enough rounds have passed that the map should change.
 - **Arg One:** WIN_ enum, the win type.

**TTT.Rounds.ShouldStart** - _Server_
 - **Desc:** Called when we want to see if we should start a new round.
 - **Return:** Boolean, should we start a round.

**TTT.Rounds.RoundStarted** - _Server_
 - **Desc:** Called when we just started a round.

**TTT.Rounds.ShouldEnd** - _Server_
 - **Desc:** Called when we want to see if we should end the current round.
 - **Return:** Boolean, should we end the round.

**TTT.Rounds.RoundEnded** - _Server_
 - **Desc:** Called when the round ends.
 - **Arg One:** WIN_ enum, the round win type.

**TTT.Rounds.EnteredPrep** - _Server_
 - **Desc:** Called when the round entered preparation.

**TTT.Rounds.EnteredPost** - _Server_
 - **Desc:** Called when the round entered post round.
