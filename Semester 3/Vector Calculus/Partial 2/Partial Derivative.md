---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Formal Definition

## Scalar

Let $U\subset \mathbb{R}^n$ be an open set, and suppose that $f:U\subset\mathbb{R}^n\rightarrow\mathbb{R}$, then the partial derivatives with respect to the $n$th variable are scalar functions, which are defined as such:

$$
\frac{\partial}{\partial x_j}=\lim_{h\rightarrow 0} \frac{f(\vec{x}+h\vec{e_j})-f(\vec{x})}{h}
$$

When doing the partial derivative in terms of any variable, the other variables are considered constants and are derived as such.

## General Case

Let $U\subset \mathbb{R}^n$ be an open set, and suppose that $f:U\subset\mathbb{R}^n\rightarrow\mathbb{R}^m$, its said $f$ is differentiable at point $\vec{x}_0\in U$ if the partial derivative at $\vec{x}_0$ and
$$\require{physics}
\lim_{\vec{x}\rightarrow\vec{x}_0}\frac{\abs{\abs{f(\vec{x})-f(\vec{x}_0)-T(\vec{x}-\vec{x}_0)}}}{\abs{\abs{\vec{x}-\vec{x}_0}}} = 0
$$

such that

$$
T = Df(\vec{x})
$$

then the derivative matrix of the function is defined as such:

$$
Df(\vec{x}) = \begin{bmatrix}
\frac{\partial f_1}{\partial x_1} && \cdots && \frac{\partial f_1}{\partial x_n} \\
\vdots && \ddots && \vdots \\
\frac{\partial f_m}{\partial x_1} && \cdots && \frac{\partial f_m}{\partial x_n} \\
\end{bmatrix}
$$

## Implicit Derivative

In some functions, the way they are expressed is not in their explicit form, but rather in their implicit form, in order to derive this, we must derive the function 


## Chain Rule

Let $g:U\subset \mathbb{R}^n\rightarrow\mathbb{R}^m$ and $f:V\subset \mathbb{R}^m\rightarrow\mathbb{R}^p$ such that $g$ maps to the set $U$ in $V$, such that the composition $f\circ g$ is defined as $f\circ g:U\subset \mathbb{R}^n\rightarrow\mathbb{R}^p$. Suppose that $g$ is differentiable at $\vec{x}_0$ and $f$ is differentiable at $\vec{y}_0 = g(\vec{x})$, this implies that $f\circ g$ is differentiable at $\vec{x}_0$ and it has the form $D(f\circ g)(\vec{x}_0) = Df(\vec{y}_0)Dg(\vec{x}_0)$

