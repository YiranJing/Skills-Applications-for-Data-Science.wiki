#### Reference:
Info1112 week3

## Process
When a program is running it is called a process. i.e. A process is an active program. <br />
It is more than the program code as it includes the program counter, process stack, registers, program code etc. Compared to this, the program code is only the text section.

A process changes its **state** as it executes. This state partially depends on the current activity of a process. The different states that a process is in during its execution are new, ready, running, blocked, terminated.

A `process control block` is associated with each of the processes. It contains important information about the process it is associated with such as process state, process number, program counter, list of files and registers, CPU information, memory information etc.

### fork
The `fork()` system call is used by a process to create another process. The process that used the fork() system call is the **parent process** and process consequently created is known as the **child process**.
![fork()](https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/Parent%20and%20Child%20Process.png)
In other words, a parent process is one that creates a child process. A parent process may have multiple child processes but a child process only one parent process. 

On the success of a fork() system call, the PID of the child process is returned to the parent process and 0 is returned to the child process, on the failure of a fork() system call, -1 is returned to the parent process and a child process is not created.

We can access these system calls from Python using the “os” module:
``` python
 pid = os.fork()
if pid == 0:
     print ("\tHi! I'm the child process.")
     print ("\tsleeping for 5 seconds....")
     time.sleep(5)
     print ("\t... exit with status 99.")
     sys.exit(99)
elif pid == -1:
     print ("yikes! fork failed!")
     sys.exit(1)
else:
     print ("I'm the parent process")
     print ("waiting for child with PID", pid)
     wval = os.wait()
     print ("wait over! process ID was ")
     print (wval[0], "exit status",wval[1]>>8)
```
A child process is created as its _**parent process’s copy**_ and inherits most of its attributes. If a child process has no parent process, it was created directly by the kernel.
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


### exec
Execute a new program, replacing the current process; they do not return. On Unix, the new executable is loaded into the current process and will have the same process id as the caller.
```python
def restart_process(signum, frame):
    """
    Replaces the current process with a new process invoked
    using the same command line.
    """
    os.execl(sys.executable, sys.executable, *sys.argv)
```

