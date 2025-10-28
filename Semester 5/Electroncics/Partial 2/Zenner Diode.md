---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 


# Definition


# Equations

## Voltage in Voltage Divider

$$
V_z= \frac{V_iR_L}{R_S+R_L}
$$

## Minimum Activating Resistance

$$
R_{L_{min}} = \frac{R_SV_z}{V_i-V_z}
$$

## Maximum Load Current

$$
I_{L_{max}} = \frac{V_L}{R_L} = \frac{V_z}{R_{L_{min}} }
$$

## Set Resistance Voltage

$$
V_{R_S} = V_i-V_z
$$

## Set Resistance Current 

$$
I_{R_S} = \frac{V_{R_S}}{R_S}
$$

## Zenner Current

$$
I_z = I_{R_S} - I_L
$$

## Minimum Activating Current 

$$
I_{L_{min}} = I_{R_S} - I_{zm}
$$

## Maximum Load Resistance

$$
R_{L_{max}} = \frac{V_z}{I_{L_{min}}}
$$

