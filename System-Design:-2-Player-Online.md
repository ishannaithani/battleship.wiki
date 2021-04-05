## Approach: WebSockets
Why WebSockets - The game will be played in realtime with multiple player connected to each other. We require the client to send packets to the server and server sending/broadcasting data simultaneously. We cannot use HTTP REST APIs as the client has to send a request to the server to actually receive data. The current system design will require some changes to accommodate online mode. 

### Challenges
* Presently, both players are physically present and the game is played on the same device. In online mode, we would need to devise a strategy of how to introduce and connect both players.
* In the existing system, `GameState` is updated based on the player events i.e. a click (both players and same device/browser) that executes the `fire` method that would `dispatch` certain actions to update the `GameState`. This would trigger a re-render and update the UI. In an online scenario, the opponent is remote and the user events would need to converted be socket events.
* Current design has access to both `PlayerState` within the `GameState`. The application is aware of where both players `Ships` are placed. We need to remove the opponent's data pertaining to location of his `Ships`.

### Assumptions
* There is no user login/authentication required to the play the game. The `PlayerIdentifiers` are generated at runtime.
* There is no option to save the game. The game state is not persisted.

### Solutioning
We will need to set up a server on the backend to which our players will be connected. This can be achieved with [Express](https://expressjs.com/) with [Socket.IO](https://socket.io/) (abstraction built over the WebSockets protocol) - keeping things within the JavaScript ecosystem. We can host the socket server on a cloud service provider such as Azure and get the server address and port so that our player client can connect.

#### Starting a game
When a player has placed all his `Ships` on the `BaseGrid`, they can click the start button. This will initiate a call to connect to the socket server. We can do this in the [startGame](https://github.com/ishannaithani/battleship/blob/535d50e04acab3437985a9ff60b0843ca23ab5ad/src/components/game/PlayerActions.tsx#L27) function of `PlayerActions`




## Approach 1: WebRTC Peer to Peer