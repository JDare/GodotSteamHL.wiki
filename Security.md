Each RPC and RemoteSet require explicit whitelisting in your code. This is designed to stop peers from sending arbitrary packets to invoke any other methods in your code. Each method/property registered as network available (especially on the server) should expect clients to be sending inappropriate data and handle those cases gracefully.

To whitelist methods and properties, use the appropriate SteamNetwork functions:
```
register_rpc(self, "method_name", SteamNetwork.PERMISSION.SERVER)
register_rpcs(self, [["method_name", SteamNetwork.PERMISSION.SERVER], ["other_method", SteamNetwork.PERMISSION.SERVER]])
register_rset(self, "health", SteamNetwork.PERMISSION.SERVER)
```

### Permissions
Despite permissions being set when registering RPCs/RSets (SERVER or CLIENT_ALL) with SteamNetwork, this cannot stop that function being invoked locally like native Godots HighLevel Networking would. It maybe worth adding extra checks before branching into code that could potentially be executed on the server. You can use `SteamNetwork.is_server()` to check whether a user should have permission to execute code or not.

With the SERVER or CLIENT_ALL permissions, they are more for future proofing as it is incredibly unlikely that the situation could arise where a client could actually talk to another client directly as they are not connected.

### Connecting
As of right now with the current server/client architecture, peers can ONLY connect to the **OWNER** of the Steam lobby. They are the de-facto host/server for the session. The library is designed in mind with them being authoritative over any shared gameplay state.

If you would want all client RPCs to be relayed to all other clients by default, you can probably alter the `_execute_rpc` function in `steam_network.gd` to also broadcast the rpc to other clients once its been validated.