### Content
1. Computer System
2. Shell
3. Bash script and control flows


***
<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/bitToApplication.png" width="700" height="300" />

## Computer System
Computer System is built by a series of layers.

<img src="https://github.com/YiranJing/Software-Engineering-for-Data-Science/blob/master/image/computerSystem.png" width="300" height="250" />

- User Interface: Shell, the command line interpreter
- Operating System: Including Windows, UnixOS(maxOS, Linux),is a special kind of program

UnixOS is made by three parts: Kernel, shell and programs

### Kernel 
Core of OS. It allocates time and memory to programs and handles the file store and communications in response to system calls (requests from programs for the kernel to do things on behalf of the program, e.g. print characters on the screen, write data to disk, etc).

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
- `mkdir`: create new directory; `mkdir -p foo/bar`: force to build parent directory first.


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
`cp -r` used to copy all subdirectories inside the directory
```
$ cp -r old_directory new_directory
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
If you try to rm a directory, the shell prints an error message telling you it can't do that, primarily to stop you from accidentally deleting an entire directory full of work. Instead, you can use a separate command called `rmdir`. For added safety, it **only works when the directory is empty**, so you must delete the files in a directory before you delete the directory. 

Experienced users can use the `-r` option to `rm` (`rm -r`) to get the same effect; we will discuss command options in the next chapter.

### `cat` view file's contents
- `less`: page the output<br/>
When you `less` a file, one page is displayed at a time; you can press spacebar to page down or type `q` to quit. 
`g` beginning of the file. `G` end of the file. 
<br/>

### `head` look start row of a file 
A quick way to figure out what it contains is to look at the first **10** rows. <br/>
```
head seasonal/summer.csv
```
Display gave number of rows by _**command-line flag**_: `-n`
```
head -n 3 seasonal/summer.csv
```
The above line only displays the first three lines.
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
3. More Examples:
```
grep  -i '^x' file  # print files begin with x and ignore case sensitive.
```


### Repeat commands
- press the up-arrow key
- `history` will print a list of commands you have run recently. Each one is preceded by a serial number to make it easy to re-run particular commands: just type `!55` to re-run the 55th command in your history (if you have that many).
- Re-run a command by typing an exclamation mark followed by the command's name, such as `!head` or `!cut`, which will re-run the most recent use of that command.

### `man` find out what commands do <br />
The one-line description under `NAME` tells you briefly what the command does, and the summary under `SYNOPSIS` lists all the flags it understands. Anything that is optional is shown in square brackets `[...]`, either/or is `|`, and things that can be repeated are shown by `...`

### `>` redirection 
store a command's output in a file. Will **overwrite** if file already exist.
`>>` will append to existing files.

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
1. `*`: 0 or more. work on multiple files
```
cut -d , -f 1 seasonal/* 
cut -d , -f 1 seasonal/*.csv
```
1. `+`: 1 or more.
2. `?`: matches 1 character
3. `[...]`: matches any 1 of the characters inside the square brackets, so `201[78].txt` matches `2017.txt` or `2018.txt`
4. `[^abc]`: matches any 1 of char except abc.
4. `{...}`: matches any of the comma-separated patterns inside the curly brackets, so `{*.txt, *.csv}` matches any file whose name ends with `.txt` or `.csv`
5. `^x`: begin with x.
6. `x$`: end with x
6. `.`: any char.
7. `*`: one or more occurrences of any character.

##### Example
```
^ZA.us # start with 'ZA', 'us' appear after Z
^[ZA]  # start with Z or A
*list* # contain substring 'list'. 
?list # exactly one char before list, and end with list.
??st* # prefixed with any two characters followed by st but ending with one or more occurrence of any character
[clst]* # starting with any of these characters [clst] and ending with one or more occurrence of any character.
rm *tar* # filenames prefixed with one or more occurrence of any character, followed by the letters tar and ending with one or more occurrence of any character will be removed.


$ grep '^[aeiou].*[aeiou]$' myfile # find all words start with a vowel, and end with a vowel
$ grep -v -i '[aeiou]' myfile # file all wrods donot contain a vowel. 
```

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

### `AWK`
By default, AWK prints all the lines that match pattern.
https://www.tutorialspoint.com/awk/awk_basic_examples.htm

截取logfile文件中含有suc的行，并且只输出最后一列，下列操作正确的是:
```
grep 'suc' logfile | awk '{print $NF}’
```
- awk $NF prints only the last column in a record
- -o 只输出文件中匹配到的部分
- {print $0} print matched lines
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

$ number=5
$ echo "This is my ${number}th pair of headphones.
```
We can also do command substitution whereby we include the output of the command in what we are working with. This can be substituted in with the `` symbols.
```
echo "There are `cat file.txt | wc -l` number of files in the file"
```

***

## Bash script
A script for a computer tells the computer what it should do or say. In the context of Bash scripts we are telling the Bash shell what it should do. Bash scripts are just `plain text files`.

### How do bash script work?
In the realm of Linux (and computers in general) we have the concept of programs and processes. A program is a blob of binary data consisting of a series of instructions for the CPU and possibly other resources (images, sound files and such) organised into a package and typically stored on your hard disk. **When we say we are running a program we are not really running the program but a copy of it which is called a process**. What we do is copy those instructions and resources from the hard disk into working memory (or RAM). We also allocate a bit of space in RAM for the process to store variables (to hold temporary working data) and a few flags to allow the operating system (OS) to manage and track the process during it's execution.


#### The Shebang (#!)
```bash
#!/bin/bash
```
Following it is the path to the interpreter (or program) that should be used to run (or interpret) the rest of the lines in the text file. (For Bash scripts it will be the path to Bash, but there are many other types of scripts and they each have their own interpreter.)

Formatting is important here. The shebang must be on the very first line of the file.

#### How to run bash script
Before we can execute a script it must have the execute permission set (for safety reasons this permission is generally not set by default). 
```
$ ./myscript.sh
bash: ./myscript.sh: Permission denied
$ ls -l myscript.sh
-rw-r--r-- 18 ryan users 4096 Feb 17 09:12 myscript.sh
$ chmod 755 myscript.sh # chmod +x myscript.sh
$ ls -l myscript.sh
-rwxr-xr-x 18 ryan users 4096 Feb 17 09:12 myscript.sh
```
#### shell script save commands to re-run later
```
bash headers.sh
```
This tells the shell (which is just a program called `bash`) to run the commands contained in the file `headers.sh`, which produces the same output as running the commands directly.

```
$ bash all-dates.sh > dates.out
```
will extract the output from date.sh to `dates.out`

### shell variable
like a `local variable` in a programming language.
To create a shell variable, you simply assign a value to a name:
```
$ training=seasonal/summer.csv     # no space
$ echo $training
seasonal/summer.csv
head -n 1 $training       # donot forget `$`
```

#### `$@` an array containing all the arguments passed into the file
It can pass filenames to scripts For example, if `unique-lines.sh` contains `sort $@ | uniq`, when you run:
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
We can also pass in arguments to our file. Note that the first argument is the name of the script.
```
ourfilename=$0
echo $ourfilename # name of file
```
- `$0` - The name of the Bash script.
- `$1 - $9` - The first 9 arguments to the Bash script. (As mentioned above.)
- `$#` - How many arguments were passed to the Bash script.
- `$@` - All the arguments supplied to the Bash script.
- `$?` - The exit status of the most recently run process.
- `$$` - The process ID of the current script.
- `$USER` - The username of the user running the script.

### Quotes
The variables only had to store a single word. When we want variables to store more complex values however, we need to make use of quotes.

When we enclose our content in quotes we are indicating to Bash that the contents should be considered as a single item. You may use single quotes ( `'` ) or double quotes ( `"` ).
- Single quotes will treat every character literally.
- Double quotes will allow you to do substitution (that is include variables within the setting of the value).
```
$ myvar='Hello World'
$ echo $myvar
Hello World
$ newvar="More $myvar"
$ echo $newvar
More Hello World
```
#### Command Substitution
Command substitution allows us to take the output of a command or program and save it as the value of a variable. To do this we place it within brackets, preceded by a $ sign.
```
myvar=$( ls /etc | wc -l )
echo There are $myvar entries in the directory /etc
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
```
for arg in "$@"; do echo "$arg"; done # inside bash script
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
### function 
#### Pass variables
```bash
#!/bin/bash
# Passing arguments to a function
print_something () {
echo Hello $1
}
print_something Mars
print_something Jupiter
```
```
$ bash arguments_example.sh
Hello Mars
Hello Jupiter
```
#### Return Values
We the keyword return to indicate a return status. 

`$?` contains the return status of the previously run command or function. A return status of 0 indicates that everything went successfully. A non zero value indicates an error occurred.
```bash
#!/bin/bash
# Setting a return status for a function
print_something () {
echo Hello $1
return 5
}
print_something Mars
print_something Jupiter
echo The previous function has a return value of $?
```
If all you want to do is return a number (eg. the result of a calculation) then you can consider using the return status to achieve this. It is not it's intended purpose but it will work.

One way to get around this is to use Command Substitution and have the function print the result (and only the result).
```bash
#!/bin/bash
# Setting a return value to a function
lines_in_file () {
cat $1 | wc -l
}
num_lines=$( lines_in_file $1 )
echo The file $1 has $num_lines lines in it.
```
```
$ cat myfile.txt
Tomato
Lettuce
Capsicum
$ ./return_hack.sh myfile.txt
The file myfile.txt has 3 lines in it.
```

### `mount` File system mounting
Mounting a filesystem simply means making the particular filesystem accessible at a certain point in the Linux directory tree. 
```
$ mount
```
Type `mount` by itself will give you a list of mounted file systems

#### shouldn't I use spaces in filenames
this causes problems when you are working in the shell, Instead, you have to quote the files' names so that the shell treats each one as a single parameter:
```
mv 'July 2017.csv' '2017 July data.csv'
```




***
[Use commend line for C language](https://github.com/YiranJing/C_Language/wiki/Introduction/)
