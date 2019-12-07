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