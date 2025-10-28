---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

A [[Function]] that receives a vector as an input, how it behaves depends on the codomain of the function:

Given a function $f(x)$ that takes in values in $\mathbb{R}^n$ and gives results in $\mathbb{R}^m$, if:
- $m>1$, the function gives a vectorial result
- $m = 1$, the function gives a scalar result
- $n > 1$, the function takes vectors as inputs
- $n = 1$, the function takes scalars as inputs


> [!NOTE] Notation
> In order to denote a function that changes the dimensionality of the input, we use the following shape $f:A\subseteq\mathbb{R}^n\rightarrow\mathbb{R}^m$, where $\mathbb{R}^n$ is the domain of the function and $\mathbb{R}^m$ is the range.




