---
tags: WIP
---
# Ungrouped Data:


## Arithmetic Mean

$$
\overline{x} = \frac{\sum_{x_i = 1}^n x_i}{n}
$$


## Arithmetic Median

$$
\overline{x} = \frac{\sum_{x_i = 1}^n x_i}{n}
$$

## Arithmetic Mode

$$
\overline{x} = \frac{\sum_{x_i = 1}^n x_i}{n}
$$








# Grouped Data:

Variables:
- $f$: Absolute Frecuency
- $F$: Acumulated Frecuency
- $n$: Number of data points (If population, use $n$, if sample, use $n-1$.)
- $i$: The index of a given class
- $L_i$: The lower limit of a class
- $L_s$: The upper limit of a class
- $MC$: Middle of a class, obtined by $(L_i+L_s)/2$
- $A$: The size of each class
- $I$: Index of a given Cuantile, must be an integer between 0 and $Cu$ inclusive.
- $Cu$: Number of divisions in the Cuantile
- $c$: Number of intervals in a dataset
- $R$: The difference between the higest and lowest values in a set
- $P$: The probability of an event

## Arithmetic Mean
$$
\overline{x} = \frac{\sum(M.C.)(F. Abs)}{n}
$$


## Arithmetic Median
$$
Med = L_i + \left(\frac{\frac{n}{2}-F_{i-1}}{f_i}\right)A
$$


## Arithmetic Mode
$$
Mode = L_i + \left(\frac{f_i - f_{i-1}}{(f_i - f_{i-1})(f_i - f_{i+1})}\right)A
$$

## Variance
$$
\sigma^2 = \frac{\sum_{i=1}^N(\bar{x}_i-MC)^2}{n}
$$


## Standard deviation
$$
\sigma = \sqrt\frac{\sum_{i=1}^N(\bar{x}_i-MC)^2}{n}
$$


## Cuantile Class
$$
CC_i = \frac{I(n)}{Cu}
$$


## Cuantile
$$
C_i = L_i + \left(\frac{CC_i-F_{i-1}}{f_i}\right)A
$$


## Sturges Rule(Amount of Classes)
$$
c = 1 + \frac{10}{3}\log n
$$


## Range
$$
R = n_{max}-n_{min}
$$



## Amplitude
$$
||A|| = \frac{R}{c}
$$



# Probability



## Probability of a SImple Event
$$
P(E) = \frac{n(E)}{n}
$$


## Conditional Probability:
$$
P(A|B) = \frac{P(A\cap B)}{P(B)}
$$


## Bayes Theorem(Probability that event A is true given that event B is true)
$$
P(A|B) = \frac{P(B|A)*(P(A))}{P(B)}
$$


## Probability of an Intesection (Multiplication Rules)

### Independent Events
$$
P(A\cap B) = P(A) * P(B)
$$

### Dependent Events
$$
P(A\cap B) = P(A) * P(B|A)
$$

### Mutually Exclusive
$$
P(A\cap B) = 0
$$



## Probability of a Union (Addition Rules)

### SImple Case 
$$
P(A\cup B) = P(A) + P(B) -P(A\cap B)
$$

### Mutually Exclusive
$$
P(A\cup B) = P(A) + P(B) 
$$




