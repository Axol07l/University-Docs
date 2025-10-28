---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 




# First Order Equations with Initial Values


This method works to obtain functions that satisfy the following equation:

$$
\frac{dy}{dx}=f(x,y)
$$

Then, our solution for this equation can be represented with the following form:

$$
f(x,y,C) = 0
$$

In order for our method to work we most have an initial condition, these come in the forms:

$$\displaylines{
y(x_0) = y_0 \\
(x_0,y_0)
}
$$

Whenever we use this method, it is because we can't find an analytical solution to the problem, this happens for most differential equations, and our method spits out a numeric solution for the value we wish to evaluate the function that results from the equation, the structure for the problem is as such:

$$
\displaylines{
\frac{dy}{dx} = f(x,y) \\
y(x_0)=y_0 \\
y(x_f)=?
}
$$

## Euler's Method

Euler's Method divides the interval $[x_0, x_f]$ in $n$ equal spaces, this gives us a set of $n+1$ points spaced with the following equation:

$$
h=\frac{x_f-x_0}{n}
$$

We then make stablish the slope that exists between the point $(x_0,y_0)$ and $(x_1,y_1)$:

We then solve for the point $y_1$ and we have the following equation:

$$
y_1 = y_0+hf(x_0,y_0)
$$

This process extends for all the chain, so the general expression is as such:

$$
y_{i+1}=y_i+hf(x_i,y_i)
$$

We keep imputing out values into this expression, until we traverse the whole interval we split, with the final iteration being our value of the function that satisfies the equation, evaluated at our desired point.

### Modified Euler's Method

This method slightly tweaks the equation of Euler's Method, giving us a more precise by taking averages, this in turn, washes aways the imprecisions and gives us a more accurate result, the procedure is as follows:

1. Do the standard Euler's Method for the first iteration, , that is to say, do the following:$y_1 = y_0+hf(x_0,y_0)$, well call this value $\bar{y_1}$
2. We then correct the error of $\bar{y_1}$ by finding the discrete derivative of the ODE we are solving, we do this by finding the [[Arithmetic Mean]] of the function evaluated at the first step, and the function evaluated at the beginning as such:$di = \frac{1}{2}(f(x_0,y_0)+f(x_1,\bar{y_1}))$
3. We find our improved approximation and the value we use for future steps as such:$y_1 = y_0+hdi$


As such, our general formulas will be this:
$$\displaylines{
\bar{y_{i+1}} = y_i+hf(x_i,y_i) \\
di = \frac{1}{2}(f(x_i,y_i)+f(x_{i+1},\bar{y_{1+1}})) \\
y_{i+1}=y_i+hdi
}
$$