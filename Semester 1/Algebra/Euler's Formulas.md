---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Euler found the following identities, that holds for all angles:
$$
ke^{i\theta} = k(\cos\theta + i \sin\theta)
$$

With the following formulas to convert from cartesian to polar:

$$
\displaylines{
ke^{i\theta} =a+bi\\
k=\sqrt{a^2+b^2} \\
\theta=\tan^{-1}\frac{b}{a} \\
a= k\cos\theta \\
b = k\sin\theta
}
$$

From these formulas, we can derive the following equations for the trig functions in it's interion:
$$\displaylines{
\sin\theta = \frac{e^{i\theta} -e^{-i\theta} }{2i} \\
\cos\theta = \frac{e^{i\theta} -e^{-i\theta} }{2} 
}
$$

