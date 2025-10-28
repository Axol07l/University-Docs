---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Let $f:A\subset \mathbb{R}^n \rightarrow \mathbb{R}^n$, where $A$ is an [[Open Set]], let $\vec{x}_0$ be a point in $A$ or a [[Boundary Point]] of $A$ and let $N$ be the surrounding of $\vec{b}\in \mathbb{R}^n$. $f$ is said to ends in $N$ when $\vec{x}$ tends toward $\vec{x}_0$ if the surrounding $U$ of $\vec{x}_0$ exists such that $\vec{x}\neq\vec{x}_0$, $\vec{x}\in U$ and $\vec{x}\in A\rightarrow f(\vec{x})\in N$. $f(\vec{x})$ is said to tend to $\vec{b}$ when $\vec{x}$ tends towards $\vec{x}_0$.

$$
\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x}) = \vec{b}
$$

When given any surrounding $N$ of $\vec{b}$, $f$ ends in $N$ when $\vec{x}$ tends towards $\vec{x}_0$. If $f(\vec{x})$ doesn't approach any number, it is said that the limit of $\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x})$ doesn't exist.

# $\epsilon-\delta$ Construction  

Let $f:A\subset \mathbb{R}^n \rightarrow \mathbb{R}^n$, where $A$ is an [[Open Set]], let $\vec{x}_0$ be a point in $A$ or a [[Boundary Point]] of $A$,$\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x}) = \vec{b}$ if and only if for all $\epsilon > 0$, there exists a $\delta > 0$ for all $\vec{x}$ in $A$ such that $0<\abs{\abs{\vec{x}-\vec{x}_0}}<\delta$, then $\abs{\abs{f(\vec{x})-\vec{b}}}<\epsilon$.



# Properties

Let $f:A\subset \mathbb{R}^n\rightarrow\mathbb{R}^m,g:A\subset \mathbb{R}^n\rightarrow\mathbb{R}^m$,$x_0$ in or boundary of $A$,$\vec{b}\in\mathbb{R}^m$ and $c\in\mathbb{R}$


> [!NOTE] Domain Differences
> This properties may only apply when the functions we are using have the same domain and codomain


1. If $\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x}) = \vec{b}$ then $\lim_{\vec{x}\rightarrow\vec{x}_0} cf(\vec{x}) = c\vec{b}$ where $cf:A\subset \mathbb{R}^n\rightarrow\mathbb{R}^m$
2. If $\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x}) = \vec{b}_1$ and $\lim_{\vec{x}\rightarrow\vec{x}_0} g(\vec{x}) = \vec{b}_2$ then $\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x}) + g(\vec{x})  = \vec{b}_1+\vec{b}_2$ 
3. If $\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x}) = b_1$ and $\lim_{\vec{x}\rightarrow\vec{x}_0} g(\vec{x}) = b_2$ then $\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x})\times g(\vec{x})  = b_1\times b_2$ where $f,g:A\subset \mathbb{R}^n\rightarrow\mathbb{R}$
4. If $\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x}) = b\neq 0$ and $f(\vec{x}) \neq 0\ \forall\ x\in A$, then $\lim_{\vec{x}\rightarrow\vec{x}_0} \frac{1}{f(\vec{x})} = \frac{1}{b}$ where where $f:A\subset \mathbb{R}^n\rightarrow\mathbb{R}$
5. If $f(\vec{x}) = (f_1(\vec{x}),...,f_m(\vec{x}))$, where $f_i:A\rightarrow\mathbb{R}$, with $i = 1,...,m$, then $\lim_{\vec{x}\rightarrow\vec{x}_0} f(\vec{x})=\vec{b} = (b_1,...,b_m)\iff\lim_{\vec{x}\rightarrow\vec{x}_0}f_i(\vec{x})=b_i$

