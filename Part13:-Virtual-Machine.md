#### Content:
1. Instructions
   - Register
1. Emulator
   - Concept
   - Bit operation
   - Building an Emulator in Python
2. Virtual Machine
3. Containers
4. Practice Questions (info1112 tutorial-w5 solutions)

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

#### Registers
One kind of memory. Special storage in the CPU, whose purpose is for the intermediate result. The processor registers are normally at the top of memory hierarchy, and provide the **fastest way** to access data (small size and small capacity). **`'Index' Registers`**  is a special registers that contain addresses or offsets used when fetching a value from memory. This makes moving through strings and lists of things easier.

***

## Emulator
We can also write a program that reads the binary instructions, works out what they mean and then carries out the instruction. This type of program is called an Emulator or Virtual Machine, because it emulates the instructions, pretending to be a real CPU.

<img src="https://github.com/YiranJing/SoftwareEngineering-IndustryApplications-for-Data-Science/blob/master/image/Screen%20Shot%202020-01-04%20at%201.59.22%20pm.png" width="700" height="300" />

An emulator reads each instruction as a binary number and breaks it down into the key parts. and it can do logical operations: shift operation, OR, AND

### Bit operation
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
```
0 & 0 =0 
0 & 1 =0 
1 & 0 =0 
1 & 1 =1
```

For example, `0110` means add. `0100` means address 4. `1000` means address 8. `1100` means address 12.  Thus, 0110010010001100 means that add the integer in address 4 to the integer in address 8 and store the result at address 12. 
- Work out the operation code
```
0110010010001100 >> 12 = 0000000000000110
```

- Find the first address operand<br />
We can extract the code using a shift operation + the AND logical operation.
```
# step 1
0110010010001100 >> 8 = 0000000001100100 
# Note we still have the operation code part, so we need AND operation

# step 2
0000000001100100 & 0b0000000000001111  = 0000000000000100
``` 
`b` means bit mask. The second number can be thought of as a **mask** that allows bits through wherever the mask has a one.
 
### Building an Emulator in Python
```python
memory = [0] * 16
pc = 0

while True:
	inst = memory[pc]
	opcode = inst >> 12  # Work out the operation code
	print(f"opcode is {opcode}")
	
	address1 = (inst >> 8)& 0b1111
	address2 = (inst >> 4)& 0b1111
	result_address = inst & 0b1111
	print(f"address1 {address1}")
	print(f"address2 {address2}")
	print(f"result_address {result_address}")
	if opcode == 0b0110:
		memory[result_address] = memory[address1] + memory[address2]
		print('ADD executed')
	elif opcode == 0b0111:
                memory[result_address] = memory[address1] - memory[address2]
		print('SUB executed')
	elif opcode == 0b0000:
		print('Program STOP')
		break
	pc += 1
```

### From Emulator to Virtual Machines
Emulators generally emulate all the instructions and registers of a CPU. But if they also emulate all the system aspects such as memory management and I/O then we usually call them Virtual Machines.

***
## Virtual Machines
Virtual machines are software computers that provide the same functionality as physical computers. Like physical computers, they run applications and an operating system. However, virtual machines are computer files that run on a physical computer and behave like a physical computer.

VMs are very complete emulations and are capable of running complete operating systems in the emulator. This means you can run another operating system (eg Linux) on your Windows machine by running it in a virtual machine. But Virtual machines are less efficient and run slower than a physical computer. It is possible to speed up the emulator code by writing in a low level language (like C language).

### Why use a Virtual Machine ?
- it allows you to run a different operating system or a different version of an operating system
- allows you to run older software
- allows you to test software in a different environment
- allows many small systems to simultaneously run on a single large machine
  - cloud providers use VMs extensively


***

## containers 


***
## Practice Questions (Tutorial W5 info1112)

#### Byte and hexadecimal convert to integer python
```python
# default: int(x=0, base=10) 

# byte
print("For 1010, int is:", int('1010', 2)) # 10
print("For 0b1010, int is:", int('0b1010', 2)) # 10

# hexadecimal
print("For A, int is:", int('A', 16)) # 10
print("For 0xA, int is:", int('0xA', 16)) # 10

'''
Another example
'''
l = ['0b0', '0b100', '0b1001100']
y = map(lambda b : int(b,2) , l)
list(y)   # [0, 4, 76]
```

### Question 1: Emulators
A hypothetical computer CPU has 
- 256 bytes of memory
   - Thus, a memory address is 8 bit, since 2^8 = 256. (0 ~ 255)
   - Memory address can store anything, includes instruction, number, etc. See Q2 below. 
- 4 register 
   - 2 bits are needed to specify a register. Since 2 bits (00, 01, 10 , 11) can include 4 choices.
- instructions (16 bits) or 2 bytes
   - starts with an Instruction Code (6 bits)
   - followed by a Register (2 bits) 
   - lastly a Memory Address (8 bits)

Thus, 

- mask that would extract the register number from an instruction
```python
register = (inst >> 8) & 0b11 
```
- mask and shift operation that would extract the operation code from an instruction
```python
opcode = (inst >> 10) & 0b111111
```
- mask and shift operation that would extract address of operand
```python
address =  inst & 0b11111111
```
`emulator.py`
```python
import sys
"""
Operation code (6 bits)
"""
CLEAR = 0 # 000000
LOAD = 1
STORE = 2
ADD = 3
SUB = 4
JUMP = 5 # 000101
JUMPZERO = 6 # 000110
SAVEPC = 7 # 000111
PRINT = 8
"""
Assume CPU has 4 registers, 256 bytes of memory
Program Counter is used to remember where I am in the memory
"""
memory = [0b0]*256 # 256 bytes of memory for code and data
registers = [0]*4 # 4 registers
pc = 0 # emulated Program Counter starts at zero
instcount = 5 # put a limit on number of instructions to prevent infinite loops


"""
Design test cases
"""
# LOAD @32 into R0
memory[0] = 0b0000010000100000
# ADD to R0 the contents of @33
memory[1] = 0b0000110100100001
# Jump to Zero if register is 2 
memory[2] = 0b0001101000001010
# Jump to address 10 
memory[3] = 0b0001011100001010 


while True: # main loop of emulator
	if instcount <= 0:
		break
	instcount = instcount - 1
	inst = memory[pc]
	print("\nInstruction is: {0:b}".format(inst))
	opcode = (inst >> 10) & 0b111111 #### extract operation code
	print("operation code in binary format: {0:b}".format(opcode))
	register = (inst >> 8) & 0b11 #### extract register address
	print('Register in binary format: {0:b}'.format(register))
	address =  inst & 0b11111111 #### extract operand address 
	print('Address in binary format: {0:b}'.format(address))
	print ("operation code is %X, register is %X, address is %X " % (opcode, register, address)) # "%x" for hexadecimal format.

	if opcode == CLEAR:
		print ("operation is CLEAR")
		registers[register] = 0
        
	# Load register: 
	elif opcode == LOAD:
		print ("operation is LOAD")
		registers[register] = memory[address] # infor from given memory address

    # Store register: 
	elif opcode == STORE:
		print ("operation is STORE")
		memory[address] = registers[register] # store register info to memory 

	elif opcode == ADD:
		print ("operation is ADD")
		registers[register] += memory[address] 

	elif opcode == SUB:
		print ("operation is SUB")
		registers[register] -= memory[address]

	elif opcode == JUMP:
		print ("operation is JUMP ⭐️")
		pc = address # jump is implemented by setting PC to operand address 
		continue

	# Jump to zero: 
	elif opcode == JUMPZERO: #JUMP if the register is zero
		print ("operation is JUMPZERO")
		# jump is implemented by setting PC to operand address
		if registers[register] == 0:
			pc = address
			continue
            
	# Save Program Counter to register: 
	elif opcode == SAVEPC:
		print ("operation is SAVEPC")
		registers[register] = pc

	#### playing around
	elif opcode == PRINT:
		print()

	pc = pc+1
	print(pc)
	if pc == len(memory):
		break
```

### Question 2: Programs for our computer
Write a simple program loader that will load a programs.
![](https://github.com/YiranJing/Skills-Applications-for-Data-Science/blob/master/image/VMQ2.png)

Based on example below, 
- Line 1-3: in `initialized memory`. [20, 30, ....]
- line 4-9: in `instructions part`. [.... 1024, 3073, 2048, ....]
- `Uninitialised memory`: store infor during running process 

```python
with open('prog.emu', 'rb') as f: 
    data = bytearray(f.read())

# print each byte of the data array out
for i, thing in enumerate(data):
    print("{}: {} = {}".format(i, bin(thing), thing)) # binary 
```
```
0: 0b10 = 2  # Initialised Memory, how many static variables need to be load in the begining
1: 0b10100 = 20 # Initialised Memory, static variable 1
2: 0b11110 = 30 # Initialised Memory, static variable 2
3: 0b100 = 4 # Instructions 1
4: 0b0 = 0 # Instructions 1
5: 0b1100 = 12 # Instructions 2
6: 0b1 = 1 # Instructions 2
7: 0b1000 = 8 # Instructions 3
8: 0b0 = 0 # Instructions 3
```
#### 1. load the static values into the memory array
`n_values` = 2 since the first byte is 2. So in next step, we will load line 1 & 2 to memory. 
```python
# initialise a memory array, with 256 position
memory = [0]*256
# 1. load the static values into the memory array
offset_static_v = 1
n_values = data[0]
for i in range(n_values):
    memory[i] = data[i+offset_static_v]
print(memory[:4])
```
```
[20, 30, 0, 0] # what stored inside memory
```
#### 2. load the instructions into the memory array
Next, read instructions into memory. 
```
00000100 00000000 = 1024  # load  info in memory[0] to register[0]
00001100 00000001  = 3078 # add  info in memory[1] to register[0]  
00001000 00000000  = 2048 # store  info in register[0] to memory[0]
```
So now, memory array = [20, 30, 1024, 3078, 2048, 0, 0, 0....]
```python
# 2. load the instructions into the memory array
n_instructions = (len(data) - 1 - n_values) // 2  # 3
instructions = []
for i,k in zip(data[(n_values+1)::2], data[(n_values+2)::2]):
    instruction = (i << 8) | k
    instructions.append(instruction)       
for i in range(len(instructions)):
    memory[i + n_values] = instructions[i]
print(memory[:7])
```
```
[20, 30, 1024, 3073, 2048, 0, 0]
```


#### 3. Execute instructions 

Lets we interpret this process first:<br />
Run instruction 1:
```
00000100 00000000 = 1024  # load  info in memory[0] to register[0]
memory = [20, 30, 1024, 3073, 2048, 0, 0 ...]
register = [20, 0, 0, 0]
```
Run instruction 2:
```
00001100 00000001  = 3078 # add  info in memory[1] to register[0]  
memory = [20, 30, 1024, 3073, 2048, 0, 0 ...]
register = [50, 0, 0, 0]
```
Run instruction 3:
```
00001000 00000000  = 2048 # store  info in register[0] to memory[0]
memory = [50, 30, 1024, 3073, 2048, 0, 0 ...]
register = [50, 0, 0, 0]
```