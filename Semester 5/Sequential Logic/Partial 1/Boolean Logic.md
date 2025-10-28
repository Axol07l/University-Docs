---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

Boolean Logic is the logic system that deals in only two outputs, True and False, as such, it is a great representation of Digital and Binary, and the ways to manipulate them, a Boolean Statement can be represented as such:

$$
F = A\cdot B+\bar{C}
$$

Where:
- $A$, $B$, $C$ and $F$ are variables that may be True or False
- $+$ represents the [[OR Operator]]
- $\cdot$  represents the [[AND Operator]]
- $\bar{X}$  represents the [[NOT Operator]]

The order in which operations are solved is from left to right, unless there are parenthesis, in which case, you solve the parenthesis first, much like standard algebra.

# Axioms

## Closure

The output of any Boolean statement is always within the set ${0,1}$

## Identities

The OR Identity is a 0, while the AND Identity is a 1

$$
\displaylines{
A+0=A \\
A\cdot1=A
}
$$


# Theorems

