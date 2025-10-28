---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Statement


Any circuit consisting of linear resistances and independent voltage sources can be replaced by an equivalen circuit made up of a single voltage source and a series resistor connected in series to a load resistor, this circuit receives the name "Thevenin Equivalent Circuit"(TEC).


# Procedure

1. The first step is to disconnect the load resistor.
2. Next, we make all voltage sources $0$, effectively turning into a short circuit
3. We then find the equivalent resistance that lies between both nodes that we seek to analyze, this resistance will be the Thevenin Resistance
4. We then find the voltage that exists within both nodes on the disconnected circuit, this voltage will be the Thevenin Voltage
5. We are able the to substitute the values into our Thevenin template to get our TEC
6. With the TEC, we are able to swap out the resistance between both nodes to analyze the voltage and current flowing through the load without changing the TEC and still be accurate to the rest of the circuit.
