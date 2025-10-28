---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 




# Formulae

## Parallel Wires

$$
F = I'B\int_0^l dl = IBl
$$

Where:
- $B$ is the magnetic flux density produced by current $I$
- $l$ is the length of wire

Substituting the [[Biot-Savart Law|Biot-Savart]] definition of the magnetic field, we have the following equation:
$$
F = \frac{l\mu_0I'I}{2\pi R}
$$
Where:
- $\mu_0$ is the permeability of free space
- $l$ is the length of wire
- $I$ is the current of wire 1
- $I'$ is the current of wire 2
- $R$ is the distance between wires


## Wire Loop

$$
B_z = \frac{\mu IR^2}{2(R^2+z^2)^{3/2}}
$$

Where:
- $I$ is the current flowing through the loop
- $R$ is the radius of the loop
- $z$ is the height of the point of measurement
- $\mu$ is the permeability of the environment

When evaluating the center of the loop, we have the following

$$
B_z = \frac{\mu I}{2R}
$$