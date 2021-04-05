## Approach 1: WebSockets
The game will be played in realtime with multiple player connected to each other. We require the client to send packets to the server and server sending/broadcasting data simultaneously. We cannot use HTTP REST APIs as the client has to send a request to the server to actually receive data. The current system design will require some changes to accommodate online mode. 

### What are the challenges
* Presently, both players are physically present and the game is played on the same device. In online mode, we would need to devise a strategy of how to introduce and connect both players.
* In the existing system, `GameState` is updated based on the player events i.e. a click (both players and same device/browser) that executes the `fire` method that would `dispatch` certain actions to update the `GameState`. This would trigger a re-render and update the UI. In an online scenario, the opponent is remote and the user events would need to converted be socket events.
* Current design has access to both `playerState` within the `GameState`. The application is aware of where both players `Ships` are placed. We need to remove the opponent's data pertaining to location of his `Ships` 


## Approach 1: WebRTC Peer to Peer


