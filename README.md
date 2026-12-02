This project has been created as part of the 42 curriculum by *knajmech*, *bastalze*.

#Description
Cub3d is a ray casting project which recreates the DOOM/Wolfenstein gaming
engine.

The project is done in C, using minilibx library to map the processed data onto
the screen according to the pixels in question. Our map uses a 1d array map
where we have a raycasted minimap, followed by the modelling of the 3d map.

We use a rotational matrix using 0 till 2 * PI.

We use DDA to raycast on a horizontal and vertical collission length and then
take the shorter of the two lengths. This helps us determine the projected
distance of walls on the screen. The raycasting projection or "vision cone" on
the minimap was done using Bresenham.

The project was a graphical project where the execution part was done together
as a group, and then parsing and polishing was divided between the two of us.

#Instruction

Minilibx library is required to run binary.

Binary needs to be executed in the root folder, and the textures file need to
also be in this directory.

Note that given map needs to have a .cub extension and the layout is as follows:



1. Run "make" in the root directory.
2. Run binary with ./cub3D <path to .cub map>
3. Controls are WASD and left and right arrow are used to rotate.
4. Use ESC key or X on window to close game.

#Resources
https://www.youtube.com/watch?v=gYRrGTC7GtA
https://www.youtube.com/watch?v=NbSee-XM7WA
https://www.youtube.com/watch?v=qjWkNZ0SXfo
https://lodev.org/cgtutor/raycasting.html
https://www.mathsisfun.com/sine-cosine-tangent.html
https://www.vbforums.com/showthread.php?186884-Convert-an-RGB-value-to-a-long-or-a-long-to-RGB
https://github.com/VestaManuyko/Cub3D_tester
https://www.youtube.com/watch?v=p8u_k2LIZyo
https://harm-smits.github.io/42docs/libs/minilibx/images.html


LLM Claude was used to finalize the understanding of how to make the raycasting
logic work. It helped understand the descrepency in length depending on if
our vertical line hit first, or the horizontal one.

Used to figure out the texture mapping for the projected walls.
