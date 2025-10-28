---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

BJT Transistor, also known as Bipolar Junction Transistor is a type of [[Transistor]] with three layers of [[Semiconductor]], composed of either two layers of P-type Semiconductors at either side of an N-Type Semiconductor, or viceversa, this gives us the PNP Transistor and NPN Transistor Respectively, each of the sides of the transistor are called the Collector and Emitter, and the middle region is called the base.

# Structure

![[Pasted image 20251013182446.png]]Image showing the internal structure of both the NPN and PNP transistor.

The internal structure of the transistor is shown in the image above, although the scale can be misleading, since the size of the middle layer can be upwards of 100x smaller than the edge layers, the type of semiconductor is also a bit different, since the Collector is doped with a high concentration of doping agent, the emitter with a lower amount, and the base the lowest of the three, the difference in doping levels and the size difference of the regions is so that emitter-base junction is easy to turn on (low resistance when forward biased) and that most of the current carriers injected into the base cross over to the collector, maximizing current gain ($\beta$), while a thin, lightly doped base minimizes carrier recombination.

To summarize:

The BJT is formed by two P-N junctions. To ensure efficient operation (high current gain, β), the three regions have distinct characteristics:

1. **Emitter (E):** Heavily doped to inject a large number of charge carriers (electrons for NPN, holes for PNP) into the base.
2. **Base (B):** Very thin and lightly doped to minimize carrier recombination before they reach the collector.
3. **Collector (C):** Moderately doped and physically large to dissipate heat and collect the carriers from the base.

# Operation

The operation of the transistor differs greatly whenever you are using an NPN or PNP transistor, but they work analogously when we interchange the roles of the electrons and electron holes, the transistor functions in the following way:

- For an NPN transistor to turn ON, the Base must be made **positive** relative to the Emitter ($V_B-V_E​\approx 0.7\ V$) to allow a small current from the base($I_B$)​ to flow. Current flows from Collector to Emitter , and the Collector must be more positive than the Emitter ($V_C-V_E>0$​).
- For a PNP transistor to turn ON, the **Base** must be made negative relative to the **Emitter** ($V_E-V_B​\approx 0.7\ V$). Current flows from Emitter to Collector, and the Emitter must be more positive than the Collector ($V_E-V_C>0$).

# Use Cases

As a transistor, all BJTs can be used as a type of solid state switch, controlling the flow from the collector to the emitter or viceversa by way of the current flow from the base to either the collector or emitter, depending on whether the BJT is of type PNP or NPN, another use case is as an amplifier, due to the fact that current does flow from the base to one of the outer terminals, this should result in an increase of current flow, proportional to the $\beta$ of the transistor.

## Formulae 

## Emitter Current

The emitter current is simply equal to the sum of both of it's input current:

$$
I_E = I_B + I_C
$$

This can also be expressed as simply as an amplification of the base current, where the current of the collector is proportional to the current of the base times an amplification constant:

$$
I_C = \beta I_B
$$

The common-base amplification constant, which is represented by $\beta$ in the previous equation, can also have many different names, and representation, which are as such:

- $\beta$
- $\beta_{DC}$
- $h_{FE}$

Beta generally ranges from 20 to upwards of 200, leading current to be able to increase dramatically from the Collector to the Base.

This constant is paired with its partner equation, leaving us with two constant of common-base amplification, representing the ratios between the current of the collector and the current of the emitter and base respectively, leaving us with these two equations for the amplification constants:

$$\displaylines{
\alpha = \frac{I_C}{I_E} \\
\beta =  \frac{I_C}{I_B}
}
$$



## Base Polarization Circuit


![[Pasted image 20251027181314.png]]




## Beta-Independent Base Polarization Circuit

In the previous circuit, the values of current, in both base and emitter, and voltages, in base and colector, are dependent on the $\beta$ of the transistor, but this value is sensitive to manu factors, including temperature, which means it's value will fluctuate during it's operation time, especially in silicon transistor, that's in addition to the fact that this value can vary between transistors, that's why


![[Pasted image 20251027181446.png]]
Image showing a simple Beta-Independent Circuit

If $R_E$ is of a much higher value than that of $R_2$, most of the current goes through the latter resistor, meaning that we can treat this system as a voltage divider between $R_1$ and $R_2$, as such, the voltage of the base will be the following:

$$
V_B = \frac{R_1}{R_1+R_2}
$$

This is supposing that the current flowing through $R_1$ is approximately the same that is flowing through $R_2$, which is the case when the following holds:

$$
I_1\approx I_2\iff R_2 \ll R_E
$$



With this deduction, we are able to get the voltage of the Emitter by chasing voltages, giving us this voltage:

$$
V_E = V_B-V_{BE}
$$

Given this, we can obtain the current of the emitter by applying [[Ohm's Law]]:

$$
I_E = \frac{V_E}{R_E}
$$

From the equation of the $\alpha$ constant, we are able to get that both the current of the emitter and the collector are roughly the same, from this, we are able to get this formula for the voltage drop from the resistor in the collector:

$$
V_{R_C} = I_CR_C
$$

Since we know the voltage drop, and what one side of the resistor is at, we are able to get the voltage at the colector using a simple subtractor

$$
V_C = V_{CC}-V_{R_C} = V_{CC}-I_CR_C
$$

We can also use one of the previous equations, to get the difference of voltages between colector and emitter:

$$
\displaylines{
V_{CE} = V_C-V_E \\
V_{CE} = V_{CC}-I_CR_C-I_ER_E \\
}
$$

Since both $I_E$ and $I_C$ are roughly the same, we can group them as a single term, and we get the following:

$$
V_{CE} = V_{CC}-I_C(R_C+R_E) 
$$

As stated previously, this only holds when $R_2 \ll R_E$, but another condition to keep in mind is that in order for the circuit to be properly polarized, the following must hold:

$$
R_1 = 10R_2
$$
![[Pasted image 20251027181535.png]]
Image showing a slightly more complex circuit with capacitors for signal filtering



