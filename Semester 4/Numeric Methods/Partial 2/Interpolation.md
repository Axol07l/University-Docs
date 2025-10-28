---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Interpolation is the process of finding a polynomial function that passes through a set of points with a single equation, that is to say, finding intermediate points between datapoints, this topic is very related to [[Regression]], but we don't care how close the points are to a real data set.

There are many types of interpolation, which depend on the degree of the polynomial, the degree of the polynomial indicates how many points the function passes perfectly as such:

- Lineal Polinomial (Interpolates 2 Points)
- Quadratic Interpolation (Interpolates 3 Points)
- Cubic Interpolation (Interpolates 4 Points)
- Etc...


## Linear Interpolation

Linear interpolation consists of finding a linear equation that passes through 2 points using a straight line, in order to find the equation that interpolates the set of points perfectly, we use the following formula:

$$
y = \left(\frac{y_1-y_0}{x_1-x_0}\right)(x-x_0)+y_0
$$

This states the value of $(x,y)$ from the value of $x$, with the requirement that $(x,y)$ is between $(x_0,y_0)$ and $(x_1,y_1$), and for a better approximation, the region between $(x_0,y_0)$ and $(x_1,y_1$), should be roughly linear.


## Newton's Quadratic Interpolation

A better strategy to interpolate between equations, the function that we must use must have a degree of curvature to it, if we have at the very least 3 points as data, we can use these to make a polynomial of second degree that interpolates the 3 points perfectly with the following equations:

$$
y = a_2x^2+a_1x+a_0
$$

Where:
$$\displaylines{
a_2 = b_0 \\
a_1 = b_1-b_2x_1-b_2x_2 \\
a_0 = b_2-b_1x_1+b_2x_1x_2 \\
}
$$

$b_0$, $b_1$ and $b_2$ are constant that we must determine using the following equations:
$$\displaylines{
b_0 = y_1 \\
b_1 = \frac{y_2-y_1}{x_2-x_1} \\
b_2 = \frac{\frac{y_3-y_2}{x_3-x_2}-b_1}{x_3-x_1}
}
$$



## Newton's Polynomial Interpolation




## Lagrange Interpolation

In Lagrange's Method of Interpolation, it is simply a reformulation of Newton's Polynomials, that avoids the calculation of divided differences, and it is stated with the following sum:

$$\displaylines{
f_n(x) = \sum_{i=0}^n L_i(x)f(x_i) \\
L_i(x) = \prod_{j=0,j\neq i}^n\frac{x-x_j}{x_i-x_j} 
}
$$

Where:
- $n$ is the degree of the polynomial



## Linear System Interpolation

Given points that we want to interpolate through, we can make the following system of equations:
Where the lineal system looks like this:
$$
\displaylines{
a_0+a_1x_0+a_2x_0^2=b_0 \\ 
a_0+a_1x_1+a_2x_1^2=b_1 \\ 
a_0+a_1x_2+a_2x_2^2=b_2 \\ 
}
$$

Where:

- $x_i$ is the x-coordinate of the $i$th point
- $b_i$ are the y-coordinate of the $i$th point
- $a_i$ are the variables of our Interpolating Polynomial
$$
\begin{bmatrix}
1 & x_0 & x_0^2 \\
1 & x_1 & x_1^2 \\
1 & x_2 & x_2^2 \\
\end{bmatrix}
\begin{bmatrix} 
a_0 \\ a_1 \\ a_2
\end{bmatrix} =
\begin{bmatrix} 
b_0 \\ b_1 \\ b_2
\end{bmatrix}
$$

So we can use any method to get the $a_i$ variables to get our Interpolation Polynomial as such:

$$
y = a_0x^0+a_1x^1+a_2x^2
$$

This generalizes to any amount of points and any degree of interpolation as such:

$$
y = a_0x^0+a_1x^1+a_2x^2 + \dots+a_nx^n
$$


