---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 


# Definition


# Formulae for Any System



# Formulae for First Order Systems

## Transfer Function

For all subsequent equations, the variables are as follows, given a simple transfer function:

$$
G(s) = \frac{A}{Bs+C}
$$


## Gain

The gain of a system modeled by a first order system is defined as such:

$$
k = \frac{A}{C}
$$

## Time Constant

The time constant of a given transfer función is defined as such:

$$
\tau = \frac{B}{C}
$$

## Standard Differential Equation for Step Inputs

Given these previous data points, we can describe the differential equation in the time domain as such:

$$
y(t) = k(1-e^{-t/\tau})
$$

# Formulae for Second Order Systems


## Standard Differential Equation



## Natural Undamped Frequency

$$
\omega_n = \sqrt{\frac{k}{m}}
$$

## Dampening Constant

$$
\zeta = \frac{b}{2\sqrt{mk}}
$$

If $\zeta = 0$, the system is not dampened, and exhibits constant oscillating behavior.

If $0<\zeta<1$, the system is underdamped, and exhibits the oscillating behavior near the beginning.

If $\zeta = 1$, the system is critically damped, and exhibits no oscilación behavior, as well as reaching equilibrium at the fastest rate.

If $\zeta > 1$, the system is overdamped, and exhibits no oscilación behavior, but return slower to equilibrium in comparison to critically damped systems.

## Natural Damped Frequency

$$
\omega_d=w_n\sqrt{1-\zeta^2}
$$
## Standard Differential Equation Mode

We can write the differential equation of our system
$$
y(t)''+2\zeta\omega_n y(t)'+\omega_n^2y(t) = K\omega_n^2x(t)
$$
Where: 
- $y(t)$ is the output of our system
- $x(t)$ is the input of our system
- $\zeta$ is the damping constan of the system


## Standard Transfer Function

From the standard form of the differential equation, we can derive the following standard form for a transfer function of any system:

$$
\frac{Y(s)}{X(s)}=\frac{K\omega_n^2}{s^2+2\zeta\omega_ns+\omega_n^2}
$$

Where:
$$
K=\frac{1}{k}
$$


## Peak time

The peak time is the time where the value of the transient reaches it's maximum fluctuación, since the transient exponentially decays, it's maximum value will be when it's first resonance reaches it's peak, and so, the value will be as such:

$$
t_p = \frac{}{}
$$