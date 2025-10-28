---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

# Statement

Any circuit consisting of linear resistances and independent sources can be calculated by algebraically adding circuits with the same topology, with each circuit only having one of the sources of the original circuits


# Procedure

1. Remove all but one of the sources
2. Replace Voltage sources with closed circuits and Current Sources with Open Circuits
3. For all sources, solve the circuit with one source individually and marc the direction of current flow
4. Add the solution of the sources, respecting the direction of current flow in each one

