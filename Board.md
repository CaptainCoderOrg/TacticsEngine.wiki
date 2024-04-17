# Board

* The board represents a 2D area of *tiles* that can be occupied by *figures* and *props*.

## Position

* A Position has an X and Y coordinate (no Z / height dimension)
* Below is a diagram of positions to board coordinates

![Board Coordinate Declaration](imgs/BoardCoordinateDeclaration.png)

## Tile
* A tile may contain up to 1 figure
* A tile may contain up to 1 prop

*Note*: A tile may contain both a figure and a prop

## Figures

* A figure represents the tiles that a Hero or Enemy occupies on the board
* A figure may occupy one or more tiles on the board
* A figure has a width and a height
* A figure has a Position (X, Y) representing the top left tile that is occupied by the figure

![Figure Size](imgs/FiguresExample.png)



## Props

### Treasure
* Healing Potion
* Energy Potion
* Gold
* Equipment

### Container
* Chest

### Obstacles
* Rubble
* Water
* Pit

### Miscellaneous
* Staircase
* Town Portal

