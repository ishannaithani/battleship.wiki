## Approach 1: WebSockets
The game will be played in realtime with multiple player connected to each other. We require the client to send packets to the server and server sending/broadcasting data simultaneously. We cannot use HTTP REST APIs as the client has to send a request to the server to actually receive data. The current system design will require some changes to accommodate online mode. 

### What are the challenges
* Current design has access to both `playerState` within the `GameState`. The application is aware of where both players `Ships` are placed. We need to remove the opponent's data pertaining to location of his `Ships` 
* 

## Approach 1: WebRTC Peer to Peer


