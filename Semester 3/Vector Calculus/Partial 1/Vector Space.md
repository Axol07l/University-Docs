---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: Lecture

# Definition

Mathematical [[Set]] that contains [[Vectors]] depending on its contents for example:
- $\mathbb{R}^2$ is the set that contains all ordered pairs of real numbers, i.e. $(a,b)$
- $\mathbb{R}^3$ is the set that contains all ordered trios of real numbers, i.e. $(a,b,c)$
- In general, $\mathbb{R}^n$ is the set that contains all ordered groups of $n$ size of real numbers, i.e. $(a,b,c, ...,x, y, z)$

In order for a vector to belong in a vector space, it must adhere to the following [[Axioms]],:

> [!Note] Notation
> We will denote the set of vectors of any order to be denoted as $V$ and the set of numbers of order $\mathbb{C}$ as $S$

1. Vectorial Addition: $\forall\ \textbf{a}\in V,\forall\ \textbf{b}\in V, \textbf{a}+\textbf{b} \in V$
2. Commutative Additive Property: $\textbf{a}+\textbf{b} = \textbf{b}+\textbf{a}$
3. Associative Additive Property: $\textbf{a}+(\textbf{b}+\textbf{c})=(\textbf{a}+\textbf{b})+\textbf{c}$
4. Addition Identity Element: $\textbf{a} = (a_1,a_2), \textbf{0} = (0,0), \textbf{a}+\textbf{0} = \textbf{a}$
5. Addition Inverse Element: $\textbf{a}+(-\textbf{a})=0$
6. Scalar Multiplication: $\forall\ \textbf{a}\in V,\forall\ k\in S, k\textbf{a}\in V$
7. Commutative Multiplicative Property: $k\textbf{a}= \textbf{a}k$
8. Associative Multiplicative Property: $\textbf{a}(kl)=(k\textbf{a})l$
9. Multiplication Identity Element: $1\textbf{a} = \textbf{a}$
10. Distributivity I: $k(\textbf{a}+\textbf{b})=k\textbf{a}+k\textbf{b}$
11. Distributivity II: $\textbf{a}(k+l)=k\textbf{a}+l\textbf{a}$