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

