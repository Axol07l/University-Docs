---
tags: WIP
---
Division of data in 4 parts,

In order to find the position of the division, we use the following formula for ungrouped data:
$$
Q_i = \frac{i(n+1)}{4}
$$
Where:
- $i$ is the Quartile to find
- $n$ is the number of data points

When using grouped data, use the following to find the median class for the quartile:
$$
CQ_i = \frac{i(n)}{4}
$$

Once the median class is found, use the following formula to get the quartile:
$$
Q_i = L_i + \left(\frac{CQ_i-F_{i-1}}{f_i}\right)A
$$
Where:
- $L$ is the median class, where the value $CQ_i$ lies
- $L_i$ is the inferior limit of the median class
- $CQ_i$ is the value which determines where the median class lies
- $F_{i-1}$ is the cumulative frecuency of the previous class of the median class
- $f_i$ is the absolute frecuency of the median class
- $A$ is the amplitude of each class

