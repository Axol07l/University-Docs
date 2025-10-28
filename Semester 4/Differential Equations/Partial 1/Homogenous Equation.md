---
tags:
  - WIP
---

> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 


A Homogenous Equation is a type of [[Differential Equation]] in which the following holds:

$$\displaylines{
f(\lambda x,\lambda y) = \lambda^nf(x,y) \\
\text{Where }f(x,y) = y' = \frac{dy}{dx}
}
$$

The degree of the homogenous equation is the value of $n$, and determines the "scaling factor" that is $\lambda$.

Another representation of homogeneous equations is the following:

$$
M(x,y)\ dx + N(x,y)\ dy = 0
$$

The equation is only homogenous if both $M$ and $N$ are of the same degree

## Solution Methods

### Variable Substitution

The previous equation will be homogenous if and only if $M(x,y)$ and $N(x,y)$ are of the same degree.

In order to solve the equation, we propose a u-substitution as follows:

$$
u = \frac{y}{x}\ \text{or}\ u=\frac{x}{y}
$$
This transforms the homogenous equation into separable equations of the forms:

$$ \displaylines{
\frac{du}{dx} = f(x)g(u) \\
\frac{dy}{du} = f(u)g(y) \\
}
$$

## Integrating Factor

In some cases, we can turn a homogenous equation into an [[Exact Equation]] by multiplying the equation by an integrating factor, in order to find said factor, we use the following forms:

$$
\mu(x) = e^{\int\frac{\frac{dM}{dy}-\frac{dN}{dx}}{N}\ dx}
$$

$$
\mu(y) = e^{\int\frac{\frac{dN}{dx}-\frac{dM}{dy}}{M}\ dy}
$$

If the following forms have an equation that solely depends on its variable, an integrating factor exists, and multiplying both $M(x,y)$ and $N(x,y)$ by it will turn the equation into an Exact Equation, and can be solved as such.