### What is Shell?
An operating system like Windows, Linux, or Mac OS is a special kind of program. Since human beings aren't digital, they need an interface to interact with the operating system. Before computers had graphical displays, though, people typed instructions into a program called a **command-line shell**. Each time a command is entered, the shell runs some other programs, prints their output in human-readable form, and then displays a prompt to signal that it's ready to accept the next command. 

### Basic Commend
- `pwd`: prints the absolute path of your current working directory
- `ls`: list files
- `..`: the directory above the one I'm currently in. `cd ..`: move to parent directory
- `.`: the current directory, so `ls` and `ls .` are same, and `cd .` has no effect. 
- `~`: your home directory
- `cd ~`: take you home; `ls ~`: list the contents of your home directory
- `cp`: copy file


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