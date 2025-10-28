---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

[[Differential Equation|Differential Equations]] of the form $\frac{dy}{dx} = f(x)g(y)$ are known as separable equations, that is to say, we can move the independent and dependent part of the equation to different sides of the equality, leaving us with the following:

$$
\frac{dy}{g(y)} = f(x)dx
$$

So long as $g(y) \neq 0$, this leaves us with the solution for the differential equation being:

$$
\int\frac{dy}{g(y)} = \int f(x)\ dx + C
$$