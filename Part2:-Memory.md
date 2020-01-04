#### Reference:
1. info1112 lect w4
2. [memory layout](https://medium.com/@shoheiyokoyama/understanding-memory-layout-4ef452c2e709)
3. [](https://github.com/angrave/SystemProgramming/wiki/Virtual-Memory%2C-Part-1%3A-Introduction-to-Virtual-Memory)

### Content:
1. Memory Introduction
2. Programs in memory
3. [Memory management of C Programs](https://github.com/YiranJing/C_Language/wiki/Memory-Management)
4. Virtual Memory
5. Scheduler
6. Bit operation

***

## Memory Introduction
CPU and Memory are omputer hardwares. A simple system consists of memory + CPU + input/output devices.

CPU is for program execution, and Memory is used to stores informations(program operations/instructions and data) while a program is being executed. The computer memory is built to store `bit patterns`.

In C, the OS tends to deal with memory in `bytes` (byte = 8 bits) rather than bits so its less messy. Here, we can represent memory with [hexadecimal notation](https://medium.com/coderscorner/hexadecimal-notation-c696eb32328a). 

There are several types of memory, including: `register`, `cache`, `RAM` and `virtual memory`.

#### RAM 
Random Access Memoryis the hardware in a computing device where the operating system (OS), application programs and data in current use are kept so they can be quickly reached by the device's processor. RAM is the main memory in a computer, and it is much faster to read from and write to than other kinds of storage, such as a hard disk drive (HDD)

#### Registers
One kind of memory. Special storage **in the CPU**, whose purpose is for the intermediate result. The processor registers are normally at the top of memory hierarchy, and provide the **fastest way** to access data (small size and small capacity). **`'Index' Registers`** is a special registers that contain addresses or offsets used when fetching a value from memory. This makes moving through strings and lists of things easier.

***

## Programs in memory
<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/memory%20layout.png" width="200" height="250" /> 

Memory is divided in multiple segments. There are 4 main memory areas to concern:
- **Stack**: for **temporary** variables. This area is `Writable` but `not Executable`.
- **Heap**: for data structures. This area is `Writable` but `not Executable`.
- **Global/Static Variables**: (Contained in _static and global data_), This section is `static` in size because the amount of globals is known at compile time. There are two areas to the data usually the **IBSS** (initialized basic service set) and the **UBSS**(uninitialized). This section is `Writable` but `not Executable`.
- **Code**: The actual program instructions. What the code looks like on an `assembly level`. This contains all the instruction that the coder does. Since assembly compiles to 1's and 0's, this is where the 1's and 0's get stored.  This is the **only Executable section** of the code.

- `Stack grows down` means that every time a new variable is declared, the program moves the stack pointer down to reserve space for the variable. And there is **only a certain amount of space** to which one can write
- `Heap grows up` means that sometimes when you call `malloc` (allocate memory) that it asks the operating system to push the heap boundary upward

![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/memoryLayoutC.jpg)

**Memory Leak**: Memory leak occurs when programmers create a memory in heap and forget to delete(free) it. It’s our responsibility to free memory on the heap. The objects on the heap lead to memory leaks if they are not freed.

 
```c
#include <stdlib.h> 
/* Function with memory leak */  
void f() 
{ 
   int *ptr = (int *) malloc(sizeof(int)); // a local variable that goes out of scope at the end of the function
   /* Do some work */
   return; /* Return without freeing ptr*/
} // ptr not valid outside, no way to access malloc-ed memory, so waste memory space 

/* Function without memory leak */
void f() 
{ 
   int *ptr = (int *) malloc(sizeof(int)); 
   /* Do some work */
   free(ptr); 
   return; 
} 
```

**Dynamic Memory**: The heap is often used to allocate big amounts of memory that are supposed to exist as long as the developer wants. That said, **it’s the _developer_’s job to control the usage of the memory on the heap**. We call this Dynamic Memory.

**BSS ( Block Started by Symbol )**: `Uninitialized data segment`, often called the BSS segment. Data in this segment is initialized by the kernel to arithmetic `0` before the program starts executing. For instance, a variable declared as `static int i`; would be allocated to the BSS segment.

### `data`
The `data segment` contains initialized `global and static variables` which have a pre-defined value and can be modified. it’s divided into a `read-only` and a `read-write` space. 

`global and static variables` are variables that do not change. This is a fixed region of memory. Unlike local variables are stored in stack.

### `code`
The actual program instructions. What the code looks like on an assembly level. This contains all the instruction that the coder does. This segment is a `read-only` space.

### `stack` 
This area is devoted to storing `all information` needed by a `function call` in a program. <br />
This contains _all_ the information needed by a function call in a program, regarding `local variables`, `function arguments`, `return addresses`, and `temporary storage`. This memory is also managed by the program and **not** by the developer. Whenever we call a function, it goes onto the stack.

**Stack Pointer**: To keep track of the current memory place, there is a special processor register called Stack Pointer. 
**Extended Instruction Pointer(esp)**: tell us where wIn detail, the stack is grown downwards. 

The stack is `LIFO` ( last-in-first-out ) data structure. So as we add more things, the memory address of stack gets "lower" (From `high address` to `low address`). We have an `extended stack pointer (esp)` ask stack pointer which points to the last thing placed on top of the stack.
The operations available in the stack are:
- `push`: `Adds stuff` on top of the stack. It `decrements the stack pointer by 4` and we now have our stack pointer at a new point in memory.
- `pop`: `Pops the thing at top` and `increment the pointer by `4`. By removing it, we simply don't refer to it anymore. The bits are still there in memory but they won't be interpreted anymore and are effectively removed in that sense are currently in our program.
 
**Calling a function** is the same as **_pushing_ the called function execution onto the top of the stack**, and once that function completes, **the _results_ are returned popping the function off the stack**. The dataset pushed for a function call is named a **stack frame**, and it contains the following data:
- the _arguments_ (parameter values) passed to the routine
- the _return address_ back to the routine’s caller
- space for the _local variables_ of the routine

We can have `more than 1 function frame` existing at any moment in time if functions are calling each other. (See example below) However, _only one_ of these functions is actually running at any given time. These frames are arranged in a stack and _whatever frame is on top, this is the active frame_ and actually doing anything. Hence, when you `call` a new function, we push it on top of the `active frame`. When a function finishes its work, then it is popped off the stack and the underlying stack frame is now the stack frame. for example, to execute the following code:
```c
int main() {
  int result = getResult();
}
int getResult() {
  int num1 = getNum1();
  int num2 = getNum2();
  return num1 + num2;
}
int getNum1() {
  return 10;
}
int getNum2() {
  return 20;
}
```
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/call%20function.png)

Hence, when we call a function, the code:
1. Pushes arguments onto the stack.
2. Pushes the return address onto the stack. 
3. Jump to the function code.

In particular, what happens is that we:
1. Increment the `stack pointer`.
2. Execute the `code` which is not on the stack.
3. `Pop` `local variables` and `arguments` off the stack.
4. `Push` the `return result` onto the stack.
5. Jump to the return address (where we previously left off in the code).

Hence, at compile-time, _all local variables are known and pushed onto the stack_.

### `Heap`
`Heap`is dynamically allocated memory and what the programmer **can control**. Things stored here don't disappear unless freed by the programmer. This area commonly begins at the end of the `BSS` segment and grows upwards to higher memory addresses. 

In C, it’s managed by `malloc / new`, `free / delete`, which use the `brk` and `sbrk` system calls to adjust it’s size.

The allocation to the heap area occurs, in the following cases.
- memory size is dynamically allocated at run-time
- scope is not limited. (i.g., variables referenced from several places)
- memory size is very large.

#### Stack vs Heap
- `Stack` is used for `static memory` allocation and `Heap` for `dynamic memory` allocation, both stored in the computer's RAM.
- The **stack is faster** because all free memory is always contiguous. Unlike heap, No list needs to keep a list of all the free memory, only one pointer to the current top of the stack. <br />
To be specific, variables allocated on the stack are stored directly to the memory and access to this memory is very fast, When a function or a method calls another function which in turns calls another function etc., the execution of all those functions remains suspended until the very last function returns its value. The stack is always reserved in a LIFO order, the most recently reserved block is always the next block to be freed. This makes it really simple to keep track of the stack, freeing a block from the stack is nothing more than adjusting one pointer. <br />
Variables allocated on the heap have their memory allocated at run time and accessing this memory is a bit slower. 
and the heap size is only limited by the size of `virtual memory`. Element of the heap have `no dependencies with each other` and can always be accessed randomly at any time. You can allocate a block at any time and free it at any time. This makes it much more complex to keep track of which parts of the heap are allocated or free at any given time.
- You can use the stack if you know exactly how much data you need to allocate before compile time and it is not too big. You can use heap if you don't know exactly how much data you will need at runtime or if you need to allocate a lot of data.
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/stack-heap.png)


### Memory Mapping
The problem with this is that there are many processes in the memory at the same time. How can they all be located at address `0`?

This is achieved by hardware in the CPU that `remaps` the address space for each process when it is running. For example, if a process memory image is stored starting at real address 1000, then the kernel of the operating system can use privileged instructions to set a special register that says "all references to addresses are offset by 1000" that is, a reference to address 0 will actually refer to address 1000.

In addition, there is a register that puts an upper limit on the addresses the process can use. This prevents the process code from accessing beyond its allotted memory area.

这里缺了一张图！！！！


***
#### Without Vritual Memory:
Program address = RAM address

## Virtual Memory (redirection) 
**A more flexible way to use memory**: The simple memory mapping scheme above was the early approach to memory management and protection. Now we use a more sophisticated (and complex) scheme that involves remapping smaller `blocks of memory` called `pages`. 

![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/virtual%20memory%20map.png)

That is, there is a `translation process` between the address of a particular CPU instruction or piece of data of a process and the actual byte of physical memory ("RAM"). Memory addresses are no longer 'real'; the process runs inside virtual memory. Virtual memory not only keeps processes safe (because one process cannot directly read or modify another process's memory) it also allows the system to efficiently allocate and re-allocate portions of memory to different processes.

### page table
There is a table in the system that `contains an entry for every page of the process`. This table maps the `virtual address` of the page used by the process to the physical address in the main memory or an indication that the page is currently on mass storage. The `kernel` manages this table and moves pages to and from mass storage.

When a process requests access to data in its memory, it is the responsibility of the operating system to map the virtual address provided by the process to the physical address of the actual memory where that data is stored. 
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/virtual%20memory.png)

#### By using VM, we resolve 3 problems:
1. `Not enough memory`: we can map some program's address to disk. when we need it again, bring it to memory.
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/VM_pro1.png)
Now, VM is going to find the oldest piece of data in memory and replace it (`page out`).
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/VM_pro1_2.png)
2. `holes` in the address space. We can split program 3 memory. 
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/VM_pro2.png)
3. `keep programs secure`


[DBMS Storage Hierarchy](https://github.com/chrishyland/uni-notes/blob/master/DATA3404/DATA3404.pdf) P5-P6

**Mass Storage**: Mass storage refers to various techniques and devices for storing `large amounts` of data. Mass storage is distinct from memory (_which refers to temporary storage areas within the computer_). Unlike main memory, mass storage devices retain data even when the computer is turned off.

#### Read data from Mass Storage
Since the computer can manipulate only data that is in main memory, so if a program attempts to use memory that the page table has mapped to mass storage: `Kernel` will find the page on `disk` (stored in the **swap area**) and read it into a free part of main memory. Then setup up the page table to point to the new physical location and return to the process.

reading and writing from RAM to HDD is an expensive operation and hence should be done intelligently. The reason that secondary storage is slow is that it is physically storing data on the drive and when you are retrieving data, you need to find the physical location of the data.

[Buffer Management](https://github.com/chrishyland/uni-notes/blob/master/DATA3404/DATA3404.pdf)

#### Buffer Management
If the kernel needs to read in a page from disk and discovers there is no free physical memory available, it has to first write an existing block out to the swap area to free up the memory.
If this happens too frequently, the system will become very slow and inefficient. This is because the mass storage is much much slower than RAM and it takes a long time to position a disk and read the page into memory.

Optimizations of Virtual memory:
- **"shared memory"** means that some processes have pages that are mapped to the `same physical memory`. In this way they can either share `read-only` data, or read-only code such as library functions. Or share writable memory for sharing data (careful!).
- **"copy on write"** means that when a process `forks`, it shares physical memory pages between the processes until one or other wants to change (write) a page. At that point a `writable copy` is made.


***
- [Buffer Management](https://github.com/chrishyland/uni-notes/blob/master/DATA3404/DATA3404.pdf) Decide which packet to drop when?
- Scheduling: which packet to transmit next?

## Scheduler
On a single CPU system, only one process can execute at a time. Other processes in the memory are sleeping - waiting for some resource to become available or waiting for their turn to use the CPU. Sometimes the process can be waiting for the virtual memory system to bring in a page. Deciding which process gets to run next is called **scheduling**.

The basic idea is that the scheduler maintains an `ordered queue of processes` waiting to run. The ordering is decided with some measure of priority (Simle one is `round robin`). 

#### priority value of process
```
$ ps al
UID   PID     PPID CPU PRI NI      VSZ    RSS WCHAN  STAT   TT       TIME COMMAND
0     51424   326   0  31  0   4304648     12 -      Ss   s000    0:00.04 login 
```
The priorities range from negative integers (the highest priority) to positive numbers (the lowest priority). A normal user process starts with priority `20`. You can set the priority of one of the processes you create using the `nice` command:
```
nice -N command
```
This will add N to the priority of the command when it runs.
![](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/scheduler.png)


***
## Bit operation
```python
a = 60            # 60 = 0011 1100 
b = 13            # 13 = 0000 1101 
c = 0
"""
& And:
Operator copies a bit to the result if it exists in both operands
"""
c = a & b;        # 12 = 0000 1100

"""
| OR
copies a bit if it exists in either operand.
"""
c = a | b;        # 61 = 0011 1101 

"""
^ XOR
copies the bit if it is set in one operand but not both.
"""
c = a ^ b;        # 49 = 0011 0001

"""
~ Ones Complement
Opposite input.
"""
c = ~a;           # -61 = 1100 0011

"""
<< Left Shift
moved left by the number of bits specified by the right operand.
"""
c = a << 2;       # 240 = 1111 0000

"""
>> Right Shift
"""
c = a >> 2;       # 15 = 0000 1111

```