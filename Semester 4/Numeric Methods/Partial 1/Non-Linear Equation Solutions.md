---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 


# 1 Variable

## Fixed Point Method

Let a general function be of form $f(x) = 0$, from which we wish to find a real solution, first, we must transform the function such that we are left with the form $x = g(x)$. Once we have made the transformation, we guess a value for a solution, let this value be $x_0$, we plug in $x_0$ into our modified equation, such that $x_1 = g(x_0)$, we repeat this process until $x_{n+1} \approx x_n$ to a precision of our liking. 

### Example

$$\displaylines{
\cos x-3x = 0 \\
x = \frac{\cos x}{3} \\
x_0 = 0 \\
x_1 =\frac{\cos 0}{3} = \frac{1}{3} \\
x_2 = \frac{\cos \frac{1}{3}}{3} = 0.314 985 \\
x_3 = \frac{\cos 0.314985}{3} = 0.316 933 \\
x_4 = \frac{\cos  0.316 933}{3} = 0.316 731 \\
x_5 = \frac{\cos  0.316 731}{3} = 0.316 752 \\
x_6 = \frac{\cos  0.316 752}{3} = 0.316 750 \\
\cos x_6-3x_6 = 0.000 002 \approx 0
}
$$
### Table


| $i$ | $x_i$ | $g(x)$ | $f(x)$ |
| --- | ----- | ------ | ------ |
|     |       |        |        |

### Convergence Criterion for $g'(x)$

In order to see if the function that we get in form $x = g(x)$ converges, we can use the following criterion:

$$\require{physics}
\abs{g'(x_0)}< 1
$$

If the previous inequality doesn't hold, doing the top procedure doesn't converge to a solution. 

## Newton-Raphson

In order to approximate the root of a function using this method, we use the following equation:

$$
x_{i+1}=x_i-\frac{f(x_i)}{f'(x_i)}
$$
### Downsides of Newton-Raphson

Sometimes, thnuje Newton-Raphson method fails and the roots oscillates between values, this may happen because the function does not have a real solution , the solution is an [[Inflection Point]] or the initial guess is far from a real root.

### Table

| $i$ | $x_i$ | $\abs{x_i-x_{i-1}}$ | $f(x_i)$ |
| --- | ----- | ------------------- | -------- |
|     |       |                     |          |

## Secant Method

This method is based on approximating the derivative of the function $f(x)$ in the Newton-Raphson method, the derivative can be approximated using the following expression:

$$
f'(x) = \frac{f(x_i)-f(x_{i-1})}{x_i-x_{i-1}}
$$

Substituting the following expression into the Newton-Raphson equation, we get the following equation"

$$
x_{i+1} = x_i - \frac{(x_i-x_{i-1})f(x_i)}{f(x_i)-f(x_{i-1})}
$$

As can be observed in the formula, it is required to have two initial values for $x$, those being $x_0$ and $x_1$.

### Table

| $i$ | $x_i$ | $\abs{x_i-x_{i-1}}$ | $f(x_i)$ |
| --- | ----- | ------------------- | -------- |
|     |       |                     |          |

## False Position Method

The false position method has a formula as such:
$$
x_M = \frac{x_Lf(x_R)-x_Rf(x_L)}{x_R-x_L}
$$

However, both $f(x_R)$ and $f(x_L)$ have opposite sign, such that $f(x_L)f(x_R)<0$.

In this method, we have two values either side of the true root, and by doing the algorithm, we quickly squeeze these values towards the true root, with their midpoint being our approximation and the value that updates out left values, such that the previous expression holds


### Table 

| $i$ | $x_L$ | $x_R$ | $x_M$ | $\abs{x_{M_i}-x_{M_{i-1}}}$ | $f(x_M)$ |
| --- | ----- | ----- | ----- | --------------------------- | -------- |
|     |       |       |       |                             |          |

## Bisection Method

The bisection formula has a formula as such:

$$
x_M = \frac{x_L+x_D}{2}
$$

Much like the False Position Method, the bisection method slowly squeezes into a root from both sides, but instead of quickly converging, this method slowly divides the area where the root could be in half, at also has the same conditions for the initial conditions where $f(x_L)f(x_R)<0$, and if a solution exists, the algorithm will always converge on a solution, albeit needing a large amount of iterations for a decent amount of precision.

### Precision

We can determine that the precision of a certain approximation will always be bounded as such:

$$
\frac{\abs{R_0-L_0}}{2^n}\geq\epsilon
$$

Where $n$ is the number of iterations and $\epsilon$ is our criterion of precision.

We can do the following manipulations to get the number of iterations until we get the desired level of precision

$$
\displaylines{
\abs{R_0-L_0}\geq\epsilon2^n \\
\frac{\abs{R_0-L_0}}{\epsilon} \geq 2^n \\
\log_2\frac{\abs{R_0-L_0}}{\epsilon} \geq n

}
$$
### Table

| $i$ | $x_L$ | $x_R$ | $x_M$ | $\abs{x_{M_i}-x_{M_{i-1}}}$ | $f(x_M)$ |
| --- | ----- | ----- | ----- | --------------------------- | -------- |
|     |       |       |       |                             |          |

