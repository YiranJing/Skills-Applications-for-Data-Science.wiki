## File System

### Reference:
[File System](https://github.com/angrave/SystemProgramming/wiki/File-System%2C-Part-1%3A-Introduction)

***
### What's the file system?
A filesystem is how and where information is organized on disk. Whenever you want to access a file, the filesystem dictates how the file is read. 

Disk storage allows us to provide persistent storage. The OS abstracts this to be known as files. These files are arranged into a tree by folder/directory structure. Whenever we want to read or write to a file, we do this through system calls.

<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/computerSystem.png" width="300" height="250" />

The applications that the user interacts with are "managed" by the OS which then helps us interface with the hardware. Recall that **system call is a way for programs to interact with the operating system.** That is, the OS doesn't trust the user and doesn't give them direct access to the hardware, through system call, we can set standards on how we want these interactions to occur.

A file system contain:
- **Super block**: This block contains metadata about the filesystem, how large, last modified time, a journal, number of inodes and the first inode start, number of data block and the first data block start.
- **Inode**: This is the key abstraction. An inode is a file.
- **Disk Blocks**: These are where the data is stored. The actual contents of the file

### File
A file is just a sequence of bytes. Everything in UNIX is a file. This is a profoundly deep idea. Text files are files, directories are files, even commands like ls or pwd are just files.

#### Information do we want to store for each file
