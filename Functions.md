## Functions
Note that all functions will return "ERROR: <error message>" messages if something went wrong, you don't need to check for 'undefined'-variable returns.

```javascript
String getServerIcon()
// Returns a String containing a full html <img> tag including the server-icon src data.
// Example: "<img src='data:image/png;base64,(base64-encoded-image-string)' id='server-icon'>"

String getServerHostname()
// Returns a String containing the raw hostname of the server.

String getServerAddress()
// Returns a Stringcontaining the server ip address followed by a ':' and the server port
// Example: "149.210.238.117:30120"

Array(String) getResources()
// Returns a String Array of server resources (currently active on the server).

String getResource(INT resourceId)
// Returns a String containing the name of the specified resourceId.
// The resourceId should be an int between 0 and the total count of installed resources.

INT getResourceCount()
// Returns an INT representing the amount of loaded resources.

Array(Player) getPlayers()
// Returns an Array of type Player (object) containing a list of players.

Player getPlayer(INT playerId)
// Returns a Player object specified by the playerId that was passed on.
// playerId should be between 0-32 (it's not the same as the FiveM Server Player Id!!!!)
// to get the ServerPlayerId use: getPlayerServerId()
// to get get a PlayerID from a ServerID, use getPlayerIdFromServerId(playerServerId)

INT getPlayerIdFromServerId(playerServerId)
// Returns an INT representing the PlayerID.
// playerServerId must be a valid FiveM Server ID.
// If there's no player matching the specified playerServerId this error will be returned:
// ERROR: Invalid PlayerServerID or the specified player is offline

INT getPlayerServerId(playerId)
// Returns an INT representing the FiveM serverId for the specified playerId.

String getPlayerIp(playerId)
// Returns a String containing a client IP address and the port being used.
// Will return "private" if the IP is hidden by the endpoint privacy flag in the server.cfg file.

INT getPlayerPing(playerId)
// Returns an INT representing the ping in ms between the server and and the client.

String getPlayerName(playerId)
// Returns a String containing the PlayerName of the specified playerId.

Array(String) getPlayerIdentifiers(playerId)
// Returns an Array of type String, containing the identifiers of the specified playerId.

String getPlayeridentifierFromIndex(playerId, identifierIndex)
// Returns a String containing the specified identifier from the specified player.
// Example: getPlayerIdentifiersFromindex(0, 0)
// Could look something like this: "steam:xxxxxxxxxxxxx"
// This function will return different error messages for different usage problems.

INT getPlayerCount()
// Returns an INT representing the amount of players currently online.

INT getMaxPlayerCount()
// Returns an INT representing the maximum amount of players allowed on this server (INT between 1 - 32).

String getGameType()
// Returns a String containing the GameType.

String getMapName()
// Returns a String containing the MapName.

BOOL isScriptHookEnabled()
// Returns true when scripthook is enabled, returns false when scripthook is disabled.

String getServerVersion()
// Returns a String containing the serverVersion.

```

If I've missed any functions or you have ideas for more functions, just let me know.