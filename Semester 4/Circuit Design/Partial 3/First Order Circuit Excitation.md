---
tags:
  - WIP
---
 > [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

In the analysis of [[First Order Circuits]], an excitation is when the circuit is given a sudden burst of current and voltage that decays exponentially, for all cases, we will suppose that it's initial conditions are $0$, the circuit to analyze is the following:

![[Drawing 2025-05-27 12.16.06.excalidraw]]

# RC Circuit General Solution



With this, we can make the following differential equation:

$$
C\frac{dv}{dt}+\frac{v}{R} = i
$$

We can then state that the differential equation will be equal to the homogeneous case plus the particular case:

$$
v_h + v_p = v_t
$$

From this, we can make the homogeneous equation be as such:

$$
C\frac{dv}{dt}+\frac{v}{R} = 0
$$

We solve and find our voltage:

$$\displaylines{
\frac{dv}{dt} = \frac{-v}{RC} \\
\int \frac{dv}{v} = -\frac{1}{RC}\ \int dt \\
\ln v = \frac{-t}{RC}+C \\
v = e^{t/RC}e^C
}
$$ 

If we let $e^C$ be a constant $k$, our homogeneous expression is as such:

$$
v_h=ke^{t/RC}
$$
## Constant Current

We then let $i(t) = I_0$ and suppose that $v(t) = A$, where the current and Voltage, are therefore constant

Substituting this into out original equation, we get the following:

$$
C\frac{dA}{dt}+\frac{A}{R} = I_0
$$

Since $A$ is a constant on time $t$, the left term collapses, leaving us with the following:

$$
\frac{A}{R} = I_0
$$

Solving for $A$, we are then able to get a second expression for the voltage and our particular solution:

$$\displaylines{
A = I_0R \\
v_p(t) = I_0R
}
$$

Substituting into our total equation, we are left with the following expression:

$$
v_t = ke^{t/RC}+I_0R
$$

Since we assumed that our initial conditions are $0$, we are left with the following:

$$
0 = k+I_0R
$$

And therefore, our constant for our system will be the following:

$$
k = -I_0R
$$

And so, the full solution for or system will be:

$$\displaylines{
v(t) = I_0Re^{t/RC}-I_0R \\
v(t) = I_0R(1-e^{t/RC})
}
$$

## Non-Constant Current

Now, we assume that our current is has the function $i(t)=2+t$, using the method of undetermined coefficients, we then use the solution proposal of $A+Bt$, leaving us with the following:

$$\displaylines{
C\frac{d(A+Bt)}{dt}+\frac{A+Bt}{R} = 2+t \\
CB +\frac{A}{R}+\frac{Bt}{R} = 2+t \\
CB+\frac{A}{R} = 2, \frac{B}{R}=1 \\ B=R \\
CR+\frac{A}{R}=2 \\
\frac{A}{R} = 2-CR \\
A = 2R-CR^2 \\
v_p(t) = Rt+2R-CR^2
}
$$




# Summary



The proposals are the same as the [[Second Order Differential Equations#Indetermined Coefficients|proposals from Indeterminate Coefficients]]