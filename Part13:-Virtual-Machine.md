#### Content:
1. Instructions
1. Emulator
2. Virtual Machine
3. Containers

***
## Instructions
Recall that all information can be stored as bits in a computer, and we also store `program instructions` or `program code` in the memory. 

A **machine instruction** consists of **bytes** that tells the processor to perform one `machine operation`. The processor looks at machine instructions in main memory one after another, and performs one machine operation for each machine instruction. The collection of machine instruction in main memory is called a **machine language program**. That is, Machine language is a set of instructions **executed directly by a CPU.**

Program instructions are stored in memory and executed by the CPU and may read/write data from external devices such as keyboard and screen. For example, to execute C code:
1. Translate into machine instructions (in bits)
2. Load into the main memory.
3. CPU reads instructions from memory and execute them.
For example, `0110` means add. `0100` means address 4. `1000` means address 8. `1100` means address 12.  Thus, 0110010010001100 means that add the integer in address 4 to the integer in address 8 and store the result at address 12.  
 
### Assembly language
Rather than write 0110010010001100, we use a **human-readable** shorthand called assembly language: `ADD 4, 8, 12`.

Assembly language is translated (by a program **assembler**) into the binary presentation.
<img src="https://github.com/YiranJing/SoftwareEngineering-IndustryApplications-for-Data-Science/blob/master/image/Screen%20Shot%202020-01-04%20at%201.51.14%20pm.png" width="500" height="250" />


***

## Emulator


