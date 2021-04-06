## Custom Grid
The current system's 10x10 `BaseGrid` is driven by the `DefaultGridDimesions` which is an enum of `Rows`, `Columns` and `CellSize`. Right now these values are fixed to `10`, `10` and `32` respectively. These value are used by the `BaseGrid` component to generate the grid of the required size.

We can design an input control take ask for the values for `Rows` and `Columns` from the user before start of the game. This could be an input range slider from a minimum value of 10 to a maximum of 30, for example. 

We will need to need to update our `GameState` to have the `DefaultGridDimesions` instead of a fixed enum. One we move the grid's dimensions into the state, we will be able to update the state based on user inputs and render the required grid with user defined sizes.

### Rough sketch of the interface and state update
<img src="https://raw.githubusercontent.com/ishannaithani/battleship/master/diagrams/Custom%20Grid.png" alt="drawing" width="700"/>

## Custom Ships


