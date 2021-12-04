# Matlab Octave Journal

As described on [Matlab's official website](https://www.mathworks.com/products/matlab.html), Matlab is a programming and numeric computing platform used by millions of engineers and scientists to analyze data, develop algorithms, and create models. Matlab's versatility and application in the field of engineering has made it a first choice for myself and many of my fellow engineering classmates when it comes to rapid prototyping, visualizing data, and performing complex calculations. This language, unlike many others, has built in support for and allows for easy manipulation of complex math structures such as matrices and vectors. Matlab also comes packaged with built-in functions for visualizing and plotting data, unlike any other language I have used! For these reasons, and many more, Matlab is the language of choice for engineers and scientists, as stated above. Yet, stating that Matlab is simply a programming language would be selling it short. Matlab is a platform for development. This document, however, will focus on specific aspects of the Matlab language itself, and not what is possible through the Matlab editor and toolbox bundled in the paltform.

## How does Matlab run?
Matlab is an interpreted language, similar to Python. Matlab code is interpreted at execution time, so instead of the traditional programming loop for a compiled language like C: write code, compile, link, execute, Matlab's programming loop is: write code, execute. This makes Matlab exceptional for rapid prototyping and quickly putting ideas into code! Although this statement is true, Matlab suffers from one annoying flaw that I have noticed through use: speed. Yes it is possible to quickly write some Matlab code, execute it, and view your output, but once your program begins to grow in complexity and perform increasingly taxing computations, the execution speed of your program will suffer. I believe that you can look at this bottleneck from the point of view that it encourages a programmer to write optomized code, but it is still annoying to deal with and may trouble new developers.  


## The Language

The Matlab syntax is different compared to other languages in its own way. Although some languages like Racket or Python just have a completely different syntax when compared to Java or C++, Matlab has a different syntax because of the different features the language offers. This may be confusing at first, but it is very easy to adapt to. 

### Comments
Comments in Matlab are written using the '%' symbol. Multi-line comments are written using the percent symbol along with curly brackets like as follows:
```matlab
% This is a single like comment

%{
This is a multi
line comment!
}%
```
As with any other language, comments are crucial to readable and understandable code. Therefore, they should not be ignored in matlab, since odds are that you are writing some extremely complicated code. 

### Variables
Because Matlab is an interpreted language, there is no need to declare the type of your variable when defining it in your .m file. Below I declare a few basic variables:
```matlab
myName = "Ethan";
myAge = 20;
```
These are named containers that store the values I set them as. I can now use these variables anywhere in my Matlab program. If I wanted to print these values, I can use the ```disp``` function provided by Matlab.
```matlab
disp(myName); 	% Ethan
disp(myAge); 	% 20
```

### Expressions
Similar to other programming languages, Matlab allows the programmer to perform mathematical expressions and store the result within a variable.
```matlab
x = 10 + 5;		% x = 15
y = 4  ^ 2;		% y = 16
z = cos(pi);	% z = -1
```
These are some basic math operations that are possible within Matlab. However, due to Matlab's focused use within the domains of engineering and science, Matlab also offers some very exciting operations for its more advanced data types.

### Advanced Data Types
In my opinion, this is the most exciting part of Matlab. Long gone are the days of coding your own matrix types or having to write your own functions to perform matrix operations, Matlab comes with it ALL. The four big data structures that Matlab offers which set itself apart from other languages are: **Cells**, **Vectors**, **Structures**, and **Matrices**.  

However before explaining these data structures, we must address the, in my opinion, worst part of Matlab. Unlike every other programming language I have ever heard of, Matlab indexes its data structures **STARTING AT 1**. I find this irritating and extremely difficult, if not impossible, to get accustomed to. I still find myself getting runtime errors regarding indexing my data structures at 0. 