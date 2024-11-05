# Noise Functions
Noise functions can be used to map 2D locations to a pseudo-random value.
By deciding a threshold, 
they can be used to decide what material should be where.
This technique is used by games like Minecraft to procedurally generate an unlimited, seemingly random world.
# Layering
This game uses one noise function to decide the height level of a position.
Depending on the return-value of the noise function, a location will be
dirt, grass, or some type of stone.
Another noise function is used for the ores, one for each.
Depending on seed, threshold and density, 
this can be used to decide how rare an ore should be.
Additionally, there is a check, 
whether the ore is situated at the right height.