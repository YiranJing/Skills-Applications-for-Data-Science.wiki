### Content
1. Computer System
2. Shell


***
<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/bitToApplication.png" width="700" height="300" />

## Computer System
Computer System is built by a series of layers.

<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/computerSystem.png" width="300" height="250" />

- User Interface: Shell, the command line interpreter
- Operating System: Including Windows, UnixOS(maxOS, Linux),is a special kind of program

### Kernel 
Core of OS. 

<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/kernel.png" width="300" height="250" />

***

## Shell
The interface between user and Kernel. Translator between human-readable and machine. Shell is just a program.
### What is Shell?
Since human beings aren't digital, they need an interface to interact with the operating system. Before computers had graphical displays, though, people typed instructions into a program called a **command-line shell**. Each time a command is entered, the shell runs some other programs, prints their output in human-readable form, and then displays a prompt to signal that it's ready to accept the next command. 

### Terminal
A terminal is just an application that displays the output from the shell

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
```
mv seasonal/s* ~
```
move the files seasonal/spring.csv and seasonal/summer.csv to your `home` directory.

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
### `head` look start row of a file 
A quick way to figure out what it contains is to look at the first **10** rows. <br/>
```
head seasonal/summer.csv
```
Display given number of rows by _**command-line flag**_: `-n`
```
head -n 3 seasonal/summer.csv
```
The above line only display the first three lines.
```
tail -n +7 seasonal/spring.csv
```
The above line display all but(without) the first six lines.

### `cut` select columns from a file
```
cut -f 2-5,8 -d , values.csv
```
Select columns 2 through 5 and columns 8, using comma as the separator". cut uses `-f` (meaning "fields") to specify columns and `-d` (meaning "delimiter") to specify the separator. You need to specify the latter because some files may use spaces, tabs, or colons to separate columns.

The output of `first:second:third:` by 
```
cut -d : -f 2-4
```
is `second:third:`. 

### `grep` 
1. select lines containing specific values:
```
grep bicuspid seasonal/winter.csv
```
prints lines from winter.csv that contain "bicuspid"
2. search for patterns:
more common flags:
- `c`: print a count of matching lines rather than the lines themselves
- `h`: do not print the names of files when searching multiple files
- `i`: ignore case (e.g., treat "Regression" and "regression" as matches)
- `l`: print the names of files that contain matches, not the matches
- `n`: print line numbers for matching lines
- `v`: invert the match, i.e., only show lines that don't match

### Repeat commands
- press the up-arrow key
- `history` will print a list of commands you have run recently. Each one is preceded by a serial number to make it easy to re-run particular commands: just type `!55` to re-run the 55th command in your history (if you have that many).
- Re-run a command by typing an exclamation mark followed by the command's name, such as `!head` or `!cut`, which will re-run the most recent use of that command.

### `man` find out what commands do <br />
The one-line description under `NAME` tells you briefly what the command does, and the summary under `SYNOPSIS` lists all the flags it understands. Anything that is optional is shown in square brackets `[...]`, either/or is `|`, and things that can be repeated are shown by `...`

### `>` redirection 
store a command's output in a file.

### `|` combine commands
The pipe symbol tells the shell to use the output of the command on the left as the input to the command on the right.
```
cut -d , -f 1 seasonal/spring.csv | grep -v Date | head -n 10
```
1. select the first column from the spring data;
2. remove the header line containing the word "Date"; 
3. select the first 10 lines of actual data.

### `wc` word count
prints the number of `characters`, `words`, and `lines` in a file. You can make it print only one of these using `-c`, `-w`, or `-l` respectively.

### wildcards
1. `*` work on multiple files
```
cut -d , -f 1 seasonal/* 
cut -d , -f 1 seasonal/*.csv
```
2. `?` matches a single character
3. `[...]` matches any one of the characters inside the square brackets, so `201[78].txt` matches `2017.txt` or `2018.txt`
4. `{...}` matches any of the comma-separated patterns inside the curly brackets, so `{*.txt, *.csv}` matches any file whose name ends with `.txt` or `.csv`

### `sort` put data in order
- `-n` sort numerically
- `-r` sort reversely
- `-b` ignore leading blanks
- `-f` sort by case-sensitive
`Pipe` lines often use `grep` to get rid of unwanted records and then `sort` to put the remaining records in order. <br />
Select all non-tooth names from column 2, sort in descending alphabetical order:
```
cut -d , -f 2 seasonal/winter.csv | grep -v Tooth | sort -r
```
### `uniq` removes adjacent duplicated lines
`uniq -c` display unique lines with a count of how often each occurs.

list the number of lines in all of the seasonal data files; Add another command to the previous one using a pipe to remove the line containing the word "total";  find the file containing the fewest lines:
```
wc -l seasonal/*.csv | grep -v total | sort -n | head -n 1
```

## Environment variables
the shell stores information in variables. Environment variables are variables that the **system keeps for all processes to use**. 

Environment variables' names are conventionally written in **upper case**, and a few of the more commonly-used: `HOME`,`SHELL` (Which shell program is being used), `USER` User's ID. 
```
$ echo $HOME
/Users/yiranjing
$ echo $PATH
```
You can use the `getenv` and `setenv` function in C to get or set environment variables.

To get a complete list (which is quite long), you can type `set` in the shell. Use set and grep with a pipe to display the value of `HISTFILESIZE`, which determines how many old commands are stored in your command history:
```
set | grep HISTFILESIZE
```
### `echo` print a variable's value
To get the variable's value, you must put a dollar sign `$` in front of it
```
$ echo $USER
yiranjing
```
### shell variable
like a `local variable` in a programming language.
To create a shell variable, you simply assign a value to a name:
```
$ training=seasonal/summer.csv     # no space
$ echo $training
seasonal/summer.csv
head -n 1 $training       # donot forget `$`
```
### Loop
```
$ for x in 1 2 3; do echo $x; done
1
2
3
```
```
$ for filename in seasonal/*.csv; do echo $filename; done
seasonal/autumn.csv
seasonal/spring.csv
seasonal/summer.csv
seasonal/winter.csv
```
DONOT forget `$` in front of filename, which is same as 
```
$ datasets=seasonal/*.csv
$ for f in $datasets; do echo $f; done
```
Another example:
```
$ for file_var in `ls`; do
$      echo file: $file_var
$ done
file: backup
file: bin
file: course.txt
file: people
file: seasonal
```
$
Run many commands in a single loop:
```
$ for file in seasonal/*.csv; do head -n 2 $file | tail -n 1; done
```
This loop prints the second line of each data file.
##### `;` in loop to do multiple things within one loop
A loop can contain any number of commands. To tell the shell where one ends and the next begins, you must separate them with semi-colons:
```
$ for f in seasonal/*.csv; do echo $f; head -n 2 $f | tail -n 1; done
```

### if statement
```
if [ <some test> ] then program+args [else program+args] fi
```
some of the more common ones of test:
- INTEGER1 `-gt` INTEGER2: INTEGER1 is numerically greater than INTEGER2
- INTEGER1 `-eq` INTEGER2: INTEGER1 is numerically equal to INTEGER2
- INTEGER1 `-lt` INTEGER2: INTEGER1 is numerically less than INTEGER2
- `-ne` Check if they are not equal
- `-ge` Check if the LHS is greater than or equal to RHS
- `-le` Check if the LHS is less than or equal to the RHS
- `-n` STRING: The length of STRING is greater than zero
- `-z` STRING: The length of STRING is zero (ie it is empty).
We can have multiple check conditions
```
X="Dog"
if [ "$X" = "Dog" ]; then
        echo "Hi"
elif [ "$X" = "Cat"]; then
        echo "I hate cats"
else
        echo "Nevermind!"
fi
```
The `$#` counts the number of arguments being passed into the scrip
```
arguments_needed=5
if [ $# -lt arguments_needed ]; then
      echo "Not enough arguments."
fi
```
Another example:
```
if [ -n "$word" ]; then 
        echo "This word is not null!"
if [ -z "word" ]; then
        echo "The length of the string is 0!"
fi
```




### `mount` File system mounting
```
$ mount
```
Type `mount` by itself will give you a list of mounted file systems

#### shouldn't I use spaces in filenames
this causes problems when you are working in the shell, Instead, you have to quote the files' names so that the shell treats each one as a single parameter:
```
mv 'July 2017.csv' '2017 July data.csv'
```


### `shell script` save commands to re-run later
```
bash headers.sh
```
This tells the shell (which is just a program called `bash`) to run the commands contained in the file `headers.sh`, which produces the same output as running the commands directly.

Scripts **don't have to** have names ending in `.sh`
```
$ bash all-dates.sh > dates.out
```
will extract the output from date.sh to `dates.out`

#### `$@` pass filenames to scripts
For example, if `unique-lines.sh` contains `sort $@ | uniq`, when you run:
```
$ bash unique-lines.sh seasonal/summer.csv
```
the shell replaces `$@` with `seasonal/summer.csv` and processes one file
#### `$1` `$2` process a single argument
Used to refer to specific command-line parameters. For example, you can create a script called `column.sh` that selects a single column from a CSV file when the user provides the filename as the first parameter and the column as the second:
```
cut -d , -f $2 $1
```
Then run it use
```
$ bash column.sh seasonal/autumn.csv 1
```

### `chmod` sets the permissions of files or directories.
#### File's permissions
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
[Use commend line for C language](https://github.com/YiranJing/C_Language/wiki/Introduction/)
