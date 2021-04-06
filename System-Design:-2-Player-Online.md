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
When a player has placed all his `Ships` on the `BaseGrid`, they can click the start button. This will initiate a call to connect to the socket server. We can do this in the [startGame](https://github.com/ishannaithani/battleship/blob/535d50e04acab3437985a9ff60b0843ca23ab5ad/src/components/game/PlayerActions.tsx#L27) function of `PlayerActions`.

When a connection has been successfully made with the server, on the client side `socket.on('connect', callbackFn)` is invoked and we receive the the `socketID` which is unique to this connection. Moving forward we can treat this as the current player's ID.

#### Room
When the first player makes the connection with the socket server, the server can also generate a unique ID called `roomID` and `join` that player in the room. On the event `on("connection", callback(socket) => {})`, we can use `socket.join(roomId)`. This `roomID` will be returned back to the client.

#### Inviting the second player
Once the first player has the `roomID`, we can generate a URL and add the `roomID` as a query parameter or a path parameter. This can be shared with the second player. When this URL is entered in the browser, we can detect the presence of a `roomID` and try to `join` that room after second player has connected to the socket server.

Once the second player has joined the room, we can emit a `broadcast` message in `room` that the game is started and we can update the `GameState.started` flag by dispatching our existing `ActionKind.StartGame` action.

#### Player turn management
By default, the first turn is the player that connected first. We can reuse the `PlayerState.currentTurn` to conduct turn management. However, we would need the server to inform the first player about their turn. With the join room broadcast message, we can send another field `currentTurn` with first player's socketID. The first player client would match the ID and set `PlayerState.fireEnabled` to `true` for the opponent's grid. The existing actions `ActionKind.SetCurrentTurn` and `ActionKind.ToggleIsGridEnabled` can be used to perform this state update.

#### Firing on opponent's grid
In the existing system, we have an event listener on click of the `Cell`. This executes the `fire` method of `Cell` component. We can modify this to emit a message `socket.to(roomId).emit('fire', { rowIndex, columnIndex })` on socket channel that can send payload such as `rowIndex` and `columnIndex`. The socket server can relay this message to the other player in the room which can receive this like `socket.on('fire')`.

The opponent's client can lookup the the `PlayerState.GridState[rowIndex][columnIndex]` to check wether the `CellState.state` was busy or empty. If busy, the next `StateValue` is a miss otherwise it is a hit. We can then update this by call the `ActionKind.SetCellHitMissState` and `ActionKind.UpdateShipTracker` and emit a message  `socket.to(roomId).emit('cellUpdated', { rowIndex, columnIndex, newCellState })`. 

#### Ship Sink/Destroy
Whenever a player receives a `fire` on their socket their client would know if its a hit or a miss. Subsequently, the client can check in `PlayerState.ShipTracker` to check if the `ship.sunken` is `true`. If `true`, the client can return the ship's locations on the socket like `socket.to(roomId).emit('shipSunk', { locations: ship.locations })`

#### Player Victory
Whenever a player receives a `fire` and its a hit, the client can call the `checkPlayerVictory` method. This methods looks up into the `ShipTracker` map of ships and determines if all ships are sunk. Then, we can send a socket message to the room broadcasting the victory with playerId in event called `gameOver`. On the listener of this socket event, we can check if the winnerId equals our playerId (or vice-versa), we can set the `winner` boolean in the `PlayerState`. This state update will subsequently subsequently display the `<GameResult />`

### Sequence Diagram

<img src="https://github.com/ishannaithani/battleship/blob/master/diagrams/socket-sequence.png" />
