---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Gaussian Squaring is a method of [[Numerical Integration]] which works





# 2-Point Gaussian Squaring

We want to integrate the following integral with Gaussian Squaring:
$$
I = \int_a^bf(x)\ dx
$$

The first step in the process is changing the variable of our equation with the following formula:
$$
z = \frac{2x-(a+b)}{b-a}
$$

This formula ensures that our equation has bounds of integration ranging from $-1$ t0 $1$, and are left with the following:
$$
I = \int_{-1}^1F(z)\ dz
$$

We then can make the following equation to find the are of the integral, this works due to overestimations and underestimations roughly canceling out with the variable change, the $\omega$ weights and the correct values of $z$:
$$
A = \omega_1F(z_1)+\omega_2F(z_2)
$$

We must also impose the following restrictions on our function:
$$\displaylines{
f(z) = 1 \\
f(z) = z \\
f(z) = z^2 \\
f(z) = z^3
}
$$

This restrictions makes our equation be able to fit polynomials of degree 3 with perfect accuracy, but not of higher orders, 

We now integrate all the functions, and are left with the following results:

$$\displaylines{
\int_{-1}^1\ dz = 2 \\
\int_{-1}^1z\  dz = 0 \\
\int_{-1}^1z^2\ dz = \frac{2}{3} \\
\int_{-1}^1z^3\ dz = 0 \\
}
$$

With this results, we can propose the following system of 4 equations with 4 unknowns as such:
$$\displaylines{
\omega_1(1) +\omega_2(1) = 2 \\
\omega_1(z_1) +\omega_2(z_2) = 0 \\
\omega_1(z_1^2) +\omega_2(z_2^2) = \frac{2}{3} \\
\omega_1(z_1^3) +\omega_2(z_2^3) = 0
}
$$

From this equations, we can derive the following, with the assumption that $\omega_1=\omega_2=1$, and derive from the second equation that $z_1=-z_2$, substituting into our third equation, we are left with $z_1^2 = \frac{1}{3}$ and as such, we are left with $z_1= 0.57735$ and therefore $z_2 = -0.57735$, with these results, we can substitute into our variable changed equation and left with the following approximation for the Integral using this method, with t:

$$
A = f(0.57735)+f(-0.57735)
$$