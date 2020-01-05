
### Content: 
1. Convention
2. Documentation in Python
3. Readability counts
4. Unit testing

***

### What are the conventions?
Similar with unwritten rules are known as social conventions, the world of soft engineering also has conventions for Python language: [PEP 8](https://www.python.org/dev/peps/pep-0008/)
#### Why conventions are important?
**Code is read much more often than it is written**

Readability: Convention lets us know _how to format our code to be as readable as possible_. 
- Easy to review own code
- Since we need to work team-based, it is also easy for others to understand our codes.

#### PEP 8 Tools
1. using **IDE** that flags violations as somm as we write a bad line of code.
2. pycodestyple package
- install 
```
pip install pycodestyple
```
- check
```
pycodestyple example.py
```
- Example 
```python
# Import needed package
import pycodestyle

# Create a StyleGuide instance
style_checker = pycodestyle.StyleGuide()

# Run PEP 8 check on multiple files
result = style_checker.check_files(['nay_pep8.py' , 'yay_pep8.py'])

# Print result of PEP 8 style check
print(result.messages)
```



***


## Documentation in Python
* **Comments**: _used inline to document **what** a particular line of code is doing and **why**_ <br />
The goal of comments is to make your code more readable for both yourself and collaborators.<br />
* **Docstrings**: Documentation for users. Docstrings are what python outputs whenever a user calls help on your functions and classes.
```python
def function(x):
    """High level description of function

    Additional details on function

    :param x: description of parameter x
    :return: description of return value 

    >>> # Example function usage
    The expected output of example function usage
    """
    # function code
```
_**Example**_ 
```python
def square(x):
    """Square the number x

    :param x: number to square 
    :return: x squared

    >>> square(2)
    4
    """
    # x * x is faster than x ** 2
    return x * x
```

The big difference between comments and docstrings is that comments will not be seen by your users unless they are looking into your source code. Docstrings are what python outputs whenever a user calls help on your functions and classes.

***

## Readability counts
#### Descriptive naming (Good function and variable name)
- Poor naming
``` python
def check(x, y=100):
    return x >=y
```
- Descriptive naming 
```python
def is_boilling(temp, boiling_point=100):
   return temp >= boiling_point
```
- Going overboard (maker code harder to read)
```python
def check_if_tempture_is_above_boiling_point(
    temperature_to_check,
    water_boiling_point=100):
    return temperature_to_check >= water_boiling_point
```
#### Keep it simple: refactoring
Devide big process to several small functions: each function should do eaactly one thing.

***
## Unit testing
#### Why Testing?
- confirm your code is working as intended.
- Ensure changes in one function donot break another
- Protect against changes in a dependency.

### Testing in Python
#### doctest: 
Test example in docstring <br />
Doctests are great for smaller examples, but you often cannot cover every case you want to test in a docstring
_**Example**_ 
```python
def square(x):
    """Square the number x

    :param x: number to square 
    :return: x squared

    >>> square(2)
    4
    """
    # x * x is faster than x ** 2
    return x * x

import doctest
doctest.testmod()
```

#### Pytest
User-defined cases to test on. It is good to test edge cases. <br />
To use pytest, we can use a **test directory** at the same level as our package's directory. <br />
_**Example**_
```python
import pytest
def test_file1_method1():
	x=5
	y=6
	assert x+1 == y,"test failed"
	assert x == y,"test failed because x=" + str(x) + " y=" + str(y)
```
**How pytest identifies the test files and test methods?**<br />
By default pytest only identifies the file names starting with **test_** or ending with **_test** as the test files. We can explicitly mention other filenames though (explained later). Pytest requires the test method names to start with "**test**"
```
test_login.py - valid
login_test.py - valid
testlogin.py -invalid
logintest.py -invalid
```
```
def test_file1_method1(): - valid
def testfile1_method1(): - valid
def file1_method1(): - invalid	
```
#### Pytest in line 
```python
def short_column(name : str) -> str:
    """
    Short SKU name by removing itemID
    """
    return name.split("-")[1]
assert short_column("AULS498076-Shepherds Hut") == "Shepherds Hut" # test on specific case

short_column_udf = udf(lambda name: short_column(name), StringType())
old_count = df.count()
df = df.withColumn("SKU", short_column_udf(col("SKU")))
assert df.count() == old_count, "Some error here" # test on overall dataset
```
