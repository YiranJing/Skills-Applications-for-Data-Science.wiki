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
# ‘init’ is called when want to create instance of class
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
#### Non-public function
By defining methods as non-public you're signifying to the user that the method is only to be used inside the package. We use leading underscore when naming a private funtion name such as `_tokenize` according PEP 8.

```python
from .token_utils import tokenize

class Document:
  def __init__(self, text):
    self.text = text
    # pre tokenize the document with non-public tokenize method
    self.tokens = self._tokenize()
    # pre tokenize the document with non-public count_words
    self.word_counts = self._count_words()

  def _tokenize(self):
    return tokenize(self.text)

  # non-public method to tally document's word counts with Counter
  def _count_words(self):
    return Counter(self.tokens)

# create a new document instance from datacamp_tweets
datacamp_doc = Document(datacamp_tweets)
# print the first 5 tokens from datacamp_doc
print(datacamp_doc.tokens[:5])
# print the top 5 most used words in datacamp_doc
print(datacamp_doc.word_counts.most_common(5))
```

### DRY principle and Inheritance
Modular, readable code: Don't Repeat Yourself. Thus, we need `Parent Class` and `Child Class`, which is the OOP concept of `inheritance.` with inheritance, we start with a parent class and we pass on its functionality to a class.

The child class inherits all the methods and attributes of its parent, and we are able to add additional functionality without affecting the parent class.

```python
# Import Parent Class object
from .parent_calss import ParentClass

# Create a child class with interitance
class ChildClass(ParentClass): 
     def __init__(self):
         # Call parent's __init__ method
         ParentClass.__init__(self)
         # now, self has all attrubute and methods that an instance of ParentClass has.
         
         # Add attribute unique to child class
         self.child_attribute = "I am child! "

# Create a Child Instance
child_class = ChildClass()
print(child_class.child_attribute())
```
Another example
```python
# Define a SocialMedia class that is a child of the `Document class`

class SocialMedia(Document): # donot forget (parent class)
    def __init__(self, text):
        Document.__init__(self, text)
        self.hashtag_counts = self._count_hashtags()
        self.mention_counts = self._count_mentions()
    def _count_hashtags(self):
        # Filter attribute so only words starting with '#' remain
        return filter_word_counts(self.word_counts, first_char='#')      
    def _count_mentions(self):
        # Filter attribute so only words starting with '@' remain
        return filter_word_counts(self.word_counts, first_char='@')

```
## Data classes
https://hackernoon.com/a-brief-tour-of-python-3-7-data-classes-22ee5e046517

[Difference between common class and data class](https://stackoverflow.com/questions/47955263/what-are-data-classes-and-how-are-they-different-from-common-classes)
