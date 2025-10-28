---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Second Order Circuits are very similar to [[First Order Circuits]], the only difference is that these have both capacitors and resistances, giving us the full RCL Circuit, in order to solve these, the procedure is the same as with first order circuits, by establishing the differential equation and solving.

# Example

We have the following circuit, we will suppose that both the capacitor and inductor have some energy stored within them, as such the initial conditions of the circuit are different to $0$, with the voltage of the capacitor and the current of the inductor being greater than 0.

![[Drawing 2025-06-03 12.19.55.excalidraw]]



From this equation, the [[Kirchhoff's Laws#Law of Currents|Law of Currents]] can be applied, to get the following expression for the circuit:

$$
\frac{v}{R}+\frac{1}{L}\int v(t)\ dt + i(0)+C\frac{dv}{dt} = 0
$$

We derive the whole expression to be left only with derivatives, and are left with the following:

$$
C\frac{d^2v}{dt^2}+\frac{1}{R}\frac{dv}{dt}+\frac{v}{L} = 0
$$

Leaving our equation with the highest order derivative with a coefficient of 1, we have the expression for the circuit:

$$
\frac{d^2v}{dt^2}+\frac{1}{RC}\frac{dv}{dt}+\frac{v}{LC} = 0
$$

From this, we can make the following expression for our solutions, given this constants:

$$
r= \frac{-\frac{1}{RC}\pm\sqrt{\left(\frac{1}{RC}\right)^2-\frac{4}{LC}}}{2}
$$

