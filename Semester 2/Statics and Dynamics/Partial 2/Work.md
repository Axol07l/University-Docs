---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: [[Mecanica_vectorial_para_ingenieros_Dinam.pdf#page=185]]


# Definition

// Definition of Work



# Formulae



## General Vector Formula

When an object changes position, its work changes relative to said change in position, as such, we can define the instant change of work to be:
$$\require{physics}
dU = \vec{F} \dotproduct d\vec{r}
$$


## General Scalar Formula

As it is a dot product, it can also be represented in its cosine form:
$$
dU = Fdx\cos\theta
$$
>[!Note] Cases of Note
>Whenever the angle $\theta$ is acute, $dU$ is positive, whenever $\theta$ is obtuse, $dU$ is negative, if $F$ goes in the same direction as $dx$, $dU$ is reduced to $F\ dx$, if $F$ has opposite direction to $dr$, $dU = -F$, and if $F$ is perpendicular to $dr$, $dU$ will be 0.

## Component Formula

The work can also be represented as the sum of its components as such:
$$
dU = F_x\ dx +F_y\ dy+ F_z\ dz
$$

## Work Over a Finite Path

Whenever calculating the work over a finite path, we integrate over the vector formula using either of the three formulae above:

### Continuous Vector Formula

$$
U_{1 \rightarrow 2} = \int_{A_1}^{A_2} \vec{F} \dotproduct d\vec{r}
$$

### Continuous Scalar Formula

$$
U_{1 \rightarrow 2} = \int_{A_1}^{A_2} F\cos\theta\ dx
$$

### Continuous Component Formula
$$
U_{1 \rightarrow 2} = \int_{A_1}^{A_2} F_x\ dx +F_y\ dy+ F_z\ dz
$$
## Special Cases

### Linear Work Formula

Whenever an object moves in a straight line, we can calculate its work with the following formula:
$$
U_{1 \rightarrow 2} = (F\cos\theta) \Delta x
$$

### Work Applied by Gravity

Whenever we are talking about [[Weight]], and the work applied by it, we use the following formula for the instantaneous change in work:
$$
dU = -W\ dy
$$

And the following formula for the total change in Work:
$$
U_{1 \rightarrow 2} = -W \Delta y
$$

### Work applied by Springs

Whenever work is applied by springs, we use the following formula for the instantaneous change in Work:
$$
dU = -kx\ dx
$$

As such, the change in work over a finite path will be as such:
$$
U_{1 \rightarrow 2} = -\int_{x_1}^{x_2} kx\ dx = \frac{1}{2}kx_1^2-\frac{1}{2}kx_2^2
$$

Another way to express the previous expression is as such:
$$
U_{1 \rightarrow 2} = -\frac{1}{2}(F_1+F_2)\Delta x
$$

### Work applied by Orbit

// Need too be taken from [[Mecanica_vectorial_para_ingenieros_Dinam.pdf#page=189]].

