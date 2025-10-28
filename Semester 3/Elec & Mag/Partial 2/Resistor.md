---
tags:
  - WIP
---
> [!info]- Metadata   
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Electrical component that uses [[Electric Resistance]] in order to store restrict the flow of [[Electric Current]] within a circuit.


# Formulae

## Series 

In order to find the combined resistiveness of resistors in series, we add their resistances:

$$
R_{eq} = R_1+R_2+R_3+...+R_n
$$

## Parallel

In order to find the combined resistiveness of resistors in parallel, we find the [[Harmonic Mean]] of their resistances:

$$
R_{eq} = \frac{1}{\frac{1}{R_1}+\frac{1}{R_2}+\frac{1}{R_3}+...+\frac{1}{R_n}}
$$

## Voltage Divider

A voltage divider is a simple circuit that divides the voltage given between two or more resistors, we can find the difference of potential after between the resistance as such:

$$
V_i=\frac{R_iV}{R_1+R_2+...+R_N}
$$
Where:
- $V_i$ is the potential after the $i$th resistance
- $R_i$ is the resistance of the $i$th resistance
- $R_1+R_2+...+R_N$ is the sum of all resistances in the circuit


## Current Divider 

A current divider is a simple circuit that divides the current given between two or more resistors, we can find each current as such:

$$
I_i=\frac{R_T}{R_T+R_i}I
$$

Where:
- $I_i$ is the current flowing through the resistor we are analyzing
- $R_T$ is the total resistance of all resistors in parallel without $R_i$
- $R_i$ is the resistance of the resistor we are analyzing
- $I$ is the total current flowing through the common node of the resistors

