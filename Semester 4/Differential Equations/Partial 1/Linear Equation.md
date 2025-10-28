---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

A Linear Equation is a type of Ordinary [[Differential Equation]], where the equation can be expressed in the following form:

$$
y' + P(x)y = Q(x)
$$

In order to solve this equation, we first identify our functions $P(x)$ and $Q(x)$, then, we calculate our integrating factor as such:

$$
I(x) = e^{\int P(x)\ dx}
$$

Once we have our integrating factor, we calculate the differential equation as such:

$$
y = \frac{1}{I(x)}\left[\int I(x)Q(x)\ dx+ C \right]
$$

