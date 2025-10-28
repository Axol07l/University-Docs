---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

A coordinate system is the way that we write coordinates for a CNC machine, there are two main ways to write movements:

- [[Absolute Coordinates]]
- [[Incremental Coordinates]]

Three main types of coordinates:

- Machine Coordinates (MKS), where we have coordinates in reference to the machines $(0,0)$
- Piece Coordinates (BKS), where we have coordinates in reference to the point in the piece which we deem $(0,0)$
- Work Coordinates (WKS), the point relative to the Piece coordinates, from which we do actual work

Two main type of origins:

- Piece Origin (BNS), the point which we deem to be the $(0,0)$ of our piece
- Work Origin (ENS), the point where we begin machining, which we deem to be $(0,0)$



