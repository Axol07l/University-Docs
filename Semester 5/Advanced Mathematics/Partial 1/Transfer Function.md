---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

The Transfer Function is the function which shows us the relationship between both the input and output of a [[System]], the function is able to be obtained by finding the relation in the following form, where $H(s)$ is the transfer function, $X(s)$ is the input function and $Y(s)$ is the output function, all of these functions act within frequency space, that means, that the [[Laplace Transform]] has been applied on both output and input:

$$
H(s) = \frac{Y(s)}{X(s)}
$$

This function is also represented by the final block in a [[Block Diagrams|Block Diagram]], where the final, simplified diagram leaves us with the transfer function of the [[Systems|System]].