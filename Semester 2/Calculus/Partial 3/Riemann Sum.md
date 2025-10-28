---
tags:
  - WIP
---
--- 

Creation date: Thursday 30th May 2024 07:14:21 
Modification date: Thursday 30th May 2024 12:44:48 

---

# Definition

Approximation of the area beneath a curve using rectangles.


# Equations

## Riemann Sum Formula
In order to approximate the area beneath the curve using a Riemann Sum, we use the following formula:
$$
A = \sum_{i = 1}^n \frac{b-a}{n}*f(x_i)
$$
Where:
- $b$ is the left limit of the area
- $a$ is the right limit of the area
- $n$ is the number of rectangles in the approximation i.e. the width of each rectangle
- $f(x_i)$ is the function evaluated at each border of the rectangle i.e. the height of each rectangle



## Interval Formula

In order to find the $x$ position of every border, we use the following formula:
$$
x_i = a +\left(\frac{b-a}{n}\right)(i-k)
$$

Where:
- $b$ is the left limit of the area
- $a$ is the right limit of the area
- $n$ is the number of rectangles in the approximation i.e. the width of each rectangle
- $i$ is the index of the rectangle
- $k$ is the modulator from left-sum and right-sum(1 for left-sum, 0 for right-sum)



# Example

Integrate $f(x) = x^2+2$ from $[1,4]$ from the right.

First, we formulate the base of each of the rectangles:
$$
\Delta x = \frac{3}{n}
$$

Then, we formulate what the height will be:
$$
h = f(x_i) = \left(1+\frac{3i}{n}\right)^2+2
$$

Expanding the square, we get the following:
$$
h = 1 + \frac{6i}{n}+\frac{9i^2}{n^2}+2
$$

Re ordering, we get the following:
$$
h = \frac{9i^2}{n^2}+\frac{6i}{n}+3
$$

Finally, we substitute into the formula for Riemann Sum:
$$
A = \sum_{i = 1}^n \left(\frac{9i^2}{n^2}+\frac{6i}{n}+3\right)\frac{3}{n}
$$

We distribute the fraction:
$$
A = \sum_{i = 1}^n\frac{27i^2}{n^3}+\frac{18i}{n^2}+\frac{9}{n}
$$

Then we distribute the sum and take out the constants:
$$
A = \frac{27}{n^3}\sum_{i = 1}^n i^2+ \frac{18}{n^2}\sum_{i = 1}^n i+ \sum_{i = 1}^n\frac{9}{n}
$$

Then, we use the formulas for the sum of squares and integers:
$$
A = \frac{27}{n^3}\left(\frac{2n^3+3n^2+n}{6}\right)+ \frac{18}{n^2}\left(\frac{n^2+n}{2}\right)+ \frac{9}{n}n
$$

We distribute the fractions:
$$
A = \frac{54n^3}{6n^3} + \frac{81n^2}{6n^3} + \frac{27n}{6n^3} + \frac{18n^2}{2n^2} + \frac{18n}{2n^2} + \frac{9n}{n}
$$

We simplify the fractions:
$$
A = 9 + \frac{27}{2n} + \frac{9}{2n^2} + 9 + \frac{9}{n} + 9
$$

We have the approximation of the area, in order for this to be a true equality, we must take the limit as the number of divisions grows ever larger, that is to say, $n$ goes to infinity:
$$
A = \lim_{n \rightarrow \infty}9 + \frac{27}{2n} + \frac{9}{2n^2} + 9 + \frac{9}{n} + 9
$$

We evaluate the limit and the fractions go to 0, leaving us with the following:
$$
A = 27
$$



