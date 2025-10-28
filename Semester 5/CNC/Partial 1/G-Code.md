---
tags:
  - WIP
---
> [!info]- Metadata >  
> - Created: `$= dv.current().file.ctime`  
> - Updated: `$= dv.current().file.mtime`
> - Taken From: 

G-Code is the language by which CNC devices are controlled, G-Code is standardized under the **ISO 6983-1** Norm, but first standardized as the **RS-274** Norm, each line is able to have 522 character, each line is written in the following format, where first comes the letter which denotes the code, and afterwards comes a number:

$$N - G - X - Y - Z-  T- S - F - D - M- H$$

Where these letters are the following:

- N-Code: It denotes what number of instruction we are on, on more complex instances, they denote a looping instruction
- G-Code: The core of our function, it denotes our instruction to be executed, which is a motion of our tool, in three axis devices, the $XY$, $XZ$ and $YZ$ plains are generally represented using the G-Codes 17, 18 and 19 respectively.
- X, Y and Z-Codes: They are the arguments that are passed to the G-Code function, i.e. how much our tool in a certain axis.
- T-Codes: They denote the tool bit of our machine, and is able to change the bit of the tool automatically using this function
- S-Codes: They denote the speed at which a tool spins in RPM
- F-Codes: They denote the speed at which a tool moves through space
- D-Codes: They denote a correction due to the diameter of the bit that is mounted on our tool using an arbitrary precision
- M-Codes: They denote a miscellaneous code that does various other things on our machine, such as a halt, lubrication, or other things on the machine.
- H-Codes: They denote an offset due to the length of the tool.

