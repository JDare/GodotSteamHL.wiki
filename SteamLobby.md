### Connections

These are all the connections emitted from the SteamLobby autoload.

```
player_joined_lobby(steam_id)
player_left_lobby(steam_id)
lobby_created(lobby_id)
lobby_joined(lobby_id)
lobby_join_requested(lobby_id)
lobby_owner_changed(previous_owner, new_owner)
chat_message_received(sender_steam_id, message)
```

### Functions

```create_lobby(lobby_type: int, max_players: int)```

Starts the process to create a lobby of type `lobby_type` with max players. `lobby_type` is one of `Steam.LOBBY_TYPE_*`. When completed, the signal `lobby_created` will emit.

```join_lobby(lobby_id: int)```

Similar to create lobby, this will start the process of joining the lobby specified in the lobby_id. The `lobby_joined` signal will be fired upon completion.

```leave_lobby()```

Leaves the lobby and terminates any potential connections with lobby members.

```get_lobby_members() -> Dictionary```

Returns a dict of `steam_id: steam_name` for each member in the lobby.

```get_lobby_id()```

Returns the lobby ID your Steam Session (the current user) is connected to. (0 if none)

```in_lobby() -> bool```

Returns a bool as to whether your Steam Session is in a lobby or not.

```is_owner(steam_id = -1) -> bool```

Returns a bool as to whether the steam_id provided is the owner of this lobby. If no steam_id is provided, it will use the current user.

```get_owner()```

Returns the steam_id of the current owner of the lobby.

```send_chat_message(message: String) -> bool```

Sends a chat message to the lobby, this will emit a `chat_message_received` signal on each user connected to the lobby.