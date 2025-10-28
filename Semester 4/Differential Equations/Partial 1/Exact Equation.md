---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

A [[Homogenous Equation|Homogeneous Equation]] is exact when there exists a function $F(x,y)$ such that:

$$
M(x,y)\ dx + N(x,y)\ dy = dF = \frac{\partial F}{\partial x}\ dx + \frac{\partial F}{\partial y}\ dy
$$

That is to say $F(x,y)$ is a constant, the previous expression implies that $M(x,y) = \frac{\partial F}{\partial x}$ and that $N(x,y) = \frac{\partial F}{\partial y}$. This also implies that the previous only holds if $\frac{dM}{dy} = \frac{dN}{dx}$.


If we know that the function is exact, the following must hold true:

$$
\frac{\partial F}{\partial x} = M,  \frac{\partial F}{\partial y} = N,
$$

We can do some rearranging to get the following:

$$
\partial F = M\ dx
$$

Integrating, we get the value of the function, but the constant will be in terms of $y$, due to the integration was of the partial function and not of the full:

$$
F = \int M\ dx + g(y)
$$

If we then do a partial differentiation in terms of $y$, we get the following:

$$
\frac{\partial F}{\partial y} = \frac{\partial F}{\partial y}\int M\ dx + g'(y)
$$

Since we already know what the partial of the function in terms of $y$, we substitute:

$$
N = \frac{\partial F}{\partial y}\int M\ dx + g'(y)
$$

Solving for our constant function, we get the following:

$$
g'(y) = N - \frac{\partial F}{\partial y}\int M\ dx
$$

We then can integrate in order to get the value of our constant function:

$$
g = \int\left(N - \frac{\partial F}{\partial y}\int M\ dx\right) dy
$$

We can then substitute into out original value for the function and let it be equal to a constant, and we're done:

$$
F = \int M\ dx + \int\left(N - \frac{\partial F}{\partial y}\int M\ dx\right) dy = C
$$

