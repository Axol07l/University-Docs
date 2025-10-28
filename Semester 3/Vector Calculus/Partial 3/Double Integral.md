---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

A double integral is the process by which we integrate over an area, as such, we can find the volume beneath the area, it has the following notation:

$$
\iint_R f(x,y)\ dxdy
$$

Alternatively it can also be denotes as such:

$$
\iint_R f(x,y)\ dA
$$

Where $R$ stands for region, i.e. the area beneath the function.

We can find this region given the ranges by which the region is defined as such:

$$
R = [a,b]\times[c,d]
$$

The order of integration does not affect the final result.

There integrals have the following properties:
1. $\iint_R f(x.y)+g(x,y) dA = \iint_Rf(x,y) dA + \iint_Rg(x,y) dA$
2. $\iint_Rcf(x,y)dA = c\iint_Rf(x,y)dA$
3. If $f(x,y)\geq g(x,y)$, then $\iint_Rf(x,y)dA\geq\iint_Rg(x,y)dA$ over the same region.
4. 