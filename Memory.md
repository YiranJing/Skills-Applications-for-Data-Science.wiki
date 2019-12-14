#### Reference:
1. info1112 lect w4
2. [memory layout](https://medium.com/@shoheiyokoyama/understanding-memory-layout-4ef452c2e709)
3. Chris' COMP2017 Notes 

### Content:
1. Programs in memory
2. [Memory management of C Programs](https://github.com/YiranJing/C_Language/wiki/Memory-Management)


***

### Memory Introduction
The memory refers to the computer hardware integrated circuits that store information for immediate use in a computer. The computer memory is built to store `bit patterns`. Not only data but also instructions are bit patterns stored in memory.

In C, the OS tends to deal with memory in `bytes` (byte = 8 bits) rather than bits so its less messy. Here, we can represent memory with [hexadecimal notation](https://medium.com/coderscorner/hexadecimal-notation-c696eb32328a). 

### Programs in memory
<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/memory%20layout.png" width="200" height="250" />

Memory is divided in multiple segments. There are 4 main memory areas to concern:
- **Stack**
- **Heap**: 
- **Global/Static Variables**: (Contained in _static and global data_) 
- **Code**

#### `stack` 
This area is devoted to storing `all` the data needed by a `function call` in a program. <br />
This contains _all_ the information needed by a `function call` in a program, regarding `local variables`, `function arguments`, `return addresses`, and `temporary storage`. The programmers don't actually control this. Whenever we call a function, it goes onto the stack.

The stack is `LIFO` ( last-in-first-out ) data structure: 
- `push`, which adds an element to the collection
- `pop`, which removes the _most recently_ added element
 
**Calling a function** is the same as pushing the called function execution onto the top of the stack, and once that function completes, the results are returned popping the function off the stack. The dataset pushed for function call is named a stack frame, and it contains the following data.
- the arguments (parameter values) passed to the routine
- the return address back to the routine’s caller
- space for the local variables of the routine



#### `Heap`
This is dynamically allocated memory and what the programmer can control. Things stored here don't disappear unless freed by the programmer.




#### `static and global data` and `Global/Static Variables`
The `data segment` contains initialized `global and static variables` which have a pre-defined value and can be modified. it’s divided into a read-only and a read-write space.

`global and static variables` are variables that do not change. This is a fixed region of memory.




#### `code`
The actual program instructions. What the code looks like on an assembly level. This contains all the instruction that the coder does.
