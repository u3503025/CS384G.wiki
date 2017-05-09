# Perlin Noise

It is quite intuitive for us to consider using some random noise to simulate all kinds of textures. However, most random functions provided in the math libraries cannot satisfy this requirement very well. The reason behind this is that all those random results are not "smooth" enough, so our goal here is to find a function to generate some noise, which changes smoothly in some dimension and use it to simulate the texture. In this project, we adopted Perlin's method in 1985, which is also called the "Perlin Noise".

We will not dive into the technical details of Perlin noise since the underlying math is not the focus of this project. The basic idea of Perlin noise is to first create a seeded random number series and then apply an interpolation on these number series between the terms. The way of "filling in" the gap depends on your own choice of function. Once nice property of Perlin noise is that it can be scaled to any number of dimensions. In this project, we mainly use it in a 2-d space since we are generating 2-d texture. In such a setting, the function takes a 2-d vector (usually a position vector) as the input and output a random number in the range of (0, 1). 

# Marble Texture: An Example of a Solid Texture



# Other Examples

## Cloud

## Fire