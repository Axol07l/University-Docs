---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Description

A set of laws discovered by Gustav Kirchhoff, in order to characterize the function and behavior of electrical circuits.

There are n main laws

## Law of Voltages

The law of voltages states that the sum of voltages around a closed loop will be equal to 0, this can be stated mathematically as such:
$$
\sum_{i=1}^nV_i =0
$$
An analysis of this type can be accomplished in two main ways, an analysis of the closed loops of the circuit, or an analysis of the nodes in the circuit
### Example

We have the following circuit:



We can derive the following equations from its composition:

$$\displaylines{
V_1 = R_1I_1+R_2(I_1-I_2)+R_3I_1 \\
V_2 = R_2(I_2-I_1)+R_4(I_2)
}
$$

From this, we can find the following system of equations with [[Electric Current]] as the variable:

$$\displaylines{
V_1 = (R_1+R_2+R_3)I_1-R_2I_2 \\
V_2 = -R_2I_1+(R_2+R_4)I_2
}
$$

Substituting our values given, we get the following:

$$\displaylines{
12V = (1000+330+560)I_1-330I_2 \\
8V = -330I_2 +(330+150)I_2
}
$$

Simplifying, we get the following equation:

$$
\displaylines{
12V = 1890I_1-330I_2 \\
8V = -330I_2 +480I_2
}
$$



> [!NOTE] Matrix Solution
> We can write a this system of equation in a simpler way when the simple is only voltage sources and resistances with the following matrix:
> $$
> \begin{bmatrix}
V_1 \\
V_2
\end{bmatrix}= \begin{bmatrix}
R_{11} && R_{12} \\
R_{21} && R_{22}
\end{bmatrix}
\begin{bmatrix}
I_1 \\
I_2
\end{bmatrix}
> $$
> Where $R_{11}$ are the resistances from $V_1$ to its other terminal, $R_{12}$ and $R_{21}$ are the shared resistances between $V_1$ and $V_2$ and $R_{22}$ are the resistances from $V_2$ to its other terminal.
> This can be generalized to $n$  closed loops, with a column vector with the voltages being equal to a column vector of the currents times a matrix of size $n\times n$ where in $R_{ii}$, you add the resistances in the path of $V_i$ and in $R_{ij}$, you subtract the resistances shared by the paths of both $V_i$ and $V_j$, this asumes that all currents flow in a clockwise direction, if a current results negative, it flows in a counterclockwise direction and that the circuit only contains resistances and simple voltage sources.



## Law of Currents

The law of currents states that the current that enters a node will be equal to the current exiting the node, such that current entering a node are treated as positive, while outgoing current is negative, it is defined mathematically as such:

$$
\sum_{i=1}^n I_i = 0
$$

### Example:






> [!NOTE] Matrix Solution
> We can write a this system of equation in a simpler way when the simple is only voltage sources and resistances with the following matrix:
> $$
> \begin{bmatrix}
I_1 \\
I_2
\end{bmatrix}= \begin{bmatrix}
G_{11} && G_{12} \\
G_{21} && G_{22}
\end{bmatrix}
\begin{bmatrix}
V_1 \\
V_2
\end{bmatrix}
> $$
> Where $G_{11}$ is the conductance of the resistances connected to node $1$,  $G_{12}$ is the negative of the shared conductance's of node $1$ and node $2$, and the same for the second row, this can be generalized to more amounts of nodes where $G_{ii}$ is the conductance of resistances connected to node $i$ and $G_{ij}$ is the sum of conductance's shared by nodes $i$ and $j$, if the sign of any value is negative, that current flows counterclockwise.
> 



