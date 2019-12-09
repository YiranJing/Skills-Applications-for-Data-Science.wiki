#### Package structure
A minimal python package consistes of 2 elements: a directory and a python file named `_ _init_ _.py`



***
## Python Classes

#### Object Oriented Programming (OOP)
OOP is a staple of Python development, and reap the benefits of modularity such as easily understood and extensible code. OOP can be utilized by writing classes.
### Anatomy of a class
#### _Example:_
Located in `work_dir/my_package/_ _init_ _.py`
```python
# Define a minimal class with an attribute
class Myclass:
    """ A minimal example class 
    
    :param value: value to set as the ``attribute``
    :ivar attribute: contains the contents of ``value`` passed in init
   
    """
    # Method to create a new instance of Myclass
    def __init __(self, value):
        # Define attribute with the contents of the value param.
        self.attribute = value 
```
Work in `work_dir/my_script.py`
```python
import my_package

# Create instance of Myclass
my_instance = my_package.MyClass(value = 'class attribute value')

# Print out class attribute value
print(my_instance.attribute)
```
#### Class file structure
Suppose we completed writing the `Document` class for your package in `document.py`. <br />
working_dir <br />
├── text_analyzer <br />
│       ├── _ _init_ _.py <br />
│       ├── counter_utils.py <br />
│       ├── document.py <br />
└── my_script.py <br />
To import this class in `__init__.py`:
```python
from .document import Document
```



