#### Content:
1. Instructions
1. Emulator
2. Virtual Machine
3. Containers

***
### Instructions
Recall that all information can be store as bits in a computer, and we also store `program instructions` or `program code` in the memory. 

A **machine instruction** consists of **bytes** that tells the processor to perform one `machine operation`. The processor looks at machine instructions in main memory one after another, and performs one machine operation for each machine instruction. The collection of machine instruction in main memory is called a **machine language program**. That is, Machine language is a set of instructions **executed directly by a CPU.**

For example, to execute C code:
1. Translate into machine instructions (in bits)
2. Load into the main memory.
3. CPU reads instructions from memory and execute them.
For example, `0110` means add. `0100` means address 4. `1000` means address 8. `1100` means address 12.  Thus, 0110010010001100 means that add the integer in address 4 to the integer in address 8 and store the result at address 12. 

#### Registers
Special storage **in the CPU** called Registers, whose purpose is for intermediate result. The processor registers are normally at the top of memory hierarchy, and provide the **fastest way** to access data (small size and small capacity)


