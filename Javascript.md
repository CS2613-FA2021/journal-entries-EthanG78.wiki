# Javascript Journal
As taken from [Javascript's Wikipedia page](https://en.wikipedia.org/wiki/JavaScript), Javascript "is a programming language that conforms to the ECMAScript specification". Javascript is a high-level programming language that supports event-driven, functional and imperative programming paradigms. According to Wikipedia, Javascript powers over 97% of websites on the web in some capacity, therefore it is a very valuable language to learn. This jounral document will detail specific things I have learned about the language in my time using it, and will serve as a reference for anyone trying to pickup the language.

## Variables
Javascript, like other programming languages, allows for programmers to assign values to named containers called variables. These variables hold values of different types and can be reused throughout a Javascript program. Programmers have 3 ways in which they can define a variable in Javascript: ```var```, ```let```, and ```const```. Each of these have their own uses.
```javascript
var favoriteNumber = 9;
var name;
name = "Ethan";
```
The code snippet above defines two variables using the ```var``` keyword. As can be seen, we can either assign a value to the variable when the variable is declared, or wait and assign a value to the variable after its declaration. Using the ```var``` keyword is the standard way of defining a variable in Javascript.
```javascript
let month = "October";
```
The code snippet above declares a variable named month using the ```let``` keyword and sets its value to the string "October". In this sense, declaring variables with ```let``` is identical to using ```var```, yet the ```let``` keyword has other properties to it that ```var``` does not. First of all, variables defined with ```let``` cannot be redclared.
```javascript
let age = 20;

let age = 21; // This will throw an error
```
On top of this, variables created with ```let``` have a block scope. This means that variables created inside a block, defined by {}, using the ```let``` keyword cannot be accessed outside of that block.
```javascript
{
	let year = 2021;
}
console.log(year); // This will throw an error
```
This provides a workaround to the fact that variabled declared with ```let``` cannot be redifined.
```javascript
let age = 20;
console.log(age); // Prints 20
{
	let age = 21;
	console.log(age); // Prints 21
}
console.log(age); // Prints 20
```
The final method of defining variables in Javascript consists of using the ```const``` keyword. As the name suggests, ```const``` creates a variable with a constant value that cannot be reassigned. Similar to using the ```let``` keyword, variables defined with ```const``` have block scope and cannot be redeclared.
```javascript
const e = 2.71828;
e = 3.14; // This will throw an error
```
The ```const``` keyword may also be used when decalring arrays, objects, and functions but that will be discussed in a future section.
From these three methods, Javascript gives the programmer the option to use what works best for them based on the requirements of their program and that is something that makes programming in Javascript so versatile.

## Types
As described by [w3schools](https://www.w3schools.com/js/js_datatypes.asp), Javascript types are special in that they are dynamic. This is very different when compared to other programming languages, as this means that a single variable may hold different data types at different points throughout the program!
```javascript
let name = "Ethan";
name = 20;
```
The above code snippet is completely valid. This example also demonstrates the two base types that Javascript has to offer: numbers and strings. Strings in Javascript, similar to other programming languages, are a series of characters written between single or double quotes. These characters can be indexed to access them individually. Javascript also provides various methods that can operate on strings, such as: substring(), replace(), and toUpperCase().
```javascript
let name = "Ethan";
console.log(name.length); // Prints 5
console.log(name[2]); // Prints 'h'
console.log(name.toUpperCase()); // Prints "ETHAN"
let newName = name.replace("Ethan", "Garnier");
console.log(newName); // Prints "Garnier"
```
The numbers type in Javascript represents all numeric based data. This data can be written with or without a decimal and with or without scientific notation. Javascript does not have different types for different numbers, just this single type. Under the hood, all data stored as the numbers data type is stored as 64-bit floating point numbers following the [IEEE 754 standard](https://en.wikipedia.org/wiki/IEEE_754-1985). Because numbers are stored in 64-bits, this provides integers in Javascript precision up to 15 digits. 
```javascript
let age = 20;
let pi = 3.14;
let exp = 55e-6;
let big = 999999999999999; // accurate
let arith = age + pi;
console.log(arith); // Prints 23.14
```
Javascript also provides types for boolean values, arrays, and [objects](). THIS IS A WIP

## Conditionals
Javascript provides standard support for conditional statements using the ```if``` statement and the ```switch-case``` statement. All conditional statements require parentheses around their expressions and curly brackets to separate the blocks of code. Javascript differs from Python in the fact that Python only supplies the ```if``` statement and where the syntax is different. This allows for more concise programming where the ```switch-case``` statement may be used. The ```switch-case``` statement is useful when a single expression can take on multiple different values and each value requires different behavior.
```javascript
switch(birthdayMonth)
{
	case 1:
		console.log("You were born in January!");
		break
	
	case 2:
		console.log("You were born in February!");
		break
		
	...
	
	default:
		console.log("Your birthday transcends the calendar year...");
}
```
As can be seen in the code snippet above, the ```switch-case``` statement will evaluate differently based on the value being held by the birthdayMonth variable! There is also a default case that will be evaluated if no other cases are. If a programmer attempted to recreate the above code using ```if``` statements, the code would quickly become congested:
```javascript
if (birthdayMonth == 1)
{
	console.log("You were born in January!");
}
else if (birthdayMonth == 2)
{
	console.log("You were born in February!");
}
........
else
{
	console.log("Your birthday transcends the calendar year...");
}
```
This is just an example of how Javascript supplies the programmer with tools to write concise and effective programs. In this **case** it has to do with conditionals!

## Functions
Similar to other programming languages, Javascript allows for programmers to define blocks of code, known as functions, that can be called multiple times within a program. This promotes the ideology of code reuse and makes writing programs significantly easier.
```javascript
function hello()
{
	console.log("Hello World!");
}
```
The code snippet above defines a very simple function called hello. When called, this function simply prints "Hello World!". To call, or invoke, a function from within your code simple type out the name of the function with parentheses.
```javascript
hello(); // Prints "Hello World!" 
```
The parentheses of a function are where parameters may be passed. A function may accept no parameters, or as many as you need. When a function is defined to accept parameters, these parameters can then be used within the block of code as local variables. The code snippet below demonstrates how a function may be defined to accept parameters and how a programmer should pass paramters to a function.
```javascript
function add(a, b)
{
	let sum = a + b;
	console.log(sum);
}

add(9, 10); // Prints 19
```
What if we wanted to use the summed value from the function above instead of just printing it? Well we can! Javascript functions allow for a value or piece of data to be returned from the function call.
```javascript
function returnSum(a, b)
{
	return a + b;
}

let value = returnSum(9, 10);
console.log(value); // Prints 19
```
The above code snippet defines a function titled returnSum which returns the sum of the parameters passed. We then store this value within the value variable before printing it. Programmers can take advantage of these basic function concepts in Javascript to write less code, cleaner code, and more effective code. 

## Anonymous Functions
The previous section outlined how to declare a function in Javascript using the ```function```keyword. These decalred functions were not executed immediately and needed to be invoked using the function name. This section explains how to define Javascript functions as expressions and store them in a variable for use. [W3Schools](https://www.w3schools.com/js/js_function_definition.asp) explains that these are called anonymous functions as they are functions without a name. This is because functions defined as expressions do not need names, they are called using the variable name!
```javascript
const sum = function(a, b) {return a + b};
let x = sum(9, 10); // Stores the sum of 9 + 10 in the variable x
```
These function expressions have more than one way of being defined. A concise way of writing function expressions involved using the arrow operator. [The Mozilla web docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions) describes these as arrow function expressions, a compact alternative to a traditional function expression. The below code snippet is the arrow function equivalent of the sum function expression defined above. 
```javascript
const sum = (a, b) => a + b;
let x = sum(9, 10); // Stores the sum of 9 + 10 in the variable x
```
The above code snippet can be seen as very confusing for someone who is not familiar with javascript or anonymous functions. Arrow function expressions omit the function keyword, and can omit the return keyword, and the curly brackets for single line functions. This is a very compact way to write function expressions and is extremely powerful in certain situations. Yet, arrow function expressions come with the following cavet: no binding for ```this``` or ```super``` keywords. It is for that reason that arrow function expressions should not be used for object methods. 

## Objects
Objects are a key component to Javascript. Besides primitive data types, all Javascript types are Objects. This is very similar to the Java programming language, where all data types (besides primitives) inherit from the Objects class. In Javascript, you may create variables that are of the Object data type. Objects as a variable are a sequence of name value pairs. You can create a Javascript object in the following way:
```javascript
const myCar = {brand:"Honda", color:"Silver", year:2014};
const me = {
	name:"Ethan Garnier",
	age:20,
	eye_color:"brown"
};
```
The above code snippet defines two Javascript objects. One of which is a high level description of my car, which includes the brand, color, and year. The other is a high level description of myself, which includes my name, age and eye color! This provides a very powerful tool to the programer. Using Javascript objects, the programmer may create high level definitions of real world objects within their programs! Below is an example of how Javascript objects may be used within a Javascript program.
```javascript
let currentYear = 2021;
const car = {brand:"Honda", color:"red", lastRegisteredYear:2019};
if (car.lastRegisteredYear < currentYear)
{
	register(car);
}
```
As can be seen from the above example, you can access specific key value pairs within the objects using the dot notation! In the next section, Javascript classes are explained, which are another way in which programmers can create real world abstractions within their Javascript program.

## Classes
Similar to Python, Java, C++, or any other language that supports Object Oriented Programming, Javascript allows for the creation of classes for use within programs. Classes are not an original feature however. [W3Schools](https://www.w3schools.com/js/js_classes.asp) outlines that ECMAScript2015 introduced Javascript classes, which just demonstrates how Javascript is a constantly evolving programming language. The [Mozilla Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) perfectly explains the essence of Javascript classes: "Classes are a template for creating objects". Javascript classes help the programmer define objects, which were explained in the previous section. Yet, classes are not objects. To create a Javascript class, simply create a new Javascript file and use the ```class``` keyword.
```javascript
class Person
{
	// Code related to class Person
}
```
The above code snippet creates a class called Person. All code related to this class should go between the curly brackets under the definition. The first piece of code that must be added to a class definition is a constructor method. This method allows for the programmer to instantiate class objects in another file or class. An example constructor for our Person class could be the following:
```javascript
class Person
{
	constructor(name, age)
	{
		this._name = name;
		this._age = age;
	}
}

const me = new Person("Ethan", 20);
```
Using the constructor, a new person object called 'me' can be created! Yet, we cannot access the specific elements of the class yet. For that, we must create getters and setters. This is similar to other Object Oriented Programming languages, yet Javascript has specific syntax for getter and setter methods.
```javascript
class Person
{
	constructor(name, age)
	{
		this._name = name;
		this._age = age;
	}
	
	get age()
	{
		return this._age;
	}
	
	set age(age)
	{
		this._age = age;
	}
}

const me = new Person("Ethan", 19);
if (me.age != 20)
{
	me.age = 20;
}
```
By defining methods using the ```get``` and ```set``` keywords, you can define getters and setters for your Javascript classes! This encapsulates the basic ideas around using classes as templates for objects in Javascript. 

## Node.js
Node is one of the many powerful libraries written for Javascript. Accoring to [Node's website](https://nodejs.org/en/about/), Node is an asynchronous event-driven JavaScript runtime build on [Chrome's V8 Javascript Engine](https://v8.dev/). Node is primarily intended to build scalable backend code for web applications, therefore it is very common in products that use Javascript. Below is an example 'Hello World' Node application taken from their website:
```javascript
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```
As can be seen in the example above, the 'http' package is imported into the project using the ```require``` keyword. This demonstrates another powerful tool that Node presents the programmer: the ability to import packages through the Node Package Manager (npm)! The [npm repository](https://www.npmjs.com/) of packages presents the programmer with roughly 1.3 million packages to choose from and install locally for use in their Javascript project. Example of packages that can be installed include: xmlhttprequest for accessing APIs, or JEST for writing unit tests. Another excellent use of Node is that it allows a programmer to execute Javascript code directly from their local terminal using the ```node``` command! That was the primary use of node for this assignment. To install node, vist their [download page](https://nodejs.org/en/download/) and download the proper installer based on your local machine. Once installed, simply run the following command to execute javascript code: ```node code.js``` where code.js can be any file containing Javascript! Node is a considerable extension to the already powerful tools that Javascript provides, and any serious Javascript programmer should add Node to their repertoire.

## React
Another powerful Javascript library that any serious Javascript developer should know of is React. React is a library built and maintained by Facebook that allows web ([and mobile](https://reactnative.dev/)) developers to create user interfaces. Think of Node.js as the backend code and React as the frontend code. As stated on the [React website](https://reactjs.org/), React allows programmers to build encapsulated components that manage their own state, then compose them to make complex UIs.

---
Author: Ethan Garnier
