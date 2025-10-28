---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Regression is the process of estimating and finding the [[Correlation]] between a dependent and independent variable

## Linear Regression

Linear regression is the process of fitting points of data to a linear equation of the form:

$$
y = ax+b
$$

Whenever $a$ is positive, the relation between variables is called positive, if $a$ is negative, the relation between variables is called negative.

Depending of how tight the data is to the approximation, we can say how correct out approximation is, it can be found as such:
![[Pearson Correlation Coefficient#Equation]]

In order to find our approximation, we use the following equations:

![[Regression Equation#Equations]]


## Non-Linear Regression

In order to make a regression of a set of data that has a non-linear, we need to determine which type of function resembles the data, the basic method is to apply a transformation which turns the data from a non linear form to a linear form, do a linear regression on the transformed data, and then undo the transformation to get a regression model for the original data.

### Exponential

In the case that the data resembles an exponential function, we are able to the the logarithm of the data and keep the same x-axis, rescaling the function such that the relation becomes a linear one as such:

$$\displaylines{
y=be^{mx} \\
\ln y = \ln be^{mx}  \\
\ln y=\ln b+\ln e^{mx}  \\
\ln y = \ln b +mx \\
y'=b_1x+b_0'
}
$$

We can find the values of $b_1$ and $b_0$ using the method of linear regression to get the model for the full equation to be:
$$
y=e^{b_0}e^{b_1x}
$$

### Power

In the case that we have a power function in the shape:
$$
y=\alpha x^\beta
$$

We can linearize the function by scaling the x-axis and the y-axis as such:

$$
y'=\log y,x'=\log x
$$

Leading to the following linear expression of our data:

$$
y' = \log\alpha+\beta x'
$$


### Logarithmic 

In the case that we have a logarithmic function in the shape:
$$
y=\alpha+\beta\log x
$$

We can linearize the function by scaling the x-axis as such:
$$
x'=\log x
$$

Leading to the following linear expression of our data:
$$
y=\alpha+\beta x
$$

### Inverse

In the case that we have reciprocal function in the shape:

$$
y=\alpha+\beta\frac{1}{x}
$$

We can linearize the function by scaling the x-axis as such:
$$
x'=\frac{1}{x}
$$

Leading to the following linear expression of our data:

$$
y=\alpha+\beta x'
$$



