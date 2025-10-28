---
tags:
  - WIP
---
\> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

An electronic component that leverages the property of [[Inductance]] in order to store energy within itself in the form of a magnetic field, much like a [[Capacitor]] for the electric field.

[[Solenoids]] and loops are inductors. 


# Formulae

## Flux Linkage

$$
\Lambda = \Psi_mn
$$

Where:
- $\Lambda$ is the flux linkage
- $\Psi_m$ is the magnetic flux
- $n$ is the number of turn in the coil

## Inductance of Simple Geometries

### Simple Coil

In order to find the inductance of a simple coil assembly, we use the following formula:

$$
L = \frac{\mu An^2}{l}
$$

Where:
- $L$ is the inductance of the device
- $\mu$ is the permeability of its core
- $A$ is the trasversal area of its core
- $n$ is the number of turns in the inductor
- $l$ is the length of the inductor

### Toroidal

In order to find the inductance of a toroidal coil assembly, we use the following formula:

$$
L = \frac{\mu n^2r^2}{2R}
$$

Where:
- $R$ is the major radius of the Torus i.e. the radius form its center to the shell
- $r$ is the minor radius of the Torus i.e. the radius of the transversal area of the shell

### Coaxial Cable

In order to find the inductance of a coaxial cable, we use the following formula:

$$
L = \frac{\mu d}{2\pi}\ln\left(\frac{b}{a}\right)
$$

Where:
- $d$ is the length of the cable
- $a$ is the minor radius of the coaxial cable
- $b$ is the major radius of the coaxial cable


## Voltage

To calculate the voltage output from an inductor, we use the following formula:

$$
V = L\frac{di}{dt}
$$

Where:
- $V$ is the voltage out
- $L$ is the inductance of the inductor
- $\frac{di}{dt}$ is the change of current over time


If current flows the other way, we negate the result.

Within direct current circuits, inductors act like short circuits.


### Current Function

In order to find the current after the inductor, we use the following formula:

$$
i(t) = 10te^{-5t} A , t >0
$$


## Current

To calculate the current output of the inductor, we use the following formula:

$$
I(t) = \frac{1}{L}\int_{t_0}^tv\ d\tau + i(t_0)
$$

## Potential Energy

In order to find the potential energy in an inductor we use the following formula:

$$
P = VI
$$

We can substitute the current with its equation as such:

$$
P = V\frac{1}{L}\int_{t_0}^tv\ d\tau + i(t_0)
$$

It can also be thought as the derivative of work over time as such:


## Inductor in Series 

In order to find the inductance of inductors in series, we add their inductances



## Inductors in Parallel

In order to find the inductance of inductors in series, we find the geometric mean of their inductances