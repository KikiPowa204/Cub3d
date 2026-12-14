*This project has been created as part of the 42 curriculum by knajmech, bastalze.*

# cub3D

## Description
Cub3d is a raycasting project which recreates the DOOM/Wolfenstein gaming
engine.

The project is done in C, using MiniLibX library to map the processed data onto
the screen according to the pixels in question. Our map uses a 1D array map
based on which we project a top down view mini map. The 3D effect  of the game is achieved via raycasting.

For the angle of the player view we use radians - a rotational matrix using 0 to 2 * PI.

We use DDA to raycast on a horizontal and vertical collision length and then
take the shorter of the two lengths. This helps us determine the projected
distance of walls on the screen. The raycasting projection or "vision cone" on
the minimap was done using the Bresenham algorithm.

The project was a graphical project where the execution part was done together
as a group, and then parsing and polishing was divided between the two of us.

## Instruction

MiniLibX library is required to run binary.

1. Run "make" in the root directory.
2. Run binary with ./cub3D <path to .cub map>
3. Controls are WASD (+ Lshift to speed up) and left and right arrow are used to rotate.
4. Use ESC key or X on window to close game.

### Description file

This project comes with a variety of description files in the map/ folder.
If you want to use your own map, note that given description file needs to have a .cub extension and the layout is as follows:
1. First part containing the textures for walls and colours for floor and ceiling
	- The elements of the top part must begin with its type identifier, followed by its information
	- Wall elements start with the identifier (NO, SO, WE, EA) separated by space(s) followed by the texture path. The texture needs to be an xpm file format (< 1000px side length will make it run smoother)
	- Floor/ceiling elements start with the identifier (F, C) separated by space(s) followed by the RGB-colours. The colour block is formatted as number followed by a comma and optional space(s). Colours are three digits (in order R, G, B) ranging from 0 to 255
	- Each element can be separated by empty line(s) and can be trailed by spaces
	- There is no fixed order in which the elements must appear
2. Second part contains the map
	- It must be composed of only 6 possible characters: 0 for a floor tile, 1 for a wall, and N,S,E or W for the player’s start position and spawning orientation. Space also is a valid character which is deemed as a void tile on the map.
	- The map must be surrounded by walls (it mustn't be possible to see or walk out)
	- To create a shape that doesn't have a straight right edge use spaces to offset the beginning of the map line

Space is the char corresponding with 32 on the ASCII table.

Examples of description files:

	NO ./path_to_the_north_texture  
	SO ./path_to_the_south_texture  
	WE ./path_to_the_west_texture  
	EA ./path_to_the_east_texture  

	F 220, 100, 000  
	C 225, 030, 000  

			1111111111111111111111111  
			1000000000110000000000001  
			1011000001110000000000001  
			1001000000000000000000001  
	111111111011000001110000000000001  
	100000000011000001110111111111111  
	11110111111111011100000010001  
	11110111111111011101010010001  
	11000000110101011100000010001  
	10000000000000001100000010001  
	10000000000000001101010010001  
	11000001110101011111011110N0111  
	11110111 1110101 101111010001  
	11111111 1111111 111111111111

---

	NO ./path_to_the_north_texture  
	SO ./path_to_the_south_texture
	F 220,100,0  
	C 225,30,0 
	WE ./path_to_the_west_texture  
	EA ./path_to_the_east_texture  

		  11111111111111111111111  
		 1000000000110000000000001  
	    1011000001110000000000001  
	   1001000000000000000W00001  
	 1111111110110000011100000001  
	10000000001100000111011111111  
	 11110111111111011100000010001  
	  1111011111111101110101001001  
	11000000110101011100000010001   
	11111111 1111111 111111111111


## Resources
- [Raycasting tutorial](https://www.youtube.com/watch?v=gYRrGTC7GtA)
- [DDA Tutorial](https://www.youtube.com/watch?v=NbSee-XM7WA)
- [3D Graphics Tutorial](https://www.youtube.com/watch?v=qjWkNZ0SXfo)
- [Raycasting tutorial](https://lodev.org/cgtutor/raycasting.html)
- [Trigonometry](https://www.mathsisfun.com/sine-cosine-tangent.html)
- [Calculating RGB to int](https://www.vbforums.com/showthread.php?186884-Convert-an-RGB-value-to-a-long-or-a-long-to-RGB)
- [cub3D Tester](https://github.com/VestaManuyko/Cub3D_tester)
- [MiniLibX manual](https://harm-smits.github.io/42docs/libs/minilibx/images.html)

### Use of AI
- LLM Claude was used to finalize the understanding of how to make the raycasting logic work. It helped understand the descrepency in length depending on if our vertical line hit first, or the horizontal one.
- Used to figure out the texture mapping for the projected walls.
