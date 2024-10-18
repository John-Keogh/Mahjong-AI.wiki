# Tile Class Overview

The `Tile` class is designed to represent individual game pieces (or tiles). This class encapsulates the essential attributes and behaviors of a tile, including its suit, rank (if applicable), and methods for printing, comparing, and displaying tile information.

## Attributes

* `suit`: Represents the category or "suit" of the tile, which could be "stick", "circle", or "10k".
* `rank` (optional): The rank of the tile within its suit (1-9). If the tile doesn't have a rank (such as for suits of color or cardinal direction), this attribute is set to None.

## Methods

`__init__(self, suit, rank=None)`: Initialization

`__repr__(self)`: Representation (useful for debugging)

`__eq__(self, other)`: Allows for comparison between two tiles

`display(self)`: Prints a tile's suit and rank (if applicable) in an easy to read format
