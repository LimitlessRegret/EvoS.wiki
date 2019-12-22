# GameServer notes

## Initial object spawning

The GameServer effectively prespawns all objects (players, powerup spawners, powerups) before clients join. It doens't strictly need to be implemented as such, however it ties in nicely with the usual replay reconnection logic.

## Initial client conenction

1. Client sends `AddPlayerMessage` - doesn't appear to contain any useful information
2. Client sends `LoginRequest`
   - `AccountId`
   - `SessionToken`
   - `PlayerId`
     - Assigned by the lobby server, `0` - `8`, with the last `playerId` always being the pseudo player `Spectator`
   - `LastReceivedMsgSeqNum`
     - Appears to be part of an unfinished/unused mechanism for fast reconnection to the game server
3. Server sends `CRCMessage`
   - Contains a list of all `NetworkBehaviour`s the server has loaded for the current session
   - On mismatch, the client logs the `NetworkBehaviour`s it expected to receive, and continues as normal
4. Server sends `LoginResponse`
   - `Success`
   - `Reconnecting`
   - `ErrorMessage`
   - `LastReceivedMsgSeqNum`

## Map asset loading

Following the initial client login, the client starts loading the map and other assets.

Client both sends and receives `AssetsLoadingProgress` detailing current progress.

Once the client finishes loading the `Level`, `Character` and `Vfx`, it sends `AssetsLoadedNotification`. This signals the server to send the initial spawn replay to the client.

1. Server sends `ReconnectReplayStatus` with `WithinReconnectReplay` set to `True`
2. Server sends `SpawningObjectsNotification` with the total number of objects to be spawned (Not quite sure how this is determined, perhaps not including `ActorTeamSensitiveData` objects)
3. Server sends `ObjectSpawnFinishedMessage` with `State` set to 0
4. Server sends all `ObjectSpawnSceneMessage`s and most `ObjectSpawnMessage`s
5. Server sends `ReconnectReplayStatus` with `WithinReconnectReplay` set to `False`
6. Server sends a few remaining `ObjectSpawnMessage`s
   - Not sure why these are sent after `ReconnectReplayStatus`
7. Server sends `ObjectSpawnFinishedMessage` with `State` set to 1
8. (Server has sent all non-player object spawns)
9. **Server waits for all clients to reach this point**
10. Server starts sending player object spawn packets (See below)
11. Server updates `CommonGameLogic/GameFlow`, adding a list of `Player` structs containing `tag`, `accountId`, `id`, `connectionId`
12. Server updates `SceneGameLogic/GameFlowData`, updating the `GameState` to `SpawningPlayers`

## Player spawning

There are three objects per player on the server, the character object (e.g. `Scoundrel` for Lockwood), `ActorTeamSensitiveData_Friendly` and `ActorTeamSensitiveData_Hostile`.
Only one of the `ActorTeamSensitiveData` (henceforth, `ATSD`) objects is sent to each client, depending on their team.

The two `ATSD` objects are essentially one object with a filter on the information shared.

- e.g. The `Friendly` variant would contain information about the currently queued ability during decision phase, while the `Hostile` variant would not.

1. Server sends `ObjectSpawnMessage` for the `ATSD` variant as appropriate wrt the receiving client
2. Server calls `RpcMovement` RPC on the `ATSD` object as a `Teleport` to the initial spawn square
3. Server sends `ObjectSpawnMessage` for the players character object (e.g. `Scoundrel`)
4. Server sends `OwnerMessage` **only to** the player who will be controlling this character, with the `netId` of the character object
5. Server updates (`OP_SET`) `AbilityData.currentCardIds` SyncList with the player's loadout catalysts
6. Server initializes (`OP_ADD`) `ActorStats.modifiedStats` SyncList with the characters base stats (TBC)
7. Server initializes `TimeBank.consumablesRemaining` to `2`
   - There's no reason this couldn't be done earlier, not needing to be done after initial spawn

The client will `start` objects for which it received an `OwnerMessage` for. After this completes, it will send two `PlayerObjectStartedOnClientNotification` packets, with two different packet ids: `55` and `65`

- TODO add detail about the two different notifications

After all player objects have been spawned:

1. Server updates `SceneGameLogic/GameFlowData`, updating the `GameState` to `StartingGame`

After all connected players have responded with `PlayerObjectStartedOnClientNotification`s:

1. Server updates `SceneGameLogic/GameFlowData`, updating the `GameState` to `Deployment`

## Starting the match

1. Server calls `RpcSetMatchTime` on `CommonGameLogic` with `TimeSinceMatchStart` as `0`
2. Any powerups the can spawn, spawn
3. For all character objects:
   1. Server calls `RpcApplyAbilityModById` setting ability mods on each skill, as per players loadout
   2. Server updates (`OP_SET`) `AbilityData.cooldownsSync` SyncList with initial skill cooldowns (typically with `1`, as no abilities can be used on the first turn)
   3. Server updates (`OP_SET`) `AbilityData.statusCounts` SyncList setting index `3` to `1`
      - TODO, what is this? Initial spawn sprint status?
   4. Server updates (`OP_SET`) `AbilityData.statusDurations` SyncList setting index `3` to `0`
      - TODO, what is this?
   5. Server calls `RpcTurnMessage` with `TURN_START`, extra: `0`
4. Server calls `RpcUpdateBarriers` on `CommonGameLogic`
5. Server calls `RpcUpdateTimeRemaining` on `SceneGameLogic` with `TimeRemaining` set to approx `20.9` seconds
   - As this occurs when the client is doing the map intro cinematic, just prior to the turn
6. Server updates `SceneGameLogic/GameFlowData`, updating the `GameState` to `BothTeams_Decision`
7. Server does some final update on all character and `ATSD` objects
   - TBC what this exactly entails
