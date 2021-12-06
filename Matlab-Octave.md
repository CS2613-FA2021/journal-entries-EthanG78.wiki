# Matlab Octave Journal

As described on [Matlab's official website](https://www.mathworks.com/products/matlab.html), Matlab is a programming and numeric computing platform used by millions of engineers and scientists to analyze data, develop algorithms, and create models. Matlab's versatility and application in the field of engineering has made it a first choice for myself and many of my fellow engineering classmates when it comes to rapid prototyping, visualizing data, and performing complex calculations. This language, unlike many others, has built in support for and allows for easy manipulation of complex math structures such as matrices and vectors. Matlab also comes packaged with built-in functions for visualizing and plotting data, unlike any other language I have used! For these reasons, and many more, Matlab is the language of choice for engineers and scientists, as stated above. Yet, stating that Matlab is simply a programming language would be selling it short. Matlab is a platform for development. This document, however, will focus on specific aspects of the Matlab language itself, and not what is possible through the Matlab editor and toolbox bundled in the paltform.

## How does Matlab run?
Matlab is considered to be an interpreted language, similar to Python. Matlab code is interpreted at execution time using just-in-time (JIT) compilation, so instead of the traditional programming loop for a compiled language like C: write code, compile, link, execute, Matlab's programming loop is: write code, execute. This makes Matlab exceptional for rapid prototyping and quickly putting ideas into code! Although this statement is true, Matlab suffers from one annoying flaw that I have noticed through use: speed. Yes it is possible to quickly write some Matlab code, execute it, and view your output, but once your program begins to grow in complexity and perform increasingly taxing computations, the execution speed of your program will suffer. I believe that you can look at this bottleneck from the point of view that it encourages a programmer to write optomized code, but it is still annoying to deal with and may trouble new developers.  

## Matlab's programming paradigm(s)
Matlab is considered to be a multi-paradigmed language. [Matlab's wikipedia page](https://en.wikipedia.org/wiki/MATLAB) describes Matlab as following the functional, imperative, procedural, and object-oriented programming paradigms. The imperative and procedural paradigms are obvious to the programmer when using Matlab, but object-oriented programming takes more of a backseat in the language. Matlab supports the ability to create classes and define properties/methods for those classes, but this extends outside the scope for our Matlab assignment. Oftentimes these features are used to model real-world systems where Matlab is used to describe their behaviour. An example of this is a graduate student I know who is using object-oriented design in Matlab to describe the behaviour of different kinds of batteries in her research!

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
In my opinion, this is the most exciting part of Matlab. Long gone are the days of coding your own matrix types or having to write your own functions to perform matrix operations, Matlab comes with it ALL. The four big data structures that Matlab offers which set itself apart from other languages are: **Cell Array**, **Vectors**, **Structures**, and **Matrices**.  

However before explaining these data structures, we must address the, in my opinion, worst part of Matlab. Unlike every other programming language I have ever heard of, Matlab indexes its data structures **STARTING AT 1**. I find this irritating and extremely difficult, if not impossible, to get accustomed to. I still find myself getting runtime errors regarding indexing my data structures at 0. This is one of the hardest learning curves a new Matlab programmer will face. Eitherway, keep this in mind in the following code examples.  

Cell arrays are an extremely useful data structure that comes with the Matlab language. As taken from [Matlab's documentation](https://www.mathworks.com/help/matlab/ref/cell.html), a cell array is a data type with indexed data containers called cells, where each cell can contain any type of data. Having the ability to hold data of different data types in one indexable container proves to be extremely useful! Below is a code example that demonstrates how to initialize a cell array and access some of its elements:
```matlab
C = {};										% an empty 0x0 cell array
data = {'Ethan', 'Garnier', [1 2 3 4]};		% a 1x4 cell array
disp(data(1,1));							% prints {'Ethan'}
disp(data{1,2});							% prints 'Garnier'
disp(data(1,:));							% prints {'Ethan'} {'Garnier'} {[1 2 3 4]}
```
A few things to note from the code snippet above: using () brackets to index the cell array returns the elements in cell form, but using {} brackets to index the cell array returns the actual value within the cell itself. This is an important thing to note if you plan on using numerical data within a cell array to perform arithmetic, if that's the case then you need to get the actual value using {} brackets. Also, Matlab allows for programmers to use the colon while indexing values to represent 'all values' similar to Python.  

Vectors are the next important data structure found within Matlab. These are Matlab's version of arrays, but with a twist. By definition, vectors are one-dimensional matrices of values. In other programming languages, we are used to creating arrays which represent single rows, Matlab allows that but also allows the programmer to define vectors to be a single column! The code snippet below demonstrates this:
```matlab
vec1 = [1 2 3 4 5 6 7 8 9];			% Defines a row vector
disp(vec1);							% 1 2 3 4 5 6 7 8 9
vec2 = [1; 2; 3];					% Defines a column vector
disp(vec2);							% 1
									% 2
									% 3
```
Using the semi-colon withing the vector definition allows for us to define column vectors! Something very unique to Matlab.  

Structures present programmers with something familiar if they have written code in any object oriented programming language. [Matlab's documentation](https://www.mathworks.com/help/matlab/ref/struct.html) describes structures as a data type that groups related data using data containers called fields. Each field can contain any type of data. Similar to objects in Java, these fields can then be accessed using the dot operator. 
```matlab
person.name = "Ethan";		% Set the name field of structure person to "Ethan"
person.age = 20;			% Set the age field of structure person to 20
disp(person);				% 
							% name: "Ethan"
							%  age: 20
```

Matrices are the final data structures provided by Matlab that any new Matlab programmer must learn to fully harness the power of the language. In my opinion, Matlab's implementation of matrices are one of the most attractive parts of the language, as very few other languages provide this sort of support. Matrix math is integral (no pun intended) to many engineering and science fields, therefore this is a key reason why Matlab is often the programming language of choice for those fields. Matlab is literally an abbreviation for ["matrix laboratory"](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html). [Matlab's documentation](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html) actually states that "all Matlab variables are multidimensional arrays, no matter what type of data". Matrices are simply two-dimensional arrays. You can define matrices in matlab in a plethora of ways, as will be demonstrated in the code snippet below. A cool feature provided by Matlab, ontop of the large amount of matrix operations supported (i.e. transpose, invert, etc...) is the fact that there is no need to loop through these matrices when performing mathematical operations! Matlab is configured so that when you add one matrix to another, it will automatically perform the matrix addition of each element! This proves to be UNBELIEVABLY useful. The code snippet below demonstrates some of the things possible using Matlab's matrices:
```matlab
z = zeros(5,2);						% Creates a 5x2 matrix of zeros
y = [1 2 3; 4 5 6; 7 8 9]			% Creates a 3x3 matrix of values
disp(y)								%	1 2 3
									%   4 5 6
									%   7 8 9
									%
disp(y * 10);						%	10 20 30
									%	40 50 60
									%   70 80 90
```

### Conditionals & Loops
Matlab provides the same looping and conditional functionality as many other popular programming languages like Java or C++. This includes, for loops, while loops, if statements, if-else statements, and switch statements to name a few. The one key difference in Matlab is the precence of the ```end``` statement to terminate the loop or conditional. This replaces the need for curly brackets to define the scope of these conditionals and loops! The code snippet below demonstrates this:
```matlab
if (x < y)
	disp("X is less than Y!");
end

while z < 10
	z = z + 1;
end

for i = 1:5
	disp(i);
end
```
Notice that the for loop also has a different format! Instead of declaring a variable and how much to increment it by each loop, simply use the colon operator to denote that the loop variable will loop from 1 to 5.

### Plotting
Matlab provides programmers with the means to plot their data in various 2D and 3D graphics, which can be seen [here](https://www.mathworks.com/help/matlab/creating_plots/types-of-matlab-plots.html).	In my opinion this is one of Matlab's biggest strengths since performing this in other languages can be sometimes tedious. Matlab also provides programmers with the tools to modify different aspects of their graphs, such as legends, scales, colours, etc. This makes Matlab the ultimate tool for visualizing data for coworkers or presentations when other tools like excel might be too confusing. 

## Beyond the language
As mentioned before, Matlab is so much more than a programming language. Matlab is maintained by the American company MathWorks Inc, and they provide services to help programmers extend the capabilities of the Matlab language.

### Add-On Toolboxes
Bundled with the Matlab programming langauge is an extensible library of add-ons called 'toolboxes' which extend the usability of Matlab with new functions, models, and objects. These can be installed directly within the Matlab editor by going to Home > Add-Ons > Get Add-Ons and searching for your desired toolbox! Some examples of popular toolboxes include:  

- [Curve Fitting Toolbox](https://www.mathworks.com/products/curvefitting.html): Add functions for fitting curves to data
- [Financial Instruments Toolbox](https://www.mathworks.com/products/financial-instruments.html): Adds functions for pricing, modeling, hedging, and managing an instruments portfolio.
- [RF Toolbox](https://www.mathworks.com/products/rftoolbox.html): Adds functions to model, analye, and visualize networds of radio frequency components.  

These are examples of toolboxes that come with your Matlab license, but it is also possible to install 3rd-party toolboxes by manually adding them to your Matlab installation directory.