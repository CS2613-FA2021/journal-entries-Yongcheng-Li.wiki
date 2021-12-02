# _**1. Syntax and Sementics**_
MATLAB environment behaves like a super-complex calculator. You can enter commands at the >> command prompt.<br />
MATLAB is an interpreted environment. In other words, you give a command and MATLAB executes it right away.<br />
Writing code in the MATLAB environment is quite simple. We do not need to include any libraries/header files, we can directly start writing commands in the command window of the Editor. Usually, we write small and easily executable programs in the Command Window and larger programs with multiple lines and functions in the Editor.

MATLAB is a software package for doing numerical computation. It was originally designed for solving linear algebra type problems using matrices. It’s name is derived from MATrix LABoratory.

MATLAB has since been expanded and now has built-in functions for solving problems requiring data analysis, signal processing, optimization, and several other types of scientific computations. It also contains functions for 2-D and 3-D graphics and animation.


The very basic code to display ‘Hello World’ as the output in the command window:
```Matlab
% A MATLAB program illustrate
% disp function
disp("Hello World")
```
## Variables
- Variable names are case sensitive.
- Variable names can contain up to 63 characters ( as of MATLAB 6.5 and newer).
- Variable names must start with a letter and can be followed by letters, digits and underscores.
```Matlab
>> x = 2;
>> abc_123 = 0.005;
>> 1ab = 2;
Error: Unexpected MATLAB expression
```

**Special Variables:**
- pi Value of π
- eps Smallest incremental number
- inf Infinity
- NaN Not a number e.g. 0/0
- i and j i = j = square root of -1
- realmin The smallest usable positive real number
- realmax The largest usable positive real number

## Operators
_MATLAB supports six relational operators:_
1. Less Than <
1. Less Than or Equal <=
1. Greater Than >
1. Greater Than or Equal >=
1. Equal To ==
1. Not Equal To ~=

_MATLAB supports three logical operators:_
1. not ~ % highest precedence
1. and & % equal precedence with or
1. or | % equal precedence with and

## Graphics
### 2D plotting:
**1. Plot sin(x) and cos(x) on the same plot with different colours**
```Matlab
x = [0 : 0.01: 10];
y = sin(x);
g = cos(x);
plot(x, y, x, g, '.-'), legend('Sin(x)', 'Cos(x)')
```
![](https://www.tutorialspoint.com/matlab/images/plotting5.jpg)

**2. Plot the graph of two polynomials**
- f(x) = 3x4 + 2x3+ 7x2 + 2x + 9
- g(x) = 5x3 + 9x + 2
```Matlab
x = [-10 : 0.01: 10];
y = 3*x.^4 + 2 * x.^3 + 7 * x.^2 + 2 * x + 9;
g = 5 * x.^3 + 9 * x + 2;
plot(x, y, 'r', x, g, 'g')
```
![](https://www.tutorialspoint.com/matlab/images/plotting6.jpg)

**3. Generate two plots**
- y = e−1.5xsin(10x)
- y = e−2xsin(10x)
```Matlab
x = [0:0.01:5];
y = exp(-1.5*x).*sin(10*x);
subplot(1,2,1)
plot(x,y), xlabel('x'),ylabel('exp(–1.5x)*sin(10x)'),axis([0 5 -1 1])
y = exp(-2*x).*sin(10*x);
subplot(1,2,2)
plot(x,y),xlabel('x'),ylabel('exp(–2x)*sin(10x)'),axis([0 5 -1 1])
```
![](https://www.tutorialspoint.com/matlab/images/plotting8.jpg)

## Importing/Exporting Data
### Text file
Read from a text file:
```Matlab
>> fid = fopen(‘filename.txt’,‘r’);
>> X = fscanf(fid,‘%5d’);
>> fclose(fid);
```
Writing onto a text file
```Matlab
>> fid = fopen(‘filename.txt’,‘w’);
>> count = fwrite(fid,x);
>> fclose(fid);
```
### Excel
Copy data from an excel sheet:
```Matlab
>> x = xlsread(filename);
% if the file contains numeric values, text and raw data values, then
>> [numeric,txt,raw] = xlsread(filename);
```
Copy data to an excel sheet:
```Matlab
>>x = xlswrite('c:\matlab\work\data.xls',A,'A2:C4')
% will write A to the workbook file, data.xls, and attempt to fit the elements of A into the rectangular worksheet region, A2:C4. On 
% success, ‘x’ will contain ‘1’, while on failure, ‘x’ will contain ‘0’.
```
### Readmatrix
Most common used when reading data from files
```Matlab
% Read data from file and plot (assignment Q1)
C = readmatrix('CurveData1.csv');
x = C(:,1);
y = C(:,2);
scatter(x,y)
title('Fitting Curves to data')
ylabel('f(x) = y')
```

## Conditionals
If statements
```Matlab
grade = 80;
if grade >= 100
    disp("Perfect!")
elseif grade < 100 && grade >= 50
    disp("You passed");
else
    disp("Try again.");
end
```

## Looping
### While loop
```Matlab
 n = 1;
 y = zeros(1,10);
 while n <= 10
    y(n) = 2*n/(n+1);
    n = n+1;
 end
```
### For loop
```Matlab
loopValues = [4 5 6];
for n = 1:3
    disp(loopValues(n))
end 
```


# _**2. Data Structures and Libraries**_
## Arrays
### Special arrays
The zeros() function creates an array of all zeros:
```Matlab
zeros(5)

ans =
      0     0     0     0     0
      0     0     0     0     0
      0     0     0     0     0
      0     0     0     0     0
      0     0     0     0     0
```

The ones() function creates an array of all ones:
```Matlab
ones(4,3)

ans =
      1     1     1
      1     1     1
      1     1     1
      1     1     1
```
The rand() function creates an array of uniformly distributed random numbers on (0,1)
```Matlab
rand(3, 5)

ans =
   0.8147    0.9134    0.2785    0.9649    0.9572
   0.9058    0.6324    0.5469    0.1576    0.4854
   0.1270    0.0975    0.9575    0.9706    0.8003
```

### Multidemensional Array
An array having more than two dimensions is called a multidimensional array in MATLAB. Multidimensional arrays in MATLAB are an extension of the normal two-dimensional matrix.
```Matlab
a = [7 9 5; 6 1 9; 4 3 2]

a =
   7     9     5
   6     1     9
   4     3     2
```

### Cell array
```Matlab
c = cell(2, 5);
c = {'Red', 'Blue', 'Green', 'Yellow', 'White'; 1 2 3 4 5}

c = 
{
   [1,1] = Red
   [2,1] =  1
   [1,2] = Blue
   [2,2] =  2
   [1,3] = Green
   [2,3] =  3
   [1,4] = Yellow
   [2,4] =  4
   [1,5] = White
   [2,5] =  5
}

% Accessing data
c(1:2,1:2)
ans = 
{
   [1,1] = Red
   [2,1] =  1
   [1,2] = Blue
   [2,2] =  2
}
...
```

## Matrices
- MATLAB treats all variables as matrices. For our purposes a matrix can be thought of as an array, in fact, that is how it is stored. 
- Vectors are special forms of matrices and contain only one row OR one column.
- Scalars are matrices with only one row AND one column.

```Matlab
>> x = 23;   % Create A scalar

% A matrix with only one row is called a row vector:
>> y = [12,10,-3]
y = 
   12 10 -3

% A matrix with only one column is called a column vector:
>> z = [12;10;-3]
z =
   12
   10
   -3

% A matrix can be created in MATLAB as follows:
>> X = [1,2,3;4,5,6;7,8,9]
X = 
   1 2 3
   4 5 6
   7 8 9
% Note: Unlike C, MATLAB’s indices start from 1
```

Extracting a Sub-matrix
```Matlab
>> X = [1,2,3;4,5,6;7,8,9]
X = 
   1 2 3
   4 5 6
   7 8 9
>> X22 = X(1:2 , 2:3)
X22 = 
     2 3
     5 6
```

Other common data structures such as Lists, Queues, Stacks etc... can also be implemented in Matlab.

**Some popular MATLAB libraries:**
- eviltransform<br />
Transform coordinate between earth(WGS-84) and mars in china(GCJ-02).

- seawater<br />
Seawater Library for Python

- matlab-spec<br />
Matlab package for running basic tests

- language-matlab-octave<br />
MATLAB grammar support from official Mathworks bundle (used on Github.com). Octave support conver...

- matlab2tikz<br />
A converter that takes a MATLAB(R) figure and spits out a TikZ (Pgfplots) figure for smooth integ...


# _**3. Supported Paradigms**_
MATLAB is a multi-paradigm programming language. It allows the programmer to use the following major programming paradigms in their codes:
- functional programming
- imperative programming
- procedural programming
- object-oriented programming (OOP)

## Functional Programming paradigm
Functional programming is a programming paradigm in which we try to bind everything in pure mathematical functions style. It is a declarative type of programming style.

e.g. Anonymous functions
```Matlab
%This is defining functions
disp(functionName(10));

function returnValue = functionName(x)
    returnValue = x + 1; 
end
```
**Advantages:**
- Pure functions are easier to understand because they don’t change any states and depend only on the input given to them. 
- The ability of functional programming languages to treat functions as values and pass them to functions as parameters make the code more readable and easily understandable.
- Testing and debugging is easier. 
- It adopts lazy evaluation which avoids repeated evaluation because the value is evaluated and stored only when it is needed.

**Disadvantages:**
- Sometimes writing pure functions can reduce the readability of code.
- Writing programs in recursive style instead of using loops can be intimidating.
- Writing pure functions are easy but combining them with the rest of the application and I/O operations is a difficult task.
- Immutable values and recursion can lead to decrease in performance.

## Imperative programming
The imperative programming paradigm uses a sequence of statements to modify a program's state through the use of variables. The goal of the imperative paradigm is to specify how a program should execute through explicit instructions.<br />

e.g. Mutable Variables and Assignment
```Matlab
first = 5;
second = 17;
result = first + second;
disp(result)
```
The imperative paradigm serves as the basis for later paradigms like the structured, procedural, and object-oriented paradigms.

**Advantages:**
- Easy to read
- Relatively easy to learn
- Conceptual model (solution path) is very easy for beginners to understand
- Characteristics of specific applications can be taken into account

**Disadvantages:**
- Code quickly becomes very extensive and thus confusing
- Higher risk of errors when editing
- System-oriented programming means that maintenance blocks application development
- Optimization and extension is more difficult



## Procedural programming
Procedural programming is a programming paradigm, derived from imperative programming,[1] based on the concept of the procedure call. Procedures (a type of routine or subroutine) simply contain a series of computational steps to be carried out. Any given procedure might be called at any point during a program's execution, including by other procedures or itself. 

Since it shares many common steps with OOP I'll just skip this one.


## Object-Oriented Programming
Object-oriented programming is a design approach that enables you to programmatically define structures called objects that combine data (properties) together with functions that operate on that data (methods).

Some features of OOP:
- Class definition file describes object behavior
- Objects can substitute for structures
- Apply attributes for a clean interface
- Build on existing classes with inheritance
```Matlab
classdef Dog
    properties
        age;
        name;
        race;
        color;
    end
    methods (Access = public)
        % This is the class constructor
        function DogObj = Dog(age,name,race,color)
            % instance attributes
            DogObj.age = age;
            DogObj.name = name;
            DogObj.race = race;
            DogObj.color = color;
        end
    end
end

my_dog = Dog(3,'Coco','Terrier','brown')

my_dog = 
    Dog with properties:

      age: 3
     name: 'Coco'
     race: 'Terrier'
    color: 'brown'
```

An object is an instance of a class. When a program executes, the object is created based on its class definition and behaves in the way defined by the class. The properties of an object represent its state, and its methods represent all the actions a user may perform. In this way, a code author can easily group all the related data and functions for a software system and a user can easily find and use all the capabilities the code author has developed.

[OOP in Matlab from mathworks](https://www.mathworks.com/products/matlab/object-oriented-programming.html)

# _**4. Under-the-hood**_
## Vectorized code
Matlab 'vectorization' concept is completely different than the vector instructions concept, such as SSE. This is a common misunderstanding between two groups of people: matlab programmers and C/asm programmers. Matlab 'vectorization', as the word is commonly used, is only about expressing loops in the form of (vectors of) matrix indices, and sometimes about writing things in terms of basic matrix/vector operations (BLAS), instead of writing the loop itself. Matlab 'vectorized' code is not necessarily expressed as vectorized CPU instructions. Consider the following code:
```Matlab
A = rand(1000);
B = (A(1:2:end,:)+A(2:2:end,:))/2;
```
This code computes mean values for two adjacent matrix rows. It is a 'vectorized' matlab expression. However, since matlab stores matrices column-wise (columns are contiguous in memory), this operation is not trivially changed into operations on SSE vectors: since we perform the operations row-wise the data you need to load into the vectors is not stored contiguously in the memory.

This code on the other hand
```Matlab
A = rand(1000);
B = (A(:,1:2:end)+A(:,2:2:end))/2;
```
can take advantage of SSE instructions and streaming instructions, since we operate on two adjacent columns at a time.

So, matlab 'vectorization' is not equivalent to using CPU vector instructions. It is just a word used to signify the lack of a loop implemented in MATLAB.

## Digression
Under the hood, Matlab stores all matrices as long vectors. When you ask for specific entries, it converts the (row,column) notation to a vector index and grabs that. That's why it's so easy to change the dimensions of vectors, as we'll see below. It's also the reason that we can extract values from a matrix two ways: using subscripts (row,column) and linear indices.

For example, say we want to list the elements of the array in sequence:
```Matlab
A(1), A(2), A(3), A(4)
ans =
     1

ans =
     2

ans =
     5

ans =
    18
```
Matlab stores entries in what's called "column major" order. That is, when numbering indices, it goes down the first column, then the second column, then the third, etc., continuing to count. This is why we need to know the size of a matrix before we can convert subscripts to indices.