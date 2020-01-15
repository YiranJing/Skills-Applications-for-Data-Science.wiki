## File System

#### Reference:
- [File System](https://github.com/angrave/SystemProgramming/wiki/File-System%2C-Part-1%3A-Introduction)
- [Introduction to Handling Files in C](https://chrishyland.github.io/files_in_c/)

content:
1. Introduction of file system
2. Shell for File System
3. Permissions 
4. Virtual file systems
5. Handling Files in C
***
### What's the file system?
A filesystem is how and where information is organized on disk(c ontrols how data is stored and retrieved). Whenever you want to access a file, the filesystem dictates how the file is read. 

Disk storage allows us to provide persistent storage. The OS abstracts this to be known as files. These files are arranged into a tree by folder/directory structure. Whenever we want to read or write to a file, we do this through system calls.

<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/computerSystem.png" width="300" height="250" />

The applications that the user interacts with are "managed" by the OS which then helps us interface with the hardware. Recall that **system call is a way for programs to interact with the operating system.** That is, the OS doesn't trust the user and doesn't give them direct access to the hardware, through system call, we can set standards on how we want these interactions to occur.

A file system contain:
- **Super block**: This block contains metadata about the filesystem, how large, last modified time, a journal, number of inodes and the first inode start, number of data block and the first data block start.
- **Inode** (index node): This is the key abstraction. <br />
An inode is a file, a data structure used to represent a filesystem object, which can be one of various things including a file or a directory. Each inode stores the attributes and disk block location(s) of the filesystem object's data.
- **Disk Blocks**: These are where the data is stored. The actual contents of the file

***

### File
A file is just a sequence of bytes. Everything in UNIX is a file. This is a profoundly deep idea. Text files are files, directories are files, even commands like ls or pwd are just files.

#### Information do we want to store for each file
1. Filename
2. File size
3. Time created, last modified, last accessed
4. Permissions
5. Filepath
6. Checksum
7. File data (inode)

### inodes
The 'inode' is the file, a data structure used to represent a filesystem object, which can be one of various things including a file or a directory. The inode holds the `meta-information` (last accessed, ownership, size) and `points to the disk blocks` used to hold the file contents. **It is common to think of the file name as the 'actual' file. It's not! Instead consider the inode as the file.** and **inodes don't contain filenames--only other file metadata**.
### directory
File systems typically have directories (also called folders) which allow the user to group files into separate collections.

A directory is just a mapping of names to `inode numbers`. And a directory (like a file) is an inode (with some data - the directory name and inode contents). It just happens to be a special kind of inode. Think of the **inode as 'the file' and a directory as just a list of names with each name mapped to an inode number**

Theoretically, directories are just like actual files. The disk blocks will contain directory entries or dirents. What that means is that our disk block can look like this

| inode_num | name |
|-----------|------|
| 2043567   | hi.txt |
...

#### Hard link 
In computing, a hard link is a directory entry that associates a name with a file on a file system. 

In the example below, two hard links, named "LINK A.TXT" and "LINK B.TXT", point to the same physical data. If the file "LINK A.TXT" is opened in an editor, modified and saved, then those changes will be visible if the file "LINK B.TXT" is then opened for viewing since both filenames point to the same data

![](https://github.com/YiranJing/SoftwareEngineering-IndustryApplications-for-Data-Science/blob/master/image/hard-link.png)

Any number of hard links to the physical data may be created. To access the data, a user only needs to specify the name of any existing link; the operating system will resolve the location of the actual data.
#### POSIX
POSIX provides a small set of functions to read the filename and inode number for each entry 

***
### Shell for File System
#### find the inode number 
```
$ ls -i
```
#### [find out meta-information about a file (or directory) by C](https://github.com/angrave/SystemProgramming/wiki/File-System%2C-Part-2%3A-Files-are-inodes#so-how-do-we-implement-a-directory)
#### [list and read the contents of a directory by C](https://github.com/angrave/SystemProgramming/wiki/File-System%2C-Part-2%3A-Files-are-inodes#so-how-do-we-implement-a-directory)

#### `ln` Have the same file appear in two different places in my file system
a file name != the file, and some of those inodes may be regular file inodes, others may be directory inodes.

If we already have a file on a file system we can create another link to the same inode using the `ln` command.
```
$ ln sales_newzealand.csv sales_newzealand_copy.csv
$ ls -i sales_newzealand.csv sales_newzealand_copy.csv
```
```
12906636802 sales_newzealand.csv	12906636802 sales_newzealand_copy.csv
```
Same inode number! 

#### What happens when `rm` (remove) a file
When you remove a file (using rm or unlink in C) you are removing an inode reference from a directory. However the inode may still be referenced from other directories.

***

### File Permissions

See file permission in shell
```
$ ls -l
```
Output in the format `drwxrwxrwx`. The first character indicates the type of file type. Main values for the first character:
- (-) regular file
- (d) directory

Each file on your system has associated with it a set of permissions that are used to protect files: a file's permissions determine which users may access that file, and what type of access they have to it. There are three general classes of users:
- The user who owns the file (`User`).
- Users belonging to the file's defined ownership group (`Group`).
- Everyone else (`Other`)
In turn, for each of these classes of user, there are three types of file access:
- The ability to look at the contents of the file (`Read`). 
- The ability to change the contents of the file (`Write`). 
- The ability to run the contents of the file as a program on the system (`Execute`).
Using command line:
- `r` for read, `w` for write, and `x` for execute;
- `u` User , `g` Group, `o` Other, `a` All;
- **permissions operator**: `+` allow, `-` prohibit
- There are two ways to represent these permissions: with symbols (`alphanumeric characters`), or with `octal numbers` (the digits 0 through 7).
#### `chmod` sets the permissions of files or directories. 
short for `change the file mode bits`. Example: Let's say you are the owner of a file named `myfile`, and you want to set its permissions so that:
1. the `u`ser can `r`ead, `w`rite, and e`x`ecute it;
2. members of your `g`roup can `r`ead and e`x`ecute it; and
3. `o`thers may only `r`ead it.
```
$ chmod u=rwx,g=rx,o=r myfile
// equivalent command 
$ chmod 754 myfile

$ chmod g+rwx myfile
$ chmod go-rwx myfile
$ chmod a+r, a-w myfile
```
The base-8 ('octal') digits describe the permissions for each role: 
- 4 stands for "read"
- 2 stands for "write"
- 1 stands for "execute"
- 0 stands for "no permission." 
So 7 is the full permissions 4+2+1 (read, write, and execute), 5 is 4+0+1 (read, no write, and execute), and 4 is 4+0+0 (read, no write, and no execute).

#### Common file permissions
1. `755`: rwx r-x r-x <br/>
user: rwx, group: r-x, others: r-x <br/>
User can read, write and execute. Group and others can only read and execute. <br/>

2. `644`: rw- r-- r-- <br/>
user: rw-, group: r--, others: r-- <br/>
User can read and write. Group and others can only read.

#### Superuser/root
Superuser is a special user account used for **system administration** in OS. Regardless of the name, the superuser always has a user ID of 0.

#### `sudo` superuser do
It allows a user with proper permissions to execute a command as another user, such as the superuser. Normally (unless explicitly specified in the '/etc/fstab' file, you need root access to mount a filesystem). sudo can be used to temporarily run a command as root (provided the user has sudo privileges)

#### `chown` change ownership of a file
By default, the owner of a filesystem object is the user that created it. 
```
$ chown [options] new_owner object(s)
```
new_owner is the user name or the numeric user ID (UID) of the new owner, and object is the name of the target file, directory or link.

#### `setuid` set user ID on execution
is a special type of file permission, which are often used to allow users to run programs with temporarily elevated privileges in order to perform a specific task. 

#### Permissions sudo run as
```
$ ls -l /usr/bin/sudo
-r-s--x--x  1 root  wheel  370720  4 May  2019 /usr/bin/sudo
```
The `s` bit means execute and set-uid; the effective userid of the process will be different from the parent process. In this example it will be root.

#### Ensure only privileged users can run my code
Check the effective permissions of the user by calling geteuid(). A return value of zero means the program is running effectively as root.

`geteuid` returns the effective userid (zero if acting as root, e.g. due to the setuid flag set on a program)


***
## Virtual file systems

POSIX systems, such as Linux and Mac OSX include several virtual filesystems that are mounted (available) as part of the file-system. 

**Files inside these virtual filesystems do not exist on the disk; they are generated dynamically by the kernel when a process requests a directory listing**. 

### Linux Virtual File System
The Linux virtual file system or virtual file system generally is a layer that sits on the top of your actual file system which allows the user to access different types of file systems. **We can think of virtual file system as an interface between the kernel and the actual file system.**

Linux provides 3 main virtual filesystems: `/dev`, `/proc`, `/sys`

#### `/proc` File System (not exist in Mac OS)
A list of resources used by each process of system information. Files in the /proc directory are virtual files; therefore, proc is referred to as a virtual file system. 

There is no real file system exists on /proc, it’s a `virtual layer` that is used for dealing with the kernel functionalities. For example, to get the processor specifications, type the following command:
```
$ cat /proc/cpuinfo
$ cat /proc/cpuinfo | grep 'model'  # get specific infor
```
A file is dynamically created to show you the CPU info. That is, whenever you read a file under /proc, this invokes some code in the kernel which computes the text to read as the file content. 

#### `mount` find out what filesystems are currently available (mounted)
Using mount without any options generates a list (one filesystem per line) of mounted filesystems including `networked`, `virtual` and `local` (spinning disk / SSD-based) filesystems. 
```
mount | grep /dev  # only see lines that contain 'proc'
```
