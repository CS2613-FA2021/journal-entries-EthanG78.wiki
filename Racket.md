# Racket Journal

As described in Prabhakar Ragde's document titled [Teach Yourself Racket](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/), "Racket is a modern functional programming language, a dialect of Lisp and Scheme, good for exploration of ideas and rapid prototyping". Programming languages that employ the functional programming paradigm are less popular when compared to other paradigms, such as object-oriented programming. These functional programming languages, such as Racket, come with many benefits that any experienced programmer would love, but also many drawbacks that could be intimidating to new programmers. This document intends to detail these benefits and drawbacks of Racket as I learn my first ever functional programming language.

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
As was mentioned in the [expressions]() section of this document, functions can be executed in the following form (f x y) where f is the function, and x and y are the parameters. This is perfect for Racket defined functions, but how can a programmer define their own functions? The answer to this question lies in using the define function mentioned earleir. Due to the functional nature of Racket, functions in racket are expressions that are given names and defined within other expressions. There are two ways in which a programmer can define a function in Racket, the first way uses the lambda keyword:
```racket
(define print-name (lambda () "Ethan"))
```
The code snippet above creates a function that prints my name "Ethan" and assigns this function to the variable print-name. The second, shorthand method of defining this same function in Racket is as follows: 
```racket
(define (print-name) "Ethan")
```
