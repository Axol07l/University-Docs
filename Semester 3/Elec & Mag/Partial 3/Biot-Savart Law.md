---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

The Biot-Savart laws are a set of equations that relate the [[Electric Current]] passing though a wire with its corresponding [[Magnetic Field]].

# Formulae

## Field Intensity (Scalar)

In order to find the intensity of an electric field created by the current, we use the following equation:
$$
dB = \frac{KI dl\sin \theta}{r^2}
$$

Where:
- $dB$ is the differential part of the magnetic field
- $K$ is equal to $\frac{\mu_0}{4\pi}$
- $I$ is the current flowing through the wire
- $dl$ is a differential segment of the wire
- $\theta$ is the angle between the wire and the point of measurement
- $r$ is the distance from the wire and the point of measurement

### Straight Wire

When finding the magnetic field strength from a straight wire, 
we find the following equation:
$$
B = \frac{\mu_0I}{2\pi R}
$$

## Field Intensity (Vector)

In order to find the vector of an electric field created by the current, we use the following equation:
$$
d\vec{B} = \frac{KI d\hat{l}\times \hat{r}}{r^2}
$$

Where:
- $dB$ is the differential part of the magnetic field
- $K$ is equal to $\frac{\mu_0}{4\pi}$
- $I$ is the current flowing through the wire
- $d\hat{l}$ is a differential segment of the wire
- $\hat{r}$ is the direction vector to the point of measurement
- $r$ is the distance from the wire and the point of measurement
