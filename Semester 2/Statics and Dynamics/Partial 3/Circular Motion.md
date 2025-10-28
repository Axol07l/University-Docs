---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

The properties of an object when said object is moving in a circular pattern, that is to say, it spins.

Because we are talking about circles and rotation, we talk about its angular position, velocity and acceleration, these are represented with the letters $\varphi$, $\omega$ and $\alpha$ respectively to obtain it.

# Equations

## Angular Velocity

To obtain the angular velocity from its position, we use the following formula:

$$
\vec{\omega} = \frac{d\vec{\varphi}}{dt}
$$
## Tangential Velocity

To obtain its tangential velocity, we must use the following formula:
$$\require{physics}
\vec{v} = \vec{\omega}\crossproduct\vec{r}
$$

## Angular Acceleration

To obtain the angular acceleration of an object, we may use any of the following equations:
$$\displaylines{
\vec{\alpha}=\frac{d\vec{\omega}}{dt} \\
\vec{\alpha}=\frac{d^2\vec{\varphi}}{dt^2}
}
$$

## Tangential Acceleration

Much like tangential velocity, we must use the following formula:
$$
\vec{a}_t = \vec{\alpha}\crossproduct\vec{r}
$$

