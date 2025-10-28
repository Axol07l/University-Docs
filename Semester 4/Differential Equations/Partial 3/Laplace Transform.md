---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

The Laplace Transform is a way to transform a function from it's standard domain $t$, into a complex domain $s$, in order to do this we use the following equation


$$
\mathcal{L}\{f(t)\} = \int_0^\infty e^{-st}f(t)\ dt
$$

We denote this new function with a capital letter, in the following form:

$$
\mathcal{L}\{f(t)\} = \int_0^\infty e^{-st}f(t)\ dt = F(s)
$$


> [!NOTE] Two-Sided Laplace Transform
> It should be noted that this transformation is the Single-Sided Laplace Transform, in order to execute the Two-Sided Laplace Transform, we use the following formula:
> $$
> \mathcal{B}\{f(t)\} = \int_{-\infty}^\infty e^{-st}f(t)\ dt
> $$



