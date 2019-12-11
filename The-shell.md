### What is Shell?
An operating system like Windows, Linux, or Mac OS is a special kind of program. Since human beings aren't digital, they need an interface to interact with the operating system. Before computers had graphical displays, though, people typed instructions into a program called a **command-line shell**. Each time a command is entered, the shell runs some other programs, prints their output in human-readable form, and then displays a prompt to signal that it's ready to accept the next command. 

### Basic Commend
- `pwd`: prints the absolute path of your current working directory
- `ls`: list files; `ls -R`: list everything below a directory
- `..`: the directory above the one I'm currently in. `cd ..`: move to parent directory
- `.`: the current directory, so `ls` and `ls .` are same, and `cd .` has no effect. 
- `~`: your home directory
- `cd ~`: take you home; `ls ~`: list the contents of your home directory


### `cp` copy file
```
$ cp original.txt duplicate.txt
```
creates a copy of original.txt called duplicate.txt. If there already was a file called duplicate.txt, it is overwritten.

If the last parameter to cp is an existing directory, then a command like:
```
$ ls
backup  bin  course.txt  people  seasonal
$ cp seasonal/autumn.csv seasonal/winter.csv backup
```
result
```
$ ls
backup  bin  course.txt  people  seasonal
$ cd backup
$ ls
autumn.csv  winter.csv
```

### `mv` move and rename file
- Move file

Moves the files `autumn.csv` and `winter.csv` from the current working directory up one level to its parent directory (because `..` always refers to the directory above your current location)
```
mv autumn.csv winter.csv ..
```

- Rename file

The file `course.txt` in the current working directory is "moved" to the file `old-course.txt`. **Overwritten**: If you already have a file called old-course.txt, then the command shown above will replace it with whatever is in course.txt
```
mv course.txt old-course.txt
```

### `rm` delete files
removes both `thesis.txt` and `backup/thesis-2017-08.txt`
```
rm thesis.txt backup/thesis-2017-08.txt
```
##### Remove directories
If you try to rm a directory, the shell prints an error message telling you it can't do that, primarily to stop you from accidentally deleting an entire directory full of work. Instead, you can use a separate command called `rmdir`. For added safety, it only works when the directory is empty, so you must delete the files in a directory before you delete the directory. (Experienced users can use the `-r` option to `rm` to get the same effect; we will discuss command options in the next chapter.)

### `cat` view file's contents
- `less`: page the output<br/>
When you `less` a file, one page is displayed at a time; you can press spacebar to page down or type `q` to quit. <br/>
### `head` look at the start of a file 
A quick way to figure out what it contains is to look at the first **10** rows. <br/>
```
head seasonal/summer.csv
```
Display given number of rows by _**command-line flag**_: `-n`
```
head -n 3 seasonal/summer.csv
```
The above line with only display the first three lines.

***
## Use commend line for C language
### `cat`
We can use `cat` to send standard input to a file. We will use '>' to redirect its output to a file:
```
`$ cat > myprog.c`<br/>
`#include <stdio.h>`<br/>
`int main() {printf("Hi!");return 0;}`
```
Press `CTRL-D` when finished.

### `perl`
`perl` makes this very easy to edit files in place. Just remember 'perl pie'<br/>
```
$ perl -pi -e '<some replacement regular expression>' <file or files>
```
The pattern above is used for running an inline replacement using regular expressions. Given the -pi -e flags, this pattern is sometimes called "perl pie".

_**Example 1**_ <br/>
Replaces MY_NAME with Matt in any files in the current directory that end with the txt extension:
```
$ perl -pi -e 's/MY_NAME/Matt/g' ./*.txt
```
Here's one of the text files before the above command is executed:
```
Hello, my name is MY_NAME. Have a nice day.
```
After running the Perl command, the above file looks like this:
```
Hello, my name is Matt. Have a nice day.
```
_**Example 2**_ <br/>
Suppose we want to change the sequence "Hi" to "Bye" in all .c files in the current directory. Then we can write a simple substitution pattern that will be executed on each line at time in all files:
```
$ perl -p -i -e 's/Hi/Bye/' *.c
```
### `!!`
To re-run the last command just type `!!` and press `return`

### `gcc` and `&&`
- `GCC` stands for GNU Compiler Collections which is used to compile mainly C and C++ language.
- `&&` runs the second command on the line when the first command comes back successfully
```
$ gcc program.c && ./a.out
```