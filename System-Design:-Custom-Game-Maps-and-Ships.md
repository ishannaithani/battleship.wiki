## Custom Grid
The current system's 10x10 `BaseGrid` is driven by the `DefaultGridDimesions` which is an enum of `Rows`, `Columns` and `CellSize`. Right now these values are fixed to `10`, `10` and `32` respectively. 

We can design an input control take ask for the values for `Rows` and `Columns` from the user before start of the game. This could be an input range slider from a minimum value of 10 to a maximum of 30, for example. 

We will need to need to update our `GameState` to have the `DefaultGridDimesions` instead of a fixed enum.

![](https://drive.google.com/file/d/1O-kIWKKdopkWbdWWOduDwt2lCnDuzeFt/view)


