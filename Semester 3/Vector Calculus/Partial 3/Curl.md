---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Definition

The divergence of a function is an operation that uses the [[Gradient]] vector, and it is defined as such:
$$\require{physics}
\mathbf{curl}(\vec{f}) = \nabla\crossproduct \vec{f}=\left(\frac{\partial f_3}{\partial y} - \frac{\partial f_2}{\partial z}\right)i-\left(\frac{\partial f_3}{\partial x} - \frac{\partial f_1}{\partial z}\right)j+\left(\frac{\partial f_2}{\partial x} - \frac{\partial f_1}{\partial y }\right)i
$$

Where:
$$
\vec{f} = f_1i+f_2j+f_3k
$$


It represents the rotation of a fluid in motion. For example, the curl function is used to describe the vorticity of a function.