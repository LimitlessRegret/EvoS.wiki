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

## Player spawning

There are three objects per player on the server, the character object (e.g. `Scoundrel` for Lockwood), `ActorTeamSensitiveData_Friendly` and `ActorTeamSensitiveData_Hostile`.
Only one of the `ActorTeamSensitiveData` objects is sent to each client, depending on their team.

1. 
