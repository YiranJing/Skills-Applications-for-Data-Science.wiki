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
