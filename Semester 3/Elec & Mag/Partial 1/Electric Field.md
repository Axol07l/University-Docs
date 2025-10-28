---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: Lecture

# Definition

The [[Vector Field]] of the electric charge, which describes the interaction between charged particles.

# Formulae

## Intensity (1 Charge, Scalar Form) 

To find the amount of force excreted by a charge around a given particle, we use the following formula, where it has units of $\frac{N}{C}$ or more commonly $\frac{V}{m}$:

$$
E_t=\frac{F}{q}=\frac{q_1}{4\pi\epsilon_0r_{1t}^2}
$$


## Intensity (1 Charge, Vector Form) 

To find the amount of force excreted by a charge around a given particle, we use the following formula, where it has units of $\frac{N}{C}$ or more commonly $\frac{V}{m}$

$$
\vec{E_t}=\frac{\vec{F}_t}{q_t}=\frac{q_1}{4\pi\epsilon_0r_{1t}^2}\hat{r_{1t}}
$$

## Intensity (2 or More)

Whenever the system has two or more charges, we use the following modified formula:
$$
\vec{E}(\vec{r}) = \sum_{m=1}^n\frac{q_m}{4\pi\epsilon_0r_{1m}^2}\hat{r_{m}}
$$

## Intensity (Non-Uniform Charge Distribution)

$$
\vec{E} = \frac{1}{4\pi\epsilon_0}\int_{line}\frac{\lambda\ dl}{r^2}\ \hat{r}
$$
## Intensity (Voltage Method, 1 Dimensional, Scalar)

We can use the change in voltage in order to fin the field strength of a field with the following formulae:

$$
E = \frac{\Delta V}{\Delta x}
$$

## Intensity (Voltage Method, 3 Dimensional, Vectorial)

We can use a similar equation, when generalizing the previous equation, to 2 and 3 dimensional space, and it is as such:

$$
\vec{E} =-\left(\frac{\partial}{\partial x}\hat{i}+\frac{\partial}{\partial y}\hat{j}+\frac{\partial}{\partial z}\hat{k}\right)V(x,y,z) = -grad(V) = -\nabla(V)
$$

