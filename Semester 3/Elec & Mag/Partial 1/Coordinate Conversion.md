---
tags:
  - WIP
---
 > [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition




# Formulae


## Cartesian to Spherical

In order to transform from $(x,y,z)$ to $(r,\theta,\phi)$ we use the following formulae:
$$
\displaylines{
\rho=\sqrt{x^2+y^2+z^2} \\
\theta = \arctan\left(\frac{y}{x}\right)\\
\phi = \arccos\left(\frac{z}{r}\right) \\
}
$$

## Cartesian to Cylindrical

In order to transform from $(x,y,z)$ to $(r,\theta,z)$ we use the following formulae:
$$
\displaylines{
r=\sqrt{x^2+y^2} \\
\theta = \arctan\left(\frac{y}{x}\right) \\
z=z
}
$$



## Cylindrical to Spherical

$$\displaylines{
\rho = \sqrt{r^2+z^2} \\
\theta = \theta \\
\phi = \arccos\left(\frac{z}{\rho}\right)
}
$$


## Cylindrical to Cartesian

$$\displaylines{
x=r\cos\theta \\
y=r\sin\theta \\
z = z
}
$$


## Spherical to Cylindrical




## Spherical to Cartesian

$$\displaylines{
x=\rho\sin\theta\cos\phi \\
y=\rho\sin\theta\sin\phi \\
z =\rho\cos\phi
}
$$