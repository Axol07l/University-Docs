---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Numeric derivation is the process of approximating a [[Derivatives|Derivative]] by using the 

# Formulas

The formulas labeled $(a)$ are the straightforward implementation, while the ones labeled $(b)$ are improved versions on the method, granting more precision at the expense of more computations and a higher memory cost.

## Forward Difference Methods


### First Derivative
$$\displaylines{
f'(x_i) = \frac{f(x_{i+1})-f(x_{i})}{h} (a) \\
f'(x_i) = \frac{-f(x_{i+2})+4f(x_{i+1})-3f(x_i)}{2h} (b)
}
$$

### Second Derivative
$$\displaylines{
f''(x_i) = \frac{f(x_{i+2})-2f(x_{i+1})+f(x_i)}{h^2} (a) \\
f''(x_i) = \frac{-f(x_{i+3})+4f(fx_{i+2})-5f(x_{i+1})+2f(x_i)}{h^2} (b)
}
$$

### Third Derivative
$$\displaylines{
f'''(x_i) = \frac{f(x_{i+3})-3f(x_{i+2})+3f(x_{i+1})-f(x_i)}{h^3} (a) \\
f'''(x_i) = \frac{-3f(x_{i+4})+14f(fx_{i+3})-24f(x_{i+2})+18f(x_{i+1})-5f(x_i)}{2h^3} (b)
}
$$



## Backwards Difference Methods


### First Derivative
$$\displaylines{
f'(x_i) = \frac{f(x_{i})-f(x_{i-1})}{h} (a) \\
f'(x_i) = \frac{3f(x_{i})-4f(x_{i-1})+f(x_{i-2})}{2h} (b)
}
$$

### Second Derivative
$$\displaylines{
f''(x_i) = \frac{f(x_{i})-2f(x_{i-1})+f(x_{i-2})}{h^2} (a) \\
f''(x_i) = \frac{2f(x_{i})-5f(x_{i-1})+4f(x_{i-2})-f(x_{i-3})}{h^2} (b)
}
$$

### Third Derivative
$$\displaylines{
f'''(x_i) = \frac{f(x_{i})-3f(x_{i-1})+3f(x_{i-2})-f(x_{i-3})}{h^3} (a) \\
f'''(x_i) = \frac{5f(x_{i})-18f(x_{i-1})+24f(x_{i-2})-14f(x_{i-3})+3f(x_{i-4})}{2h^3} (b)
}
$$


## Centered Difference Methods


### First Derivative
$$\displaylines{
f'(x_i) = \frac{f(x_{i+1})-f(x_{i-1})}{2h} (a) \\
f'(x_i) = \frac{-f(x_{i+2})+8f(x_{i+1})-8f(x_{i-1})+f(x_{i-2})}{12h} (b)
}
$$

### Second Derivative
$$\displaylines{
f''(x_i) = \frac{f(x_{i+1})-2f(x_{i})+f(x_{i-1})}{h^2} (a) \\
f''(x_i) = \frac{-f(x_{i+2})+16f(x_{i+1})-30f(x_i)+16f(x_{i-1})-f(x_{i-2})}{12h^2} (b)
}
$$

### Third Derivative
$$\displaylines{
f'''(x_i) = \frac{f(x_{i+2})-2f(x_{i+1})+2f(x_{i-1})-f(x_{i-2})}{2h^3} (a) \\
f'''(x_i) = \frac{-f(x_{i+3})+8f(x_{i+2})-13f(x_{i+1})+13f(x_{i-1})-8f(x_{i-2})+f(x_{i-3})}{8h^3} (b)
}
$$



