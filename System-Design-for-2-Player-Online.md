## Approach 1: WebSockets
The game will be played in realtime with multiple player connected to each other. We require the client to send packets to the server and server sending/broadcasting data simultaneously. We cannot use HTTP REST APIs as the client has to send a request to the server to actually receive data.

The current design of the system will require some changes to accommodate online mode.

## Approach 1: WebRTC Peer to Peer


