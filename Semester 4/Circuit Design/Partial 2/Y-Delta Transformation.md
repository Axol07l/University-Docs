---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 


# Definition

Y-Delta conversion is a transformation, which takes a Delta Circuit 



and converts it into a Y Circuit, and viceversa. 


Both of these circuits are equivalent, and van be swapped out between each other once found within a circuit.

# Equations

## Star to Delta

$$\displaylines{
R_A = \frac{R_1R_2+R_2R_3+R_1R_3}{R_2} \\
R_B = \frac{R_1R_2+R_2R_3+R_1R_3}{R_3} \\
R_C = \frac{R_1R_2+R_2R_3+R_1R_3}{R_1} \\
}
$$

## Delta to Star

$$\displaylines{
R_1 = \frac{R_AR_B}{R_A+R_B+R_C} \\
R_2 = \frac{R_BR_C}{R_A+R_B+R_C} \\
R_3 = \frac{R_AR_C}{R_A+R_B+R_C} \\
}
$$


