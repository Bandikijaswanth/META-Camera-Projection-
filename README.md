# META-Camera-Projection-
AIM

To compute the 2D image coordinate using the pinhole camera projection model.

PROCEDURE
Initialize the input values: focal length (f), horizontal coordinate (X), and depth (Z)
Apply the projection formula: 
𝑢
=
𝑓
×
𝑋
𝑍
u=
Z
f×X
	​

Substitute the given values
Perform the calculation
Display the resulting pixel coordinate
CODE
# Input values
f = 600   # focal length
X = 3     # horizontal coordinate
Z = 6     # depth

# Projection formula
u = f * X / Z

# Output
print("Pixel Coordinate (u):", u, "px")
OUTPUT

Pixel Coordinate (u): 300 px

RESULT

The projected 2D image coordinate is 300 pixels, obtained using the pinhole camera model.

Mathematical Representation

𝑢
=
𝑓
𝑋
𝑍
u=
Z
fX
	​
