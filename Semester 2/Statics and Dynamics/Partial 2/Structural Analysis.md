---
tags: WIP
---
# Description


Structural analysis are applied to [[Truss]], they are designed to support weight and are stationary, therefore, they must be [[Statics]].


# Method

> [!Note] Note
> All trusses must be in equilibrium, therefore, all nodes must be in equilibrium.

To analyze the equilibrium of a truss, we must make a [[Free Body Diagram]] of each node, to find out which forces act upon which nodes.

For each node in a 2D system, all forces are coplanar or concurrent.

To utilize the node method, we must always start in a node with at least one known force and at most two free parameters.

To determine the direction of a force, there is two methods to determine it:
- By Inspection
	- By using common sense, one can determine whether a force is compressive or tensive, later, one can apply the static equations
- By Deduction
	- Assume that the forces that area acting upon a node are tensive, then evaluate as such, if a sign ends up negative, that force was compressive.

## Step-by-Step Process
1. Create a free-body diagram for the truss
2. Use one of the previos methods to find the direction of forces
3. Orient the diagram and use the equilibrium formulas to solve for one node
4. Once one node is solved, using those results, cascade the results