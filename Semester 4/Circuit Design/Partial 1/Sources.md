---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Sources are electrical components able to supply energy to a circuit, whether it be current or voltage, an independent source is a source which does not depend on variables in the circuit(i.e. a Battery or a Power Supply), while a dependent source depends on the variables in the circuit.

## Ideal Source 

An ideal voltage source supplies a voltage defined by a voltage function and the current is defined by the rest of the circuit and vice versa for an ideal current source.

## Controlled Source

Sources of either voltage or current which output is proportional to a certain variable of the circuit, the proportionality factored, denoted as $K$, is known as gain. 

There are four types of controlled sources:

- Voltage Source Controlled by Voltage (FVCV)
	- Proportionality constant is $K$, unit is adimensional
- Voltage Source Controlled by Current (FVCC)
	- Proportionality constant is $R$, unit is $\ohm$
- Current Source Controlled by Voltage (FCCV)
	- Proportionality constant is $G$, unit is $\frac{1}{\ohm}$
- Current Source Controlled by Current (FCCC)
	- Proportionality constant is $K$, unit is adimensional