---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Second order [[Differential Equation|Differential Equations]] are equations that have the second derivative of our function, the standard form for any equation of this type can be expressed as such:

$$
y'' +P(t)y' + Q(t)y = S(t)
$$

# Homogeneous Equation 

The equation is homogeneous whenever $S(t)=0$, otherwise, the function is non-homogeneous.

In order to solve a homogenous equation with **CONSTANT** coefficients, we can transform our equation with a change of variable, where $y = e^{tr}$, substituting the changed variable and its derivatives in the equation, we are left with the transformed equation:

$$
e^{rt}(r^2+P(t)r+Q(t)) = 0
$$

Since the exponential can never be $0$, we are left with the following quadratic, this quadratic is known as the characteristic polynomial:

$$
r^2+P(t)r+Q(t) = 0
$$

When we solve for $r$ in the polynomial, we can have the scenarios:

- The quadratic has 2 real solutions
- The quadratic has 1 real solutions
- The quadratic has 2 imaginary solutions

If the quadratic has two real solutions, the solution can be expressed as such:
$$
y = C_1e^{r_1t}+C_2e^{r_2t}
$$

If there is one real solution, the first factor remains the same, but the second factor can be a multiple of $t$, so we have the answer as such:

$$
y = C_1e^{rt}+C_2te^{rt}
$$

If there are two imaginary solutions, we can use Euler's formula for complex exponentials, and after simplifying, we are left with the following expression assuming that our root have the form $R = w\pm vi$:

$$
y = e^{wt}(C_1\sin(vt)+C_2\cos(vt))
$$

# Non-Homogeneous Equation

The equation is not homogeneous whenever $S(t)\neq0$, otherwise, the function is non-homogeneous.

If this differential equation represents a physical system, this term is an external force to the system.

In order to solve these equations, first, we make $S(t)=0$ and solve as previous, this is known as the Complementary Solution, then, we calculate the Particular Solution, there are two cases for these equations:

- Indetermined Coefficients(Where $S(t)$ is a constant, polinomial, exponential, sine or cosine)
- Variation of Parameters(Where $S(t)$ is none of the functions above)


## Indetermined Coefficients 

When we do this method, we propose the following solutions for the function $S(t)$:

| $S(t)$                               | $y_p(t)$                                                                                                                                                              |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Constant $k$                         | Constant $A$                                                                                                                                                          |
| $at+b$                               | $At+B$                                                                                                                                                                |
| $at^2+bt+c$                          | $At^2+Bt+C$                                                                                                                                                           |
| $ae^{\lambda t}$                     | $Ae^{\lambda t}$; if $\lambda$ is a root of the characteristic polynomial or the Determinant of the characteristic polynomial equals 0, instead use $Ate^{\lambda t}$ |
| $a\sin\beta t$ and/or $b\cos\beta t$ | $A\sin\beta t+B\sin\beta t$                                                                                                                                           |

Once we have our proposal, then we find it's first and second derivatives and substitute into our original equation and we solve for the coefficients of the equation, once we have these coefficients, we substitute into the original proposal, this is our Particular Solution to the equation, and our full solution to the differential equation will be the sum of the Complementary Solution and our Particular Solution. 

## Parameter Variation

When we use this method, we don't have constants as our coefficients, but rather functions, this makes every second order differential equation solvable, not just the methods seen above, in order to solve them, we first solve the Complementary Solution, like the methods above and we get two linearly independent equations labeled $y_1$ and $y_2$, afterwards, we can propose the particular solution to the equation to be 

$$
y_p =u_1(t)y_1(t)+u_2(t)y_2(t)
$$

With these equations, we then establish the following system of equations:
$$\displaylines{
u_1'(t)y_1(t)+u_2'(t)y_2(t)=0 \\
u_1'(t)y_1'(t)+u_2'(t)y_2'(t) = S(t)
}
$$

Once we have this form, we solve for $u_1'(t)$ of $u_2'(t)$ and integrate to find it's value, and afterwards, substitute to find our second cons


## Cauchy-Euler Variable Change



Whenever we have an equation with the shape $at^2y'' +bty' + cy = 0$, we can propose the following substitution:

$$\displaylines{
y(t)=t^r \\ 
y'(t) = rt^{r-1} \\
y''(t)=(r^2-r)t^{r-2}
}
$$

Once we substitute, we are left with the following:

$$\displaylines{
at^2(r^2-r)t^{r-2} + bt(rt^{r-1}) + ct^r =0 \\
at^r(r^2-r) + br + c = 0 \\
t^r[a(r^2-r) +br+c] =0\\
t^r[ar^2- ar +br+c] =0 \\
t^r[ar^2 + (b-a)r + c] = 0
}
$$

Since this has to be true for all $t$,the characteristic equation for the original equation will be:
$$
ar^2 + (b-a)r + c = 0
$$

When we solve for $r$ in the polynomial, we can have the scenarios:

- The quadratic has 2 real solutions
- The quadratic has 1 real solutions
- The quadratic has 2 imaginary solutions


If the polynomial has two real solutions, the solution can be expressed as such:
$$
y = C_1t^{r_1}+C_2t^{r_2}
$$

If there is one real solution, the first factor remains the same, but the second factor can be a multiple of $t$, so we have the answer as such:

$$
y = C_1t^{r}+C_2t^{r}\ln t 
$$

If there are two imaginary solutions, we can use Euler's formula for complex exponentials, and after simplifying, we are left with the following expression assuming that our root have the form $R = w\pm vi$:


$$
y = t^{w}(C_1\sin(v\ln t)+C_2\cos(v\ln t))
$$


We can use this method for non homogeneous equations as well, let's say that we have an equation $at^2y'' +bty' + cy = S(t)$

We can make the complementary solution as described above, and we propose the following solution for $S(t)$:
$$
y_p(t) = At^\lambda
$$

Where $\lambda$ is the degree of $S(t)$, if $\lambda$ is a root of the Complementary solution, we use the following instead:
$$
y_p(t) = At^\lambda\ln t
$$

The procedure works in the same way as indetermined coefficients, and it also works for variation of parameters.