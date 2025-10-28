---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 




# Method

We want to approximate value of $I$ in the following equation:

$$
I = \int_a^b f(x)\ dx
$$

1. We first subdivide the interval between $a$ and $b$ into equal pieces with the following equations, depending on whether the interval is open or closed:

	- Closed Interval $[a,b]$:$$x_i = a+i\left(\frac{b-a}{n}\right),i = (0,1,2,3,\dots,n)$$
	- Open Interval $(a,b)$: $$x_i =a +(i+1)\left(\frac{b-a}{n+2}\right),i = (0,1,2,3,\dots,n) $$
2. We then evaluate the function at the point and add them together multiplied by a weight, leaving us with the approximation for the integral:$$I\approx\sum_{i=0}^nw_if(x_i)$$

We don't know the values of $w$, but there are some exceptions with closed formulas:

## Trapezoidal Rule

The trapezoidal rule is the case whenever we let $n=1$, and as such, we only have the values of $i=(0,1)$, applying our formulas, we are left with the following values of $x$:

$$\displaylines{
x_0 = a+0\left(\frac{b-a}{1}\right) = a \\
x_1 = a+1\left(\frac{b-a}{1}\right) = a +b - a = b 
}
$$

And we are left with the following approximation of the Integral:
$$
I \approx \frac{(b-a)}{2}(f(x_0)+f(x_1))
$$

This is the formula for a trapezoid, hence the name, with a base the size of our interval, and heights at the points $f(x_0)$ and $f(x_1)$.

## Compound Trapezoidal Rule

The compound trapezoidal rule is the method that we use whenever we chain uses of the trapezoidal rule, in this way, we can gain precisión, not by increasing the curvature of our guess, but by subdividing our range, and imitating curvature with smaller straight line segments, similar to a [[Derivatives|Derivative]], the formula we use in order to utilize this method is, with the assumption that $n$ is the number of subdivisions, $x_i = x_{i-1}+h$, $x_0 = a$ and $x_n = b$:

$$
I \approx \frac{(b-a)}{2n}\left[f(a)+2\sum_{i=1}^{n-1}f(x_i)+f(b)\right]
$$
### Example

Integrate the functions:
1. $$I =\frac{1}{\sqrt{2\pi}} \int_{-1}^1e^{\frac{-x^2}{2}}\ dx, n=8$$

$$\displaylines{
f(x) = e^{\frac{-x^2}{2}} \\
h = \frac{1-(-1)}{8} = \frac{1}{4}
}
$$

$$\displaylines{
I =\frac{1}{8\sqrt{2\pi}}(f(-1)+2[f(-0.75)+f(-0.5)+f(-0.25)+f(0)+f(0.25)+f(0.5)+f(0.75)]+f(1)) \\
I =\frac{1}{8\sqrt{2\pi}}(0.606 530+2[6.213 139]+0.606 530) \\
I =\frac{1}{8\sqrt{2\pi}}(0.606 530+2[6.213 139]+0.606 530) \\
I =\frac{13.639 338}{8\sqrt{2\pi}} \\
I = 0.680 163
}
$$

2. $$\int_1^3\frac{1}{x}\ dx, n=3$$

$$\displaylines{
f(x) = \frac{1}{x} \\
h = \frac{3-1}{3} = \frac{2}{3}
}
$$

$$\displaylines{
I =\frac{2}{6}(f(1)+2[f(1.\bar6)+f(2.\bar3)]+f(3)) \\
I =\frac{2}{6}(1+2[0.6+0.428 571]+0.333333) \\
I =\frac{2}{6}(1+2[1.028 571]+0.333333) \\
I =\frac{6.780 95}{6} \\
I = 1.130 158
}
$$

3. $$I=\int_0^5e^{-x}\ dx, n=5$$

$$\displaylines{
f(x) = e^{-x} \\
h = \frac{5-0}{5} = 1
}
$$

$$\displaylines{
I =\frac{1}{2}(f(0)+2[f(1)+f(2)+f(3)+f(4)]+f(5)) \\
I =\frac{1}{2}(1+2[0.367 879+0.135 335+0.049 787+0.018 315]+ 0.006 737) \\
I =\frac{1}{2}(1+2[0.571 316]+0.006 737) \\
I =\frac{2.149 369}{2} \\
I = 1.074 684 
}
$$


## Simpsons Rule

Simpson's rule is the case whenever we let $n\geq2$, and as such, we only have the values of $i=(0,1,2)$, applying our formulas, we are left with the following values of $x$:

$$\displaylines{
x_0 = a+0\left(\frac{b-a}{2}\right) = a \\
x_1 = a+1\left(\frac{b-a}{2}\right) = \frac{a+b}{2} \\
x_2 = a+2\left(\frac{b-a}{2}\right) = a +b - a = b  \\
}
$$

With these values for $x$, our closed approximation is:

$$
\frac{b-a}{6}(f(x_0)+4f(x_1)+f(x_2))
$$



# Summary

In the case that we don't do repeated method, these are the methods for the number of subdivisions, where $x_i = x_{i-1}+h$ and $x_0 = a$:

| $N$ | $h$             | Formula                                                      | Name                  |
| --- | --------------- | ------------------------------------------------------------ | --------------------- |
| 1   | $\frac{b-a}{1}$ | $\frac{(b-a)}{2}(f(x_0)+f(x_1))$                             | Trapezoidal Rule      |
| 2   | $\frac{b-a}{2}$ | $\frac{b-a}{6}(f(x_0)+4f(x_1)+f(x_2))$                       | Simpson's $1/3$ Rule  |
| 3   | $\frac{b-a}{3}$ | $\frac{b-a}{8}(f(x_0)+3f(x_1)+3f(x_2)+f(x_3))$               | Simpson's $3/8$ Rule  |
| 4   | $\frac{b-a}{4}$ | $\frac{b-a}{90}(7f(x_0)+32f(x_1)+12f(x_2)+32f(x_3)+7f(x_4))$ | Simpson's $2/45$ Rule |

# Examples

For all examples, the function that will be integrated will be the following:

$$\displaylines{
I = \int_0^2e^{2x}\sin3x\ dx \\
f(x) = e^{2x}\sin3x
}
$$ 
## Analytical Integration

$$
\int_0^2e^{2x}\sin3x\ dx
$$


| Sign | D           | U                  |
| ---- | ----------- | ------------------ |
| +    | $\sin3x$    | $e^{2x}$           |
| -    | $3\cos 3x$  | $\frac{e^{2x}}{2}$ |
| +    | $-9\sin 3x$ | $\frac{e^{2x}}{4}$ |

$$\displaylines{
\int_0^2e^{2x}\sin3x\ dx = \frac{1}{2}e^{2x}\sin3x-\frac{3}{4}e^{2x}\cos3x-\frac{9}{4}\int_0^2 e^{2x}\sin3x \ dx\\
\frac{13}{4}\int_0^2e^{2x}\sin3x\ dx =\frac{1}{2}e^{2x}\sin3x-\frac{3}{4}e^{2x}\cos3x \\
\int_0^2e^{2x}\sin3x\ dx = \frac{4}{13}\left[\frac{1}{2}e^{2x}\sin3x-\frac{3}{4}e^{2x}\cos3x\right]_0^2 \\
\frac{1}{13}\left[2e^{2x}\sin3x-3e^{2x}\cos3x\right]_0^2 \\
\frac{1}{13}[−187.781 702-(-3)] \\
\frac{−184.781 702}{13} \\
\int_0^2e^{2x}\sin3x\ dx = −14.213 977
}
$$


## Trapezoidal Rule

$$\displaylines{
I = \frac{2-0}{2}(f(x_0)+f(x_1)) \\
I = (f(0)+f(2)) \\
I = (0+(−15.255569)) \\
I = −15.255569 
}
$$

## Simpson's $1/3$ Rule

$$\displaylines{
h = \frac{2-0}{2} = 1 \\
I = \frac{2-0}{6}(f(x_0)+4f(x_1)+f(x_2)) \\
I = \frac{1}{3}(f(0)+4f(1)+f(2)) \\
I = \frac{1}{3}(−11.084594) \\
I = −3.694864
}
$$


## Simpson's $3/8$ Rule

$$\displaylines{
h = \frac{2-0}{3} = \frac{2}{3} \\
I = \frac{2-0}{8}(f(x_0)+3f(x_1)+3f(x_2)+f(x_3)) \\
I = \frac{1}{4}(f(0)+3f\left(\frac{2}{3}\right)+3f\left(\frac{4}{3}\right)+f(2)) \\
I = \frac{1}{4}(−37.582 365) \\
I = −9.395 591
}
$$

## Simpson's $2/45$ Rule

$$\displaylines{
h = \frac{2-0}{4} = \frac{1}{2} = 0.5 \\
I = \frac{2-0}{90}(7f(x_0)+32f(x_1)+12f(x_2)+32f(x_3)+7f(x_4)) \\
I = \frac{1}{45}(7f(0)+32f(0.5)+12f(1)+32f(1.5)+7f(2)) \\
I = \frac{1}{45}(−635.803 894) \\
I = −14.128 975
}
$$

