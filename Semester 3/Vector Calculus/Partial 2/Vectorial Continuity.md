---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Let $f:A\subset \mathbb{R}^n\rightarrow\mathbb{R}^m$, Let $\vec{x_0}\in A$, $f$ is said to be continuous in $\vec{x}_0$ if and only if:

$$
\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x}) = f(\vec{x}_0)
$$

If $f$ is said to be continuous, then $f$ is continuous at all points $\vec{x}_0$ of $A$.

If $f$ is not continuous on $\vec{x}$, if is said to be discontinuous at $\vec{x}$.


# Properties

Let $f:A\subset \mathbb{R}^n\rightarrow\mathbb{R}^m,g:A\subset \mathbb{R}^n\rightarrow\mathbb{R}^m$,$x_0$ in or boundary of $A$,$\vec{b}\in\mathbb{R}^m$ and $c\in\mathbb{R}$.

1. If $f$ is continuous at $\vec{x}$, then $cf$ is also continuous where $cf(\vec{x}) = c[f(\vec{x})]$.
2. If $f$ and $g$ are both continuous at $\vec{x}$, then so is $f+g$, where its sum is defined as $(f+g)(\vec{x}) = f(\vec{x})+g(\vec{x})$.
3. If $f$ and $g$ are both continuous at $\vec{x}$ and $m=1$, then so is $fg$, where its product is defined as $(fg)(\vec{x})=f(\vec{x})g(\vec{x})$.
4. If $f$ is continuous at $\vec{x}$, $m=1$ and $f (\vec{x}) \neq 0\ \forall\ \vec{x}$ , then $\frac{1}{f}$ is also continuous where $\frac{1}{f}(\vec{x}) = \frac{1}{f(\vec{x})}$.
5. If $f:A\subset \mathbb{R}^n\rightarrow\mathbb{R}^m$ and $f(\vec{x}) = (f_1(\vec{x}),...,f_m(\vec{x}))$, then $f$ is continuous at $\vec{x}$ if and only if all $f_i\ , \ i = 1,...,m$ are continuous at $\vec{x}$.  
