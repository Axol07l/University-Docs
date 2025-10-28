---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Electrical component that uses [[Electric Capacitance]] in order to store charge to release it quickly later.




# Arrangements

## Stored Energy

In order to find the amount of energy stored in a capacitor, we add their capacitances:

$$
W = \frac{1}{2}QV
$$

Where:
- $W$ is the total energy stored
- $Q$ is the total charge of the capacitor
- $V$ is the difference in potential between both plates

It also has the following variants:
$$\displaylines{
W = \frac{1}{2}CV^2 \\
W = \frac{Q^2}{2C}
}
$$

## Series

In order to find the combined capacitance of capacitors in series, we find the [[Harmonic Mean]] of their capacitances:

$$
C_{eq} = \frac{1}{\frac{1}{C_1}+\frac{1}{C_2}+\frac{1}{C_3}+...+\frac{1}{C_n}}
$$

## Parallel

In order to find the combined capacitance of capacitors in parallel, we add their capacitances:

$$
C_{eq} = C_1+C_2+C_3+ ...+C_n
$$