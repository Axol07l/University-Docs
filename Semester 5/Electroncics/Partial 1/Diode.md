---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Description

A diode is an electronic component that is able to stop the flow of [[Electron|Electrons]] in one direction, while allowing its flow in another, essentially, acting like a one-way valve for [[Electric Current]],  they are assembled by a junction of both [[Doping#N-Type Semiconductor|N-Type]] and [[Doping#P-Type Semiconductor|P-Type]] semiconductors.

# Operating Principle

We put together both N-Type and P-Type semiconductor, this creates a region where they touch, where electrons and electron holes cancel each other out, and there are no charge carriers, this is called the depletion region, when the voltage of the N-Type semiconductor is higher than the P-Type, this region widens, essentially cutting off the flow of current through it, in the contrary case, when the voltage of the N-Type semiconductor is lower than the P-Type semiconductor, this depletion region shrinks and the region becomes negligible, essentially becoming a normal conductor.

# Diode Equation

The current that a Diode is able to pass is defined by the following equation, it is also known as "Shockley diode equation":

$$
I_D=I_S(e^{\frac{qV}{\eta KT}}-1)
$$

Where:
- $I_D$ is the current flowing through the diode
- $I_S$ is the saturation current
- $q$ is the charge of an [[Electron]]
- $V$ is the voltage difference in the diode
- $\eta$ is the Ideality Factor, and normally ranges from 1 to 2
- $K$ is [[Boltzmann's Constant]]
- $T$ is the temperature in Kelvin


It can also be simplified as such:
$$
I_D=I_S(e^{\frac{V_D}{V_T}}-1)
$$
- $I_D$ is the current flowing through the diode
- $I_S$ is the saturation current
- $V_T$ is the thermal voltage
- $V_D$ is the voltage difference in the diode

# Voltage Graph

![[Pasted image 20250828162554.png]]

