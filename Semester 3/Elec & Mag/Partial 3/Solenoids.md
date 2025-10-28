---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Coils are loops of wire, stacked on top of each other, the separation between loops is small compared to the radius of the coil, these electronic components are used to create magnetic fields.



# Formulae

## Linear Charge Density

In order to find the charge density within the solenoid, we use the following equation
$$
k = \frac{nI}{l}
$$

Where:
- $k$ is the Linear Charge Density
- $n$ is the number of turns in the solenoid
- $I$ is the current flowing through the solenoid
- $l$ is the length of the solenoid



This can be solved in order to find the current flowing through the solenoid:
$$
I = \frac{kl}{n} 
$$


## Magnetic Field Density

In order to find the magnetic field density within the center of the solenoid, we use the following equation:

$$
B = \frac{\mu nI}{\sqrt{4R^2+l^2}}
$$

Where:
- $B$ is the Magnetic Field Density
- $n$ is the number of turns in the solenoid
- $I$ is the current flowing through the solenoid
- $l$ is the length of the solenoid
- $R$ is the radius of the solenoid

If $l>>R(l\geq R\times 10)$, we can asume the following:

$$
B = \frac{\mu nI}{l} = \mu k
$$

By changing the limits of integration, we find the magnetic field at the edge of the solenoid, given by the following equation:

$$
B = \frac{\mu nI}{2\sqrt{R^2+l^2}}
$$

Using the same approximation as above, we can asume the following:

$$
B =  \frac{\mu nI}{2l} = \frac{1}{2}\mu k
$$

## Torque

The [[Torque]] applied to a solenoid in a uniform magnetic field can be expressed using the following equation:

$$
T = nIAB\sin\theta
$$

Where:
- $T$ is the Torque
- $n$ is the number of turns in the solenoid
- $I$ is the current flowing through the solenoid
- $A$ is the transversal area of the solenoid
- $B$ is the magnitude of the magnetic field
- $\theta$ is the angle between the magnetic field and the transversal areas of the solenoid

