---
tags: WIP
---
# Definition

The place in which [[Gravity|gravity]] affects an object, it can also be thought as the sum of all the [[Weight|weights]] of all [[Coordinate|coordinates]] of an object.

It's equations represent a balance in all of the momenta of the system.

# Equation
$$
\displaylines{
\sum F_Z = W = \Delta W_1 + \Delta W_2 + ... + \Delta W_n \\
\sum M_y = \bar{x}W =x_1\Delta W_1 + x_1\Delta W_2 + ... + x_1\Delta W_n \\
\sum M_x = \bar{y}W =y_1\Delta W_1 + y_1\Delta W_2 + ... + y_1\Delta W_n \\
\text{This becomes an integral when considering all points of an object:} \\
W = \int dW \\ 
\bar{x}W= \int x\ dW \\
\bar{y}W= \int y\ dW \\
}
$$


Using the formulas of weight of a [[Centroid|centroid]], and the assumptions that carries, the formula for the coordinates of the center of gravity are as such:
$$\displaylines{
\bar{x}A = \int x\ dA \\
\bar{y}A = \int y\ dA
}
$$

Where:
- $\bar{x}$ and $\bar{y}$ is the coordinate of the center of gravity in each coordinate respectively
- $A$ is the area of the plate being analyzed


This goes as well for cables and 1D objects, the only change being changing $A$ for $L$, being the length of the 1D object, most times, the center of gravity is not in the middle of the object. 

# Process

1. Select an appropriate coordinate system
2. Find $dL$, $dA$ and $dV$
3. Solve the integrals, where the bounds of integration are defined by the max length of the perimeter in each coordinate
