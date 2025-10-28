---
tags: WIP
---
# Definition

# Formulae
## Position of Center of Mass (Discrete)

When calculating the center of mass of a group of object, we use the following formula:
$$
\vec{r} = \frac{\sum_{i=1}^nm_i\vec{r}_i}{\sum_{i=1}^nm_i}
$$

## Velocity of the Center of Mass (Discrete)

If you derive the previous quantity, you are able to find the velocity at the center of mass. It can also be represented by the [[Momentum]] of the system.

> [!NOTE] Meaning
> This quantity represents the velocity of the system when taken as an [[Inertial Observer]]

$$
\vec{v} = \frac{\sum_{i=1}^nm_i\vec{v}_i}{\sum_{i=1}^nm_i} = \frac{\vec{P}}{\sum_{i=1}^nm_i}
$$

## Force of the Center of Mass

When deriving the moment of the system, we obtain the force of the system, if its a :
$$
\frac{d\vec{P(t)}}{dt} = \vec{F}
$$

## Energy at the Center of Mass

When integrating the energy of the system, we use the following formulas:
$$\require{physics} 
\displaylines{
\int (\vec{F}_1+\vec{F}_{12}) \dotproduct d\vec{r} = \frac{1}{2}m_1v_{1f}^2+\frac{1}{2}m_1v_{1i}^2 \\
\int (\vec{F}_2+\vec{F}_{21}) \dotproduct d\vec{r} = \frac{1}{2}m_2v_{2f}^2+\frac{1}{2}m_2v_{2i}^2 \\
KE = \int (\vec{F}_1+\vec{F}_{12}) \dotproduct d\vec{r} + \int (\vec{F}_2+\vec{F}_{21}) \dotproduct d\vec{r} = (\frac{1}{2}m_1v_{1}^2+\frac{1}{2}m_1v_{2}^2)_f-(\frac{1}{2}m_1v_{1}^2+\frac{1}{2}m_1v_{2}^2)_i \\
W = \int (\vec{F}_1+\vec{F}_{12}) \dotproduct d\vec{r} + \int (\vec{F}_2+\vec{F}_{21}) \dotproduct d\vec{r} = (\frac{1}{2}m_1v_{1}^2+\frac{1}{2}m_1v_{2}^2+U)_f-(\frac{1}{2}m_1v_{1}^2+\frac{1}{2}m_1v_{2}^2+U)_i
}
$$

