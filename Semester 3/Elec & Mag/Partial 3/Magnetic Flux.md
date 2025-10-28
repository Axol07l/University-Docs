---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 


# Definition


It has units of $N/mA$, to this unit we give the name Weber($Wb$).


# Formulae

## Uniform Field
$$
\Psi_m = BA\cos\alpha
$$

Where:
- $B$ is the magnetic field
- $A$ is the area by which we are measuring
- $\alpha$ is the angle between the field and the area we are measuring

## Non-Uniform Field

$$
\Psi_m = \iint B\cos\alpha\ ds
$$
Where:
- $B$ is the magnetic field
- $ds$ is the differential segment of area by which we are measuring
- $\alpha$ is the angle between the field and the area we are measuring

It can also be written as such:

$$\require{physics}
\iint \vec{B}\dotproduct d\vec{s}
$$

When magnetic fields operate on a closed surface, the magnetic flux must be equal, to zero, which is expressed as such, this is analogous to [[Gauss' Law]] applied to magnetic fields:

$$
\oint_s \vec{B}\dotproduct d\vec{s}= 0
$$

As such, the [[Divergence]] of the magnetic field for a closed surface must be equal to 0, and is expressed as such:

$$
\nabla\dotproduct\vec{B} = 0
$$

Both previous relations are created by the continuous form of the magnetic fields, and are part of the [[Maxwell's Equations]].

