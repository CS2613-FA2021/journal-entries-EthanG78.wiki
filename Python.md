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

## Classes
Python allows for the creation of user defined types and objects through classes. This is very similar to other object-oriented programming languages like Java or C++. Instances of these user defined types can then be created in other Python programs. To define a class, create a new Python file names myclass.py (make the name whatever you want) and include the following Python code:
```python
class myclass(object):
    # class related code
```
This creates the structure of a new Python class called myclass. To create an instance of this class in another Python file, simply do the following:
```python
test = myclass()
```
This line of code calls a special method from the myclass class. A method is a function that is associated with a class and can access/modify any of the specific class variables. The method that the line of code calls above is called the constructor. Every class has a constructor method that initializes any variables for the object and  returns an instance of that class. Below is an example constructor for the myclass object.
```python
def __init__(self, arg1, arg2, ...):
    var1 = arg1
    var2 = arg2
    ...
```
This constructor is called whenever a new object of that class is created, and can be supplied any number of arguments for use within the method. Methods are very similar to functions, except that they must be defined within the class body. This ensures the relation between the class and the method. Another key difference between class methods and functions is that invoking class methods is done differently. For example, use the myclass class we defined prevously. Say that myclass has a method called printHello() that prints "Hello World!" to the command line. To invoke this method you must do the following:
```python
test = myclass()  # test now refers to an instance of the myclass object
test.printHello() # prints "Hello World!" to the command line via myclass method
```
In the example above, ```test``` is the object that printHello is invoked on, as described in the [thinkPython textbook](https://greenteapress.com/thinkpython2/thinkpython2.pdf), also known as the 'subject'. The thinkPython textbook explains that "inside the method, the subject is assigned to the first parameter [of the method]" (pg. 158). Therefore, by convention, we set the first paramter of a method definition to a variable called ```self```, which represents the object that the method is being invoked on. The proper method definition of the printHello() method used above would therefore be:
```python
def printHello(self):
    print("Hello World!")
```
Being able to properly use classes and their methods in Python allows programmers to model real world objects and break their programs down into logical components. Another powerful use of Python's object oriented design is [inheritance](https://github.com/CS2613-FA2021/journal-entries-EthanG78/wiki/Python#inheritance), which is covered in the next section.

## Inheritance
The [thinkPython textbook](https://greenteapress.com/thinkpython2/thinkpython2.pdf) describes inheritance as: "the ability to define a new class that is a modified version of an existing class" (pg. 172). This is a very common practice within object-oriented programming and is a feature found in many other object-oriented programming languages. It is called inheritance because the new class being defined, called the child class, inherits all of the methods and variables from the existing class, called the parent. This can be extremely useful when trying to model real world objects. An easy example could be if you had a Pet class and wanted to created two other classes, Dog and Cat. Both the Dog class and Cat class would be children to the Pet class since they are both pets, but not all pets are Dogs or Cats so both the Dog and Cat class definitions can have their own Dog/Cat specific methods and variables!

Going off of the previous example, say we have a Pet class defined in Pet.py. Lets create two new child classes called Dog in Dog.py and Cat in Cat.py. To define these two classes we would use the following code:</br>
Dog.py
```python
from Pet import pet

class Dog(Pet):
    # Dog specific methods and variables
```
Cat.py
```python
from Pet import Pet

class Cat(Pet):
    # Cat specific methods and variables
```
We now have two new classes that can call any of the methods from their parent class, but can also define their own new methods for themselves! Say that the Pet class has a method called printHello() that prints "Hello World!" to the command line, then the following code is completely valid:
```python
whiskers = Cat() # instantiate a new Cat object
sam = Dog() # instantiate a new Dog object
whiskers.printHello() # prints "Hello World!" to the command line
sam.printHello() # prints "Hello World!" to the command line
```
Now, if no new constructor is specified, the child class will use the parent class's constructor when instantiated. It is very common that you want a child class to have its own constructor, but still instantiate alot of the same variables as its parent constructor. This can be done with the ```super()``` keyword. ```super()``` allows the programmer to access any of the parent class's methods. Therefore, if our Pet class instantiates the name and age of the pet in its constructor, but we wanted our Dog class to instantiate a new dogBreed variable in its constructor, we could define the Dog constructor as follows:
```python
def __init__(self, name, age, dogBreed)
    super().__init__(name, age)
    self.dogBreed = dogBreed
```
The above code snippet will call the parent class's constructor and pass to it the name and age of the Pet, then set the dogBreed of the current Dog object to whatever was passed to the Dog's constructor.
```python
freddie = Dog("Freddie", 4, "wiener")
```
Inheritance is an extremely useful feature of Python that limits rewriting code and helps the programmer model real world objects. 

---
Written By: Ethan Garnier
