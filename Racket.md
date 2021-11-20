# Racket Journal

As described in Prabhakar Ragde's document titled [Teach Yourself Racket](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/), "Racket is a modern functional programming language, a dialect of Lisp and Scheme, good for exploration of ideas and rapid prototyping". Racket code can be compiled using tools like raco or [make](https://www.gnu.org/software/make/) which generate their own bytecode, similar to other programming languages like C. Considering this, Racket is still considered a scripting language as its tools come with a handy interactive command line that allows Racket expressions to be executed on the fly. As mentioned by Prabhakar Ragde's document, Racket is a modern functional programming language. Programming languages that employ the functional programming paradigm are less popular when compared to other paradigms, such as object-oriented programming. These functional programming languages, such as Racket, come with many benefits that any experienced programmer would love, but also many drawbacks that could be intimidating to new programmers. This document intends to detail these benefits and drawbacks of Racket as I learn my first ever functional programming language.

## Functional Programing Paradigm
Within the introduction to this document, it was explained that Racket is considered to be a [Functional Programming Language](https://en.wikipedia.org/wiki/Functional_programming). But what does that mean? Functional programming is yet another paradigm within programming that places the emphasis on functions and subroutines within your program. Functions can have names tied to them, be passed as parameters, and even returned. Many popular programming languages, such as C++, C#, Java, and Go, support certain elements of functional programming while also entertaining other programming paradigms. Racket falls within a category separate from those. Although Racket is considered a multi-paradigm language, Racket lays emphasis on its functional roots and that can be seen in how the code is written. Because of this, Racket may seem intimidating for many programmers. As an experienced programmer, I still encountered some hiccups when learning Racket as it was my first ever functional programming language i've learned! I believe that to become a great programmer you must be experienced in all facets of programming, therefore learning Racket has provided me enormous value since I now have a better understanding of functional programming. 

## Comments
Because Racket is a completely new programmig languages, we must start from the beginning. Comments. Comments are an essential part to any programming language that any experienced programmer understands the importance of. Comments allow for programmers to increase readability of their programs and facilitate the sharing of code among other developers. In Racket, single line comments are written with the semicolon:
```racket
; This is a single line comment in Racket!
```
Racket also allows for multi-line block comments using a combination of the pound symbol and the bitwise OR operator:
```racket
#|
    This is a block comment!
    I can write stuff on multiple lines!
    WOOOOOO
|#
```
Racket also comes with a very cool feature called S-expression comments. S-expression comments allow for complete expressions to be discarded during program execution, this is useful for debugging. S-expression comments are written with a semicolon and the pound symbol.
```racket
#; (expression to be discarded)
```
When S-expression comments say they discard expressions, what exactly qualifies as an expression in Racket? This question is addressed in the following section. 

## Expressions
A Racket program boils down to a list of expressions which perform some number of actions. This is one of the essential reasons why Racket is a functional programming language. Each expression within a Racket program is evaluated in order, and the result of each expression is printed to the console upon evaluation. As stated in [this document](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/Basics.html#%28part._.Programs__expressions__and_values%29), the simplest form of Racket expression is simply a value. 
```racket
7839    ; Integer
3/4     ; Rational
1+2i    ; Complex Number
"Hello" ; String
```
Writing values as expressions in your Racket program would simply just print the value back to the console once evaluated. More complicated expressions can be formulated in Racket using a combination of a function with its parameters within a pair of round parentheses! The simplest example of this is using mathmatical functions:
```racket
(+ 1 2)         ; Returns the sum of 1 + 2
(* 3 3)         ; Returns the product of 3 * 3
(- 3 2)         ; Returns the difference of 3 - 2
(* 2 (+ 1 3))   ; Returns the expressions 2 * (1 + 3)
```
As can be seen from above, these expressions follow the form (f x y), where f is the function and x and y are the parameters for the function. This is completely opposite to other programming languages such as Python or Javascript, which can make Racket a little tricky for newer developers. But this expression form also makes it extremely clear what the function being expressed is. This expression form is used throughout Racekt, and in the next section we can see how it is used to declare variables in Racket. 

## Variables
Similar to any other programming language, Racket allows programmers to define variables that can store values and be reused throughout the program. To define a variable in Racket, you can use the define function and pass the name of the variable and the value you want to store within the variable. 
```racket
(define name "Ethan")
(define age 20)
```
The above code snippet creates two variables called name and age and stores the values "Ethan" and 20 in them respectively. Variables can be defined to hold many of the traditional data types, such as numbers or strings. Racket also provides a list data type that is discussed in the next section. 

## Lists
As stated in the article [Learn Racket in Y Minutes ](https://learnxinyminutes.com/docs/racket/), lists in Racket are linked-list data structures made of pairs of values and end with null. Lists are declared using the following syntax:
```racket
'(1 2 3 4 5)
```
The single quotation at the start of the declaration indicates that all values within the parentheses are part of the list. Lists can also be assigned to named variables in the following ways:
```racket
(define myList '(1 2 3 4 5))
(define myList2 (list 1 2 3 4 5))
```
In the above code snippet, myList and myList2 contain the exact same elements, myList2 simply uses the ```list``` variadic constructor to create the list. As stated before, lists in Racket are linked-list data structures made of pairs. In Racket, these pairs are defined using the ```cons``` function. The ```cons``` function takes in two elements and creates a pair with them. We can then chain together these ```cons``` expressions to create larger lists!
```racket
(cons 1 (cons 2 (cons 3 (cons 4 (cons 5 null))))) ;; Same as '(1 2 3 4 5)'
```
Using ```cons``` to create lists may seem like it includes too much overhead, but it proves to be extremely useful when we make use of recursion in Racket. Specifically, when a recursive function is supposed to return a list! Lists are an essential data structure in Racket that are necessary for solving a lot of problems, therefore it is crucial to understand their possibilities if learning Racket. 

## Functions
As was mentioned in the [expressions](https://github.com/CS2613-FA2021/journal-entries-EthanG78/wiki/Racket#expressions) section of this document, functions can be executed in the following form (f x y) where f is the function, and x and y are the parameters. This is perfect for Racket defined functions, but how can a programmer define their own functions? The answer to this question lies in using the define function mentioned earleir. Due to the functional nature of Racket, functions in Racket are expressions that are given names and defined within other expressions. There are two ways in which a programmer can define a function in Racket, the first way uses the lambda keyword:
```racket
(define print-name (lambda () "Ethan"))
```
This creates a function that prints my name "Ethan" and assigns this function to the variable print-name. The second, shorthand method of defining this same function in Racket is as follows: 
```racket
(define (print-name) "Ethan")
```
This is considerably more concise and easier to read, assume this form will be use for the remainder of this document. If you wish to use parameters within your function definition, they can be included as follows:
```racket
(define (double x) (add x x))
```
This code snippet defines a function named double and takes in a parameter x. The parameter x is then used within an expression in the function to return x plus x. If a programmer wanted to call the above function in their own code, they would need to follow the (f x y) pattern similar to calling any other Racket function. 
```racket
(double 9) ;; Outputs 18
```
These are the basics of functions in Racket. Next I will cover recursion as this is an essential concept in Racket that allows programmers to create loops in their program and define more useful functions!

## Recursions 
As previously mentioned, loops in Racket are accomplished via recursion! Similar to having a loop variable that increments on every pass until it reaches a certain value, we can call a racket expression within itself over and over again as long as a certain loop variable hasn't passed the threshold we have set. Here is an example taken from [learnxinyminutes.com](https://learnxinyminutes.com/docs/racket/):
```racket
(define (loop i)
  (when (< i 10)
    (printf "i=~a\n" i)
    (loop (add1 i))))
(loop 5) ; => i=5, i=6, ...
```
The code snippet above defines a Racket function called loop that takes an integer parameter. This function will call itself, incrementing the parameter by one each time, until the parameter is equal to 10. Therefore, by calling ```(loop 5)``` the program will print ```i=5, i=6, i=7, i=8, i=9```. This is the basic structure of a loop in Racket, whatever we insert within the loop expression will be executed as many times as we ask it to be. This idea is crucial to writing complex functions that return lists of multiple items. By taking advantage of recursion, and the previously mentioned cons keyword, we can chain together recursive function calls that return list elements into a list. The below function will return a list of elements from i to 9.
```racket
(define (create-list i)
  (cond
    [(< i 10) (cons i (create-list (add1 i)))]
    [else empty]))
(create-list 5) ; '(5, 6, 7, 8, 9)'
```
The code snippet above takes advantage of combining the cons keyword and recursion to write functions that can return entire lists of elements! Recursion provides programmers with the ability to accomplish more complex tasks in Racket, therefore it is an essential part of the language. On that note, one thing that is often accompanied with recursion in Racket is the conditional statement. The create-list function defined above incorporates Racket's version of the conditional.

## Conditionals 
There is no ```if``` in racket, which is different to almost every other programming language I have ever used. Instead, they use the cond keyword along with several expressions in [square brackets]. Each expression in square brackets starts with a true or false statement that decides whether the following expression gets evaluated. This is similar to other programming languages when you write ```if (true or false statement)```. To demonstrate this, below is a simple conditional tree in Javascript:
```javascript
if (a < b)
{
    // Something
}
else if (a < c)
{
    // Something 2
}
else
{
    // Something 3
}
```
The equivalent to the above in Racket is as follows:
```racket
(cond
    [(< a b) (Something 1)]
    [(< a c) (Something 2)]
    [else (Something 3)])
```
Once you familiarize yourself with the above syntax, it is actually extremely easy to follow. I found that using the cond conditional was crucial in almost all aspects of my Racket programming, therefore it is a key part of the language. 

## Dr.Racket
Taking a step back from how Racket is written to how you write and run Racket, we find the Dr.Racket program. As taken from the [Racket documentation](https://docs.racket-lang.org/guide/intro.html), Dr.Racket is a Racket editor that is distributed with the Racket programming language. It is recommended for beginner users of the Racket language, and for that reason it was my chosen editor.  

![Dr.Racket Environment](http://www.cs.virginia.edu/~evans/cs1120-f11/images/drracket%20startup.png)  

In Dr.Racket's top text area you can edit Racket files (files with the .rkt extension) and run your programs. The bottom text area acts as an output display for your run racket programs, but also as a calculator if you want to run some single Racket expressions! One key feature of Dr.Racket is that it allows you to specify what variant of Racket you wish to use with the ```#lang``` tag. The Racket programming language comes with many different variants, so by specifying which one you wish to use in the ```#lang``` tag, Dr.Racket knows which to use on run. The normal Racket variant used is specified with ```#lang racket```, but some examples of other Racket variants include: ```#lang racket/base``` and ```#land slideshow```. The latter is very useful as it allows the Programmer to draw shapes and colors using Racket. 

## Modules
As described on [learnxinyminutes.com](https://learnxinyminutes.com/docs/racket/), Racket modules let the programmer organize code into multiple files and reusable libraries. An example of this is how modules were used in part 3 of the Racket assignment to import the required functionality to handle XML files!
```racket
(require xml)
(require xml/path)
(require rackunit)
(require explorer)
```
Programmers can define their own Racket modules by using the following expression at the top of their file:
```racket
(module test racket/base)
```
The above code snippet defines a test module based on the racket/base variant of Racket. To consume this module in another Racket program, simply use the require keyword like above!
```racket
(require 'test)
```
We use the single quote before the module name to imply that this is a local module!
