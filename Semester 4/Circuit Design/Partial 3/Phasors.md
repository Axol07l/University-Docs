---
tags:
  - WIP
---

> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

Phasors are the mathematical objects that define any quantity that changes with a Sinusoidal function



# Properties

Any phasor can be adequately defined either by its function definition or  its complex exponential definition (see [[Euler's Formulas]]).

Any phasor that has the form $I_m\cos(\omega t+\theta)$ can be represented with the complex expression $I_me^{j(\omega t+\theta)}$, since all elements of the circuit will have the same frequency, the $\omega t$ term can be taken out to simplify the arithmetic and focus on the phase shifts, as such, our phasor becomes the following expression $I_me^\theta$, indicating its magnitude and angle, we then can express our phasor in the standard phasor notation as such:
$$
I_m\angle\theta
$$

Since phasors are complex in nature, all the rules of [[Complex Arithmetic]] apply when adding and multiplying them.


# Phasic Impedance

Within circuit analysis, sometimes it's useful to consider how a circuit behaves in relation to the frequency, rather than time, and as such, the following equations hold in the frequency space:

|                  | Resistance | Inductor       | Capacitor               |
| ---------------- | ---------- | -------------- | ----------------------- |
| Voltage Equation | $V=IR$     | $V=j\omega LI$ | $V=\frac{I}{j\omega C}$ |
| Impedance        | $Z=R$      | $Z=Lj\omega$   | $Z=\frac{1}{Cj\omega}$  |

The Impedances allow us to analyze a circuit that contains all RLC components as if it was only composed of resistive elements, and as such, use both [[Kirchhoff's Laws]] to find the phase shifts without needing to solve complicated differential equations.

