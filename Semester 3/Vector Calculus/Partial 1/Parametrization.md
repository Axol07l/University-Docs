---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Any curve in the [[Plane]] can be described analytically taking the points $(x,y)$ such that they can be represented by a third parameter $t$ as such:
$$\displaylines{
x=f(t) \\
y=g(t)
}
$$
as such, any curve $C$ can be described by the [[Function Image]] of the [[Trajectory]] of $\mathsf{c}$.

When in higher dimensions, the following pattern holds:
$$
\displaylines{
x=f(t) \\\
y = g(t) \\
z = h(t) \\
w = i(t) \\
... 
}
$$





# Formulae

## Line in Plane

$$\displaylines{
\vec{r}(t) = \vec{b}+t\vec{a} \\
\text{where} \\
\vec{OP_0} = \vec{b} = b_1i+b_2j+b_3k \\
\vec{a} = a_1i+a_2j+a_3k
}
$$

This in essence describes a movement along a direction described by $\vec{a}$, starting at the point described by the vector $\vec{b}$, resulting in arriving at the point described by $\vec{r}$, as such the direction vector must be multiplied $t$ times in order to arrive at the desired ending point.


