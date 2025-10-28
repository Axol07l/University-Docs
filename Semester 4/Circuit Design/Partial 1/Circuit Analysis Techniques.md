---
tags:
  - WIP
---
# Mesh Analysis

In order to analyze the meshes in a circuit, we first assume a direction of current flow, as this assumption is arbitrary, by convention, we first assume that the current flows clockwise, if the current flows from negative to positive in a voltage source, it is positive, otherwise, it is negative.

For a more in-depth explanation of the procedure, consult [[Kirchhoff's Laws#Law of Voltages|Kirchhoff's Law of Voltages]].

## Supermesh

In some situations, a current source will apear in a mesh, this causes problems, since we don't know it's resistance, and any voltage drop may be incurred by it, therefore it messes up our node analysis, in order to solve this problem, we can give an unknown current to the branch containing the current source, solve the meshes using Law of Voltages, and solve the current node using Law of Currents, this is a harder method, so instead we consider the meshes that share the current source and the current source itself as a "Supermesh", Now we are able to apply the Voltage Law on the Supermesh and other meshes normally, this Supermesh is defined as a Current source with two adjacent meshes, where both meshes are grouped together. 

If we have a current source that is not shared with any other mesh of our circuit, we can effectively ignore the mesh that contains said current source, since we know that through that mesh, the current that must flow is equal to the current source.

If we have a [[Sources#Controlled Source|Controlled Current Source]] within our Supermesh, 



# Node Analysis


The point where two or more elements converge on a single point is called a node.

Suppose that we start from a node in a mesh, if we move through a components towards another node, we continue from this node through another components to another node, this process continues until we traverse through as many components we desire, if we traverse through a node more than once, the set of nodes and components through which we traversed is defined as a trajectory.

If the node from which we begin is the same as the node in where we end, the trajectory is a closed trajectory, also referred to as a mesh.

A branch is a unique trajectory in a mesh, made up of a component, and a node in each end of the component.

In this method, the sum of all currents entering and exiting through any node must be equal to 0.

For a more in-depth explanation of the procedure, consult [[Kirchhoff's Laws#Law of Currents|Kirchhoff's Law of Currents]].


## Supernode

In some situations, a voltage source will apear in a node, this causes problems, since we don't know it's resistance, and any amount of current can flow through it, therefore it messes up our node analysis, in order to solve this problem, we can give an unknown current to the branch containing the voltage source, solve the nodes using Law of Currents, and solve the voltage mesh using Law of Voltages, this is a harder method, so instead we consider the nodes that share the voltage source and the voltage source itself as a "Supernode", Now we are able to apply the Current Law on the Hypernode and other nodes normally, this hypernode is defined as a voltage source with two nodes adjacent, and is groped into a single node.


# [[Superposition Theorem]]

Within all linear circuits, we can apply the superposition theorem, this theorem states that the response of a circuit that has more than one independent source can be obtained by adding the responses made by each source independent of the other acting alone within the circuit, that is to say, we solve the circuit as if there is only one source, with voltage sources replaced with closed circuits and current sources as open circuits.


# Source Transformation

Whenever we model voltage or current sources, we generally idealize the sources, where a voltage source has zero internal resistance and a current source has an infinite internal resistance, but in reality there exists a resistance in series in the voltage source and a resistance in parallel with the voltage source, we can switch from both of these representations by applying [[Kirchhoff's Laws]] and switching a voltage source with a current source and vise versa.



## [[Thevenin's Theorem]]


Thevenin's Theorem states that we can simplify any circuit that only has resistances and a voltage source into a single voltage source and a two resistances, as such, we are able to find the value of a single variable in a simple and concise manner