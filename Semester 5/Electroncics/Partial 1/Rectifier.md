---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

A rectifier is a circuit that selectively takes a part of an input function, this is done with the use of [[Diode||Diodes]] and other electronic components.

# Half-Wave Rectifier

The half-wave rectifier is a circuit which takes only lets through the positive or negative part of a wave, depending on the way the diode is polarized, the following is a diagram of the half-wave rectifier.

![[Pasted image 20250922181848.png]]

With the use of other components, such as the [[Capacitor]], the wave can be smoothed out, by supplanting the negative peaks with the charge of the capacitor.

# Full-Wave Rectifier

The full-wave rectifier is a circuit that let's through the positive or negative part of a sinusoidal wave, and takes the opposite part of the wave and turns it into our other part of the wave, i.e., if it lets the positive part through, it turns the negative part of the wave into positive voltage, the following is a diagram of a full wave rectifier

![[Pasted image 20250922182230.png]]

This signal can then be further smoothed with the use of a capacitor, similar to the half-wave rectifier, but due to the fact that the wave is present for more time, the wave resembles a DC Signal more than the half-wave rectifier.

![[Pasted image 20250922182440.png]]


# RMS-Voltage

Since the output voltage of the half-wave rectifier isn't constant, we have to average the voltage over a time frame in order to find some semblance of voltage in this environment, as such, voltage is defined using this formula:

$$
V_{rms} = \frac{I_{DC}}{4\sqrt{3}FC}\times\frac{V_{DC}}{V_P}
$$

We can simplify our expression if the values of $V_{DC}$ and $V_P$ are approximately or equal to each other, leaving us with the following expression:

$$
V_{rms} = \frac{I_{DC}}{4\sqrt{3}FC}
$$

Approximating $\frac{1}{4\sqrt{3}F}$ as $2.4$, by assuming a constant $60\ Hz$ wave and approximating the square root, we are able to get the following equation:

$$
V_{rms} = \frac{2.4I_{DC}}{C}
$$

We are then able to decompose our $I_{DC}$ by using [[Ohm's Law]], substituting into our expression, we are able to get our most simplified model:
$$
V_{rms} = \frac{2.4V_{DC}}{R_LC}
$$

