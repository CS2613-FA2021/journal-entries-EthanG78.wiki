# Python Journal
As taken from Python's [website](https://www.python.org/), "Python is a programming language that lets you work quickly and integrate systems more effectively". It is an interpreted language that allows for code to be exectued from directly within its interpreter window, or from a special Python script with the .py extension and ```python``` command. Python is appllicable within many domains, and therefore is an extremely useful language to learn. This jounral document will detail specific things I have learned about the language in my time using it, and will serve as a reference for anyone trying to pickup the language. 

## Variables
Python allows for programmers to assign values of different types to named variables. These variables allow programers to reuse values throughout their program  without having to retype the value every time. To declare a variable in python, simply type the name of the variable you wish to create and assign it to a value. Python supports several types of values, the most important of which are discussed in the [types section](https://github.com/CS2613-FA2021/journal-entries-EthanG78/wiki/Python#types). Variable names in Python can be a string of letters and numbers of any length, as long as the variable name starts with a letter.
```python
message = "Hello World!"
luckyNumber = 9
```
As can be seen from the code snippets above, Python does not require the type of a variable to be stated in its declaration. This differs from many other programming lanugage. Another thing to note is the lack of semicolons. Python does not require semicolons to terminate statements, and this will be seen through the code snippets in this journal.

## Types
Python comes with a number of built-in types for the programmer to use within their python program. The [Python standard library documentation](https://docs.python.org/3/library/stdtypes.html) states that "the principal built-in types are numerics, sequences, mappings, classes, instances and exceptions." Specifically focusing on built-in numeric and sequence types, we can form the foundation of basic types that any new programmer will encounter when learning python. Numeric types are as described, they represent a numeric value such as integers, floats or complex numbers.
```python
age = 20
year = 2021
temperature = 22.3
```
Sequence types are described as sequences of data. The most fundamental is the sequence of characters, also known as a string!
```python
name = "ethan"
```
Different types allow for different operations on them, which will be seen in the future. 

## Conditionals 
Python supports the traditional conditional statements found in many other programming languages. One main difference is that the Python syntax does not utilize parenthesis and requires a colon at the end of a conditional statement.
```python
if age > 9:
    print("I am older than 9!")
elif:
    print("I am younger than 9")
```
It should also be noted that instead of ```else if```, Python uses the keyword ```elif```.

## Functions
Functions in Python are separated into two parts: the function header and the function body. The function header consists of the ```def``` keyword that establishes the definition of a new Python function. This keyword is then followed by the name of the function, a set of opening and closing parentheses, and a colon. If the function takes in any parameters, these parameters can be found within the parentheses of the function header. The body of the function defines the actions that the function will perform when called, and is indicated by an indentation under the function header.
```python
def testFunc(param1, param2):
    # do something
```
The function defined above has the name testFunc and accepts two parameters named param1 and param2.

A function may be called by simply typing out the name of the function with the parameters within a pair of parentheses.
```python
testFunc(param1, param2)
```

## Classes and Inheritance
Python allows for the creation of user defined types and objects through classes. This is very similar to other object-oriented programming languages like Java or C++. Instances of these user defined types can then be created in other Python programs. To define a class, create a new Python file names myclass.py (make the name whatever you want) and include the following Python code:
```python
class myclass(object):
    # class related code
```

---
Written By: Ethan Garnier
