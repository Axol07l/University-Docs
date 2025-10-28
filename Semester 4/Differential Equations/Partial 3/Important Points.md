---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Important points are notable points within [[Second Order Differential Equations]], they are:

- [[Ordinary Points]]
- [[Singular Points]]

In order for them to be apparent, the equation must be written in the form:
$$
y''+\frac{b}{a}y'+\frac{c}{a}y=0
$$

Where $a$ is the coefficient of the $y''$ term, this in turn, makes said term have a coefficient of 1, we then evaluate the coefficients of $y'$ and $y$ on the point which we wish to know their properties, if both of the coefficients have analytic answers, it is an **Ordinary Point**, if one or both of the coefficients don't have analytic answers, it is a **Singular Point**, we then multiply the coefficient of $y'$ by $x$, and the coefficient of $y$ by $x^2$ and evaluate again, if both are analytic, then the point is a **Regular Singular Point**, if the result of either or both of the coefficients is once again non-analytic, the point is an **Irregular Singular Point**.
