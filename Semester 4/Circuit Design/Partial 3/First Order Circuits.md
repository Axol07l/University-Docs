---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

First order circuits are circuits which only contain either a Resistance and a Capacitor (RC) or a Resistance and and Inductance (RL), but not all three (RCL).

Within any circuit with ohmic conductors, the following relations hold for all components:

| Component | Voltage-Current Relation    | Current-Voltage Relation  | Impedance      | Inductance in AC     |
| --------- | --------------------------- | ------------------------- | -------------- | -------------------- |
| Resistors | $v = iR$                    | $i = \frac{v}{R}$         | $R$            | $R$                  |
| Inductor  | $v = L\frac{di}{dt}$        | $i=\frac{1}{L}\int v\ dt$ | $Ls$           | $Lj\omega$           |
| Capacitor | $v = \frac{1}{C}\int i\ dt$ | $i = C\frac{dv}{dt}$      | $\frac{1}{Cs}$ | $\frac{1}{Cj\omega}$ |
# RC Circuit

An RC circuit is a circuit which contains a voltage source that can vary with time, a resistance and a capacitor, as such, we can make the following equation for the circuit:

$$
V(t) = V_R(t)+V_C(t)
$$
## RC Circuit in Series


From this equation, we can make the following [[Linear Equation]] for the voltage of the system:
$$
V(t) = RC\frac{dV_C(t)}{dt}+V_C(t)
$$

Simplifying, we can get the following expression for voltage:

$$
V_C'+\frac{1}{RC}V_C=\frac{V(t)}{RC}
$$

And with this, we can solve for the voltage of the capacitor by solving the linear equation:
$$
V_C = \frac{1}{e^{t/RC}}\left[\frac{1}{RC}\int e^{t/RC}V(t)\ dt + V_{C0}\right]
$$

Where $V_{C0}$ is the voltage in the capacitor at time 0 

## Constant Voltage


Assuming that the voltage source is a constant $k$, we get the following formula:
$$
V_C(t) = \frac{1}{e^{t/RC}}\left[\frac{k}{RC}\int e^{t/RC}\ dt + V_{C0}\right]
$$

Solving the equation we get the following expression:
$$
V_C(t) = e^{-t/RC}e^{t/RC}k+e^{-t/RC}V_{C0}
$$

Simplifying our equation, we get the following expression for the voltage in the capacitor:
$$
V_C(t) = k+e^{-t/RC}V_{C0}
$$

This is the equation that shows the charge time of a capacitor, and when the capacitor starts discharged, it simplifies to the following:

$$
V_C(t) = k+e^{-t/RC}
$$

> [!Capacitor Charge]
> Any capacitor is considered charged when $t = 5\tau$, where $\tau=RC$, after this time, the capacitor holds 99% of the voltage of the voltage source.


## Decaying Voltage

Assuming that our voltage function follows the equation $e^{-at}$

We get the following equation:
$$
V_C(t) = \frac{1}{e^{t/RC}}\left[\frac{1}{RC}\int e^{-at}{}e^{t/RC}\ dt + V_{C0}\right]
$$

Simplifying the equation, we are left with the following equation:

$$
V_C(t) = \frac{1}{e^{t/RC}}\left[\frac{1}{RC}\int e^{t/RC-at}\ dt + V_{C0}\right]
$$
Solving and simplifying our equation, we get the following:

$$
V_C(t) = \frac{e^{-at}}{1-RCa}+V_{0C}e^{-t/RC}
$$


## Sinusoidal Voltages

Assuming that our voltage function follows the equation $\cos\omega t$

We get the following equation:

$$
V_C(t) = \frac{1}{e^{t/RC}}\left[\frac{1}{RC}\int \cos(\omega t)e^{t/RC}\ dt + V_{C0}\right]
$$

Solving and simplifying our equation, we get the following:

$$
V_C = \frac{\frac{1}{RC}\cos \omega t+\omega\sin\omega t}{\left(\frac{1}{RC}\right)^2+\omega^2}+e^{-t/RC}V_{C0}
$$

## Example

Suppose that we have a charged capacitor to a voltage $V_0$, and this is connected in series to a resistor in a loop between the two, we can let the voltage of the capacitor, be the following expression:

$$
C\frac{dv_c}{dt}+\frac{1}{R}v_c = 0
$$

Simplifying our expression we are left with the following:

$$
\frac{dv_c}{dt} = -\frac{1}{RC}v_c
$$

Separating the variables, we are left with the following expression:
$$
\frac{dv_c}{v_c} = -\frac{1}{RC}dt
$$

Integrating both sides, we are left with the following expression:

$$
\ln v_c = \frac{-t}{RC}+C
$$

Exponentiating our result, and simplifying our expression, we are left with the following:

$$
v_c(t) = e^{-t/RC}e^C
$$

Since we know the voltage at time zero, we are able to do the following:

$$\displaylines{
v_c(0) = e^0e^C = V_0 \\
e^C = V_0 \\
C = \ln V_0
}
$$

Substituting into our equation, we are left with the expression for the voltage of the capacitor:

$$
v_c(t) = V_0e^{-t/RC}
$$




