## Custom Grid
The current system's 10x10 `BaseGrid` is driven by the `DefaultGridDimesions` which is an enum of `Rows`, `Columns` and `CellSize`. Right now these values are fixed to `10`, `10` and `32` respectively. These value are used by the `BaseGrid` component to generate the grid of the required size.

We can design an input control take ask for the values for `Rows` and `Columns` from the user before start of the game. This could be an input range slider from a minimum value of 10 to a maximum of 30, for example. 

We will need to need to update our `GameState` to have the `DefaultGridDimesions` instead of a fixed enum. One we move the grid's dimensions into the state, we will be able to update the state based on user inputs and render the required grid with user defined sizes.

### Rough sketch of the interface and state update
<img src="https://raw.githubusercontent.com/ishannaithani/battleship/master/diagrams/Custom%20Grid.png" alt="drawing" width="700"/>

## Custom Ships
The current system builds/generate the `Ships` from a `JSON` file called [ships.data.ts](https://github.com/ishannaithani/battleship/blob/master/src/utils/ships.data.ts) which has information about the `Orientation` of the ship, and the length of the ship. This data is used by the `renderShipsHelper` method of the `ShipContainer` component to dynamically render ships. To enable the user to specify these values, we can envision an interface where the user can configure a `Ship's` properties like - 

* Orientation - Select either horizontal or vertical
* Length - Input range slider from minimum 1 (square ship) to a max value. Implementation Detail: We can have some validation on the length as  value should be less than - 
  * `GridDimension.Column` if orientation is horizontal
  * `GridDimension.Row` if orientation is vertical
* Add Ship - We can create a state variable `availableShips` on `GameState` which would be updated as we keep adding our configured ships. This state would then be fed to `ShipContainer` to render the subsequent ships.


### Rough sketch of the interface and state update
<img src="https://github.com/ishannaithani/battleship/blob/master/diagrams/Custom%20Ship.png" alt="drawing" width="700"/>


 
