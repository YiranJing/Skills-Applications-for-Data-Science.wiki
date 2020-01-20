
## Process
When a program is running it is called a process. i.e. A process is an active program. <br />

**Everything in Unix is either a file or a process**

**When we say we are running a program we are not really running the program but a copy of it which is called a process** Essentially a process is a running instance of a program. Thus there could be several processes representing the same program running in memory at the same time. 


It is more than the program code as it includes the program counter, process stack, registers, program code etc. Compared to this, the program code is only the text section.

All processes have a `parent process`, this is the process that did the `fork` system call to create the new process. Each parent has its parent and so on. The very first process in a running system has process ID of `1` and it is the `init` or `launchd` or `systemd` program.

A process changes its **state** as it executes. This state partially depends on the current activity of a process. The different states that a process is in during its execution are new, ready, running, blocked, terminated. **`terminated state`**: A process may be terminated, either from the "running" state by completing its execution or by explicitly being killed.

#### From programs to start a process
A program is stored on the persistent storage (eg disk) in a file. When a program is started, the operating system reads the file and generates a `memory image` that contains code and data. <br />
The image is read into some free memory and the associated `metadata structures` are created. <br />
Lastly, the operating system starts the process executing.
 
### `system call`: manage processes<br />
A system call is a programmatic way in which a computer program requests a service from the kernel of the operating system it is executed on. A system call is a way for programs to **interact with the operating system**. <br />
That is, System call provides the services of the operating system to the user programs via Application Program Interface(API). System calls are the only entry points into the kernel system. All programs needing resources must use system calls.
![system call](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/system_call.png)
Example Services Provided by System Calls :
- Process creation and management
- Main memory management
- File Access, Directory, and File system management

Types of System Calls : 
- Process control: end, abort, create, terminate, allocate and free memory.
- File management: create, open, close, delete, read file etc.
- Device management
- Information maintenance
- Communication

### `fork` system call

`fork()` system call is used to create child processes in a C program. fork() is used where **`parallel processing` is required in your application**. 

The `fork()` system call is used by a process to create another process. The process that used the fork() system call is the **parent process** and process consequently created is known as the **child process**.
![fork()](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/Parent%20and%20Child%20Process.png)
In other words, a parent process is one that creates a child process. A parent process may have multiple child processes but a child process only one parent process. 

Below are different values returned by `fork() system call`.
- Negative Value: creation of a child process was unsuccessful.
- Zero: Returned to the newly created child process.
- Positive value: Returned to parent or caller. The value contains process ID of newly created child process.

[Fork System Call in C](https://www.geeksforgeeks.org/fork-system-call/) 

A child process is created as its _**parent process’s copy**_ and inherits most of its attributes. If a child process has no parent process, it was created directly by the kernel.

### `wait` and `exit` system call
In a program where you use fork, you also have to use `wait()` system call. wait() system call is used to wait in the parent process for the child process to finish. To finish a child process, the `exit()` system call is used in the child process.
![example2](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/fork%20system%20call2.png)

#### fork-exec-wait pattern
A common programming pattern is to call **`fork` followed by `exec` and `wait`**. 
1. The original process calls fork, which creates a child process. 
2. The child process then uses exec to start execution of a new program. 
3. Meanwhile the parent uses wait (or waitpid) to wait for the child process to finish. See below for a complete code example.

#### environment variables meaning to parent/child
Well each process gets its own dictionary of environment variables that are copied over to the child. Meaning, if the parent changes their environment variables it won't be transferred to the child and vice versa. This is important in the fork-exec-wait trilogy if you want to exec a program with different environment variables than your parent (or any other process).

### `exec` system call
**`exec` make the child process execute another program**: Use exec after fork, then any lines of code after the exec call are replaced

Execute a new program, **replacing** the current process; they do not return. On Unix, the new executable is loaded into the current process and both processes will execute the next instruction following the fork system call. **A child process uses the same pc(program counter), same CPU registers, same open files which use in the parent process.** But it does not mean they are identical. OS allocate different data and states for these two processes, and the control flow of these processes can be different. 

A simple example: 
```python
import os
print("I'm printed once!")
pid = os.fork()
print("You see this line twice!")
```
```
$ python example.py
I'm printed once!
You see this line twice!
You see this line twice!
```
#### Calculate number of times hello is printed
```c
fork(); 
fork(); 
fork(); 
printf("hello\n"); 
```
Total Number of Processes = $2^n$, where n is number of fork system calls. So here n = 3, 2^3 = 8. (7 new child processes and one original process).
```
fork ();   // Line 1
fork ();   // Line 2
fork ();   // Line 3

       L1       // There will be 1 child process 
    /     \     // created by line 1.
  L2      L2    // There will be 2 child processes
 /  \    /  \   //  created by line 2
L3  L3  L3  L3  // There will be 4 child processes 
                // created by line 3
```

#### Another Example:
```python
# path: path to file containing the program
# arg: arguments passed to process
# env: shell environment variables passed to process
os.execle(path, arg0, arg1, ...env)
``` 
```python
import os
import time
pid = os.fork()
if pid == 0:
    print ("Hi! I'm the child process.")
    # start the process: echo command
    os.execl("/bin/echo", "echo", "This is the child") # child process
    print ("oops! It looks like exec failed")
    sys.exit(1)
elif pid == -1:
    print ("yikes! fork failed!")
    sys.exit(1)
else:
    print ("I'm the parent process and I'm waiting for the child with processID ", pid)
    wval = os.wait() # zombie state finish
    print ("wait over! process ID: ", wval[0], " exit status:", wval[1]>>8)
print ("finished.")
```
```
$ python example.py
I'm the parent process and I'm waiting for the child with processID  35
Hi! I'm the child process.
This is the child
wait over! process ID:  35  exit status: 0
```
In C:
```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

void childTask() {
  printf("Child Task \n");
}
 
void parentTask() {
  printf("parnet Task \n");
}
 
int main(void) {
  pid_t pid = fork();
 
  if(pid == 0) {
    printf("Child => PPID: %d PID: %d\n", getppid(), getpid());
	childTask();
    exit(EXIT_SUCCESS);
  }
  else if(pid > 0) {
    printf("Parent => PID: %d\n", getpid());
	parentTask();
    printf("Waiting for child process to finish.\n");
    wait(NULL); /*only wait until the child process is completed */
    printf("Child process finished.\n");
  }
  else {
    printf("Unable to create child process.\n");
  }
 
  return EXIT_SUCCESS;
}
```
- `pid`: the id of `fock`, return `0` in child process, return `child id` in parent process
- `getid()`: the own id of the current process
- `waitpid` (or `wait`): the parent process wait for the child to finish
```
$ gcc basic.c && ./a.out
Parent => PID: 85
parnet Task
Waiting for child process to finish.
Child => PPID: 85 PID: 86
Child Task
Child process finished.
```
From the example above, you can find that: In the `child calling getppid()` will give the same result as calling `getpid() in the parent`.

#### Another tricky example:
```c
#include <unistd.h>
#include <sys/types.h> 
#include <sys/wait.h>
#include <stdlib.h>
#include <stdio.h>

int main(int argc, char**argv) {
  pid_t child = fork();
  if (child == -1) return EXIT_FAILURE;
  if (child) { /* I have a child! */
    printf("I am parent process!\n");
    int status;
    waitpid(child , &status ,0);
    return EXIT_SUCCESS;

  } else { /* I am the child */
    // exec pass in arguments as arrays
    // Last arg must be a char pointer to NULL
    execl("/bin/ls", "ls","-l", (char *) NULL);

    // If we get to this line, something went wrong!
    perror("exec failed!");
  }
}
```
```
$ gcc basic.c && ./a.out
I am parent process!
total 76
-rwxr-xr-x 1 user user 16800 Dec 22 05:55 a.out
-rw-r--r-- 1 user user   608 Dec 22 05:55 basic.c
-rw-r--r-- 1 user user     0 Dec 16 21:00 output.txt
```
Note that, if remove `\n` in `printf` function of parent process, then the printed content will show at the end (i.e. after child process finish). A similar example as below: 
```python
import os
print(42, end = '')
pid = os.fork()
```
```
4242
```
but 
```python
import os
print(42)
pid = os.fork()
```
```
42
```
The reason is that the `print` line is executed only once however notice that the printed contents is not flushed to standard out (there's no newline printed, we didn't change the buffering mode). The o_utput text is therefore still in process memory_ waiting to be sent. When fork() is executed the entire process memory is duplicated including the buffer. Thus the child process starts with a non-empty output buffer which will be flushed when the program exits.

#### `file system` and `exec`
```c
#include <unistd.h>
#include <stdio.h> // puts defined here
#include <fcntl.h> // O_CREAT, O_APPEND etc. defined here

int main() {
   close(1); // close standard out
   
   // open: will use the lowest available file descriptor (i.e. 1) ; 
   // so standard out now goes to the log file.
   open("log.txt", O_RDWR | O_CREAT | O_APPEND, S_IRUSR | S_IWUSR);
   
   puts("Captain's log");
   chdir("/usr/include"); // Change the current directory to /usr/include
   execl("/bin/ls", /* Remaining items sent to ls*/ "/bin/ls", ".", (char *) NULL); // "ls ."
   perror("exec failed"); // We don't expect to get here - if we did then exec failed.
   return 0; // Not expected
}
```

#### fork bomb
A 'fork bomb' is when you attempt to create an infinite number of processes. A simple example is shown below:
```python
while(True){ fork(); }
```
Comment: System administrators don't like fork-bombs and may set upper limits on the number of processes each user can have or may revoke login rights because it creates a disturbance in the force for other users' programs. 

***

### "zombie" state
#### Good parents don't let their children become zombies!s for it
If a child process terminates and the parent is not "waiting" for it, then it enters the "zombie" state until the parent process wait.

To be more detail, a zombie process is a process that has completed execution (via the `exit` system call) but **still has an entry in the process table**: it is a process in the `Terminated state`. This occurs for the child processes, where the **entry is still needed to allow the parent process to read its child's exit status**: once the exit status is read via the wait system call, the zombie's entry is removed from the process table.

#### What would be effect of too many zombies?
Eventually there would be insufficient space in the kernel process table to create a new processes. Thus fork() would fail and could make the system difficult / impossible to use - for example just logging in requires a new process!

***

#### `ps` discover what processes are running at any one time
To count the number of processes in the system:
```
$ ps -e
```
Display more information about running processes:
```
$ ps al|more
F  UID  PID  PPID  PRI NI VSZ    RSS   WCHAN STAT TTY    TIME   COMMAND
0 1003 19208 19207 20  0   21208 4964  wait   Ss  pts/0  0:00   -bash 
```
- `UID`: owner user id
- `PID`: process id
- `PPID`: parent process id
- `PRI`: priority <br />
**User IDs**: When a process is running it has an associated User Identification number or UID. This is used in the file system to indicate the owner of a file or directory.

#### `&` Starting a parallel process
```
$ echo hello &
```
### `kill` system call