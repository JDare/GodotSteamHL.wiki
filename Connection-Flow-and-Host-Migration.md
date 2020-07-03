As mentioned in previous documents the connection architecture is configured with a single peer as the host/server. Connections are established in the following steps:

1. User A Creates a lobby and automatically becomes host. As they are the only user in the lobby, there are no peers to connect to.
2. User B Joins lobby. This emits the player_joined_lobby signal.
3. User A initiates a handshake by sending a packet through steams P2P connection with the packet type: PACKET_TYPE.HANDSHAKE
4. User B Receives an incoming P2P Connection Request through Steams SDK. If the connection is from User A (the lobby host) the connection is accepted.
5. User B responds with a PACKET_TYPE.HANDSHAKE_REPLY to User A to confirm they can communicate.
6. User A upon receiving the HANDSHAKE_REPLY packet will update its internal state of peer User B to confirm the connection and broadcast that state to all other peers.

If a user disconnects or leaves the lobby they are removed from the peer state which is then broadcast to all remaining peers to update their own state.

If the host/lobby owner leaves or disconnects a new user is chosen by Steam to become lobby owner. This will fire a `lobby_owner_changed` from `SteamLobby` which will start the process of a host migration.

## Host Migration

1. Upon a new host being selected, all peers immediately reset their internal peer state and close any connections they had to the old host.
2. The newly selected peer will auto configure itself to be the new server and initialize p2p requests to all remaining peers in the lobby. (following the steps outlined above for each user).
3. Once all users have reconnected to the new host, all RPCs and Rsets will be automatically configured to work without any changes. You can try this in the lobby example by clicking the "Change Host" button with a non-host user selected. Notice how the old host can no longer drag the slider but the new host can.