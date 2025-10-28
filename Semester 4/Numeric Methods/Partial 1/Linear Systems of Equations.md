---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Cramer's Rule

Imagine that we have the following system of equations:

$$
\displaylines{
a_1x_1+ b_1x_2+c_1x_3 +\dots+\Omega_1x_n = C_1\\
a_2x_1+ b_2x_2+c_2x_3 +\dots+\Omega_2x_n = C_2\\
\vdots \\
a_nx_1+ b_nx_2+c_nx_3 +\dots+\Omega_nx_n = C_n\
}
$$

Where the system has $n$ variables and $n$ equations, we can rewrite this system into the following matrix form:
$$
\begin{vmatrix}
a_1 & b_1 & c_1 & \dots & \Omega_1 \\
a_2 & b_2 & c_2 & \dots & \Omega_2 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
a_n & b_n & c_n & \dots \Omega_n
\end{vmatrix} \times
\begin{vmatrix}
x_1 \\
x_2 \\
\vdots \\
x_n
\end{vmatrix} = 
\begin{vmatrix}
C_1 \\
C_2 \\
\vdots \\
C_n
\end{vmatrix} 
$$

The first matrix is the matrix of the coefficients of each equation, where each column are the coefficients of a single variable in each equation, and all rows are the coefficients of all variables in a single equation, let this matrix $A$, the matrix that is being multiplied to $A$ is the column vector of the variables, let this matrix be $X$, the matrix that this product is equal to is the solution of the equation in that row, let this column vector be equal to $C$.

Cramer's rule states that in order to find the value of the variable $i$, we can do the following equation:

$$
x_i = \frac{\Delta_i}{\Delta}
$$

Where both $\Delta$ are determinants of $A$, where the subscript $i$ represents the column that must be replaces with $C$.

# Gauss-Jordan

Much like Cramer's Rule, we transform the system into a matrix form, and we put both the $A$ matrix and $C$ matrix next to each other, and we have something like so:

$$
\begin{vmatrix}
a_1 & b_1 & c_1 & \dots & \Omega_1 \\
a_2 & b_2 & c_2 & \dots & \Omega_2 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
a_n & b_n & c_n & \dots \Omega_n
\end{vmatrix}
\begin{vmatrix}
C_1 \\
C_2 \\
\vdots \\
C_n
\end{vmatrix} 
$$



We then are able to do the following transformations on the matrices:

1. Multiply a row by a number, this row replaces the row $R_i \times k \rightarrow R_i$ 
2. Add two rows together, this row replaces the row $R_i + R_j \rightarrow R_i$ 
3. Swapping two rows $R_i \longleftrightarrow R_j$

# Gauss-Seidel

In the previous setups, we were able to for matrices to represent the system of equations, with the equations themselves, we can solve for a variable in each of the equations to leave us with the following setup:

$$
x_i = \frac{C_{i}-\sum_{i\neq j}^nx_jA_{ij}}{A_{ii}}
$$
We begin our assumption that all variables are equal to $0$, and we cascade the values of the equation, that is to say, we update them as we go.

# Gauss-Jacobi

In this method, we use the exact same formula and same initial condition as the previous method, but we don't cascade values, rather, we update the values of the variables in a singular block, once all the calculations are done.