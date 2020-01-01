## File System

### Reference:
[File System](https://github.com/angrave/SystemProgramming/wiki/File-System%2C-Part-1%3A-Introduction)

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


### File Permissions Management in Shell 

See file permission
```
$ ls -l
```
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
Example: Let's say you are the owner of a file named `myfile`, and you want to set its permissions so that:
1. the `u`ser can `r`ead, `w`rite, and e`x`ecute it;
2. members of your `g`roup can `r`ead and e`x`ecute it; and
3. `o`thers may only `r`ead it.
```
$ chmod u=rwx,g=rx,o=r myfile
// equivalent command 
$ chmod 754 myfile
```
4 stands for "read", 2 stands for "write", 1 stands for "execute", and 0 stands for "no permission." So 7 is the combination of permissions 4+2+1 (read, write, and execute), 5 is 4+0+1 (read, no write, and execute), and 4 is 4+0+0 (read, no write, and no execute).

#### Common file permissions
1. `755`: rwx r-x r-x <br/>
user: rwx, group: r-x, others: r-x <br/>
User can read, write and execute. Group and others can only read and execute. <br/>

2. `644`: rw- r-- r-- <br/>
user: rw-, group: r--, others: r-- <br/>
User can read and write. Group and others can only read.

***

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

