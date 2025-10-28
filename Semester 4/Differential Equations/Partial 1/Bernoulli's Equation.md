---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Bernoulli's Equation is a variation of a [[Linear Equation]] with an extra $y^n$ term where the independent term in the linear equation would be, it has the following form:

$$
y'+P(x)y=Q(x)y^n
$$

In order to solve this equation, we first identify our functions $P(x)$ and $Q(x)$, then, we calculate our integrating factor as such:

$$
I(x) = e^{\int[1-n] P(x)\ dx}
$$

Once we have our integrating factor, we calculate the differential equation as such:

$$
y^{1-n}=\frac{1}{I(x)}\left[\int[1-n]Q(x)I(x)\ dx+C  \right]
$$

