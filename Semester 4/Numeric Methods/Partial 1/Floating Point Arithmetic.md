---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

The way computers process decimal numbers, it is defined by the standard IEEE 754, it is saved in the following format:

![[Pasted image 20250213123055.png]]

The first bit defines whether the number is negative or positive, it is known as the sign bit, afterwards, comes the 11 exponent bits, the exponent is biased with -1023, such that an exponent amount of 1023 will be equal to an exponent of 0, afterwards, come the fractional part, known as the mantissa, it is a sum of fractions, where each bit decreases from MSB to LSB, with each bit being smaller by a factor of $\frac{1}{2}$.


# Properties

The smallest positive normalized number able to be represented in the standard is around $10^{-308}$ while the biggest is around $10^{308}$.

These numbers can overflow once getting too big or too small, rolling over to the contrary side of size of the number and generally causing an error.


# Error

Due to the number not representing values exactly, there can be errors with some numbers we wish to represent, there are the following types of error:

## Absolute Error

In order to find the absolute error, we use the following formula:
$$\require{physics}
e=\abs{P-P^*}
$$

Where:
- $P$ is the actual value of the number
- $P^*$ is the value that we are able to represent

## Relative Error


In order to find the relative error, we use the following formula:
$$\require{physics}
e=\frac{\abs{P-P^*}}{P}\times100\ \%
$$

Where:
- $P$ is the actual value of the number
- $P^*$ is the value that we are able to represent

