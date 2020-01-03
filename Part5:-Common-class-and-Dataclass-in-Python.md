### Content:
1. Common Classes in python
2. DataClass in python

#### Reference:
1. [Guide to Data Classes in Python 3.7](https://realpython.com/python-data-classes/)
2. Chris' source code

***
## Python Common Classes

#### Object Oriented Programming (OOP)
OOP is a staple of Python development, and reap the benefits of modularity such as easily understood and extensible code. OOP can be utilized by writing classes.

#### Package structure
A minimal python package consistes of 2 elements: a directory and a python file named `_ _init_ _.py`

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

***

## DataClass in python
Dataclasses are python classes but are suited for storing `data objects`. **data objects** means that they store data and represent a certain data type and they can be compared to other objects of the same type.


```python
from dataclasses import dataclass
@dataclass
class Number:
 val:int 
 
one = Number(1)
one.val   # 1
```
### Initialization

```python
@dataclass
class Result:
    query: str
    real_score: float
    predicted_score: float
```
There are two difference with common class decorator:
1. No need of defining `__init__` and then assigning values to `self`
2. We defined the member attributes in advance in a much more readable fashion, along with `type hinting`.

#### Data Comparison
By default, data classes implement a `.__repr__()` method to provide a nice string representation and an .__eq__() method that can do basic object comparisons.
```python
queen_of_hearts = RegularCard('Q', 'Hearts') 
queen_of_hearts == RegularCard('Q', 'Hearts')  // data comparison
False
```
After setting order=True, instances of PlayingCard can be compared:
```python
@dataclass(order=True)
class PlayingCard:
    rank: str
    suit: str
```
```python
queen_of_hearts = PlayingCard('Q', '♡')
ace_of_spades = PlayingCard('A', '♠')
ace_of_spades > queen_of_hearts
False
```

#### Adding Methods and default values
Same as normal calss

#### More Flexible Data Classes
##### 1. list of data object
```python
from dataclasses import dataclass
from typing import List

@dataclass
class PlayingCard:
    rank: str
    suit: str
    def __str__(self): # Representation
        return f'{self.suit}{self.rank}'

@dataclass
class Deck:
    cards: List[PlayingCard]
```
```python
>>> queen_of_hearts = PlayingCard('Q', 'Hearts')
>>> ace_of_spades = PlayingCard('A', 'Spades')
>>> print(ace_of_spades)
♠A
>>> two_cards = Deck([queen_of_hearts, ace_of_spades])
Deck(cards=[PlayingCard(rank='Q', suit='Hearts'),
            PlayingCard(rank='A', suit='Spades')])
```
##### 2. Advanced Default Values
Say that you want to give a default value to the Deck. It would for example be convenient if Deck() created a regular (French) deck of 52 playing cards.
```python
RANKS = '2 3 4 5 6 7 8 9 10 J Q K A'.split()
SUITS = '♣ ♢ ♡ ♠'.split()

def make_french_deck():
    return [PlayingCard(r, s) for s in SUITS for r in RANKS]

>>> make_french_deck()
[PlayingCard(rank='2', suit='♣'), PlayingCard(rank='3', suit='♣'), ...
 PlayingCard(rank='K', suit='♠'), PlayingCard(rank='A', suit='♠')]
```
##### 3. using `field()` specifier
```python
from dataclasses import dataclass, field
from typing import List

@dataclass
class Deck:
    cards: List[PlayingCard] = field(default_factory=make_french_deck)
    
    def __repr__(self):
        cards = ', '.join(f'{c!s}' for c in self.cards)
        return f'{self.__class__.__name__}({cards})'

>>> Deck()
Deck(♣2, ♣3, ♣4, ♣5, ♣6, ♣7, ♣8, ♣9, ♣10, ♣J, ♣Q, ♣K, ♣A,
     ♢2, ♢3, ♢4, ♢5, ♢6, ♢7, ♢8, ♢9, ♢10, ♢J, ♢Q, ♢K, ♢A,
     ♡2, ♡3, ♡4, ♡5, ♡6, ♡7, ♡8, ♡9, ♡10, ♡J, ♡Q, ♡K, ♡A,
     ♠2, ♠3, ♠4, ♠5, ♠6, ♠7, ♠8, ♠9, ♠10, ♠J, ♠Q, ♠K, ♠A)
```
These are the parameters field() supports:
1. `default`: Default value of the field
2. `default_factory`: Function that returns the initial value of the field
3. `init`: Use field in .__init__() method? (Default is True.)
4. `repr`: Use field in repr of the object? (Default is True.)

#### Immutable Data Classes
```python
@dataclass(frozen=True)
class Position:
    name: str
    lon: float = 0.0
    lat: float = 0.0
```
```python
>>> pos = Position('Oslo', 10.8, 59.9)
>>> pos.name
'Oslo'
>>> pos.name = 'Stockholm'
dataclasses.FrozenInstanceError: cannot assign to field 'name'
```

#### Inheritance
```python
from dataclasses import dataclass

@dataclass
class Position:
    name: str
    lon: float = 0.0
    lat: float = 0.0

@dataclass
class Capital(Position):
    country: str = 'Unknown'
    lat: float = 40.0
```

#### Another example of using DataClass
```python
@dataclass
class Dataset:
    X_train_query: pandas.core.frame.DataFrame
    X_test_query: pandas.core.frame.DataFrame                    
    X_train: pandas.core.frame.DataFrame
    X_test: pandas.core.frame.DataFrame
    y_train: pandas.core.frame.DataFrame
    y_test: pandas.core.frame.DataFrame        


@dataclass
class Observation:
    query: str
    real_score: float
    pred_score: float

        
def split_data(features: pandas.core.frame.DataFrame, labels: pandas.core.frame.DataFrame, size=0.3) -> Dataset:
    """
    Split data up into train and validation set based on size passed in.
    """
    X_train, X_test, y_train, y_test = train_test_split(
        features, labels, test_size=size, random_state=1, shuffle=True) # seed set to 1 arbitrary.
    
    # Store query label for later on.
    X_train_query, X_test_query = X_train.pop("query"), X_test.pop("query")
    return Dataset( X_train_query, X_test_query, X_train=X_train, X_test=X_test,
                   y_train=y_train, y_test=y_test)


def train_model(dataset: pandas.core.frame.DataFrame) -> linear_model.base:
    """
    Train and fit linear regression model.
    """
    regr = linear_model.LinearRegression()
    regr.fit(dataset.X_train, dataset.y_train)
    return regr
```
