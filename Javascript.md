# Welcome to the Yongcheng-Li's journal wiki!
## Javascript
### _**1. Syntax & Semantics**_
JavaScript (JS) is a lightweight, interpreted, or just-in-time compiled programming language with first-class functions. While it is most well-known as the scripting language for Web pages, many non-browser environments also use it, such as Node.js, Apache CouchDB and Adobe Acrobat. JavaScript is a prototype-based, multi-paradigm, single-threaded, dynamic language, supporting object-oriented, imperative, and declarative (e.g. functional programming) styles.

[Some simple syntax examples:](https://www.w3schools.com/js/js_syntax.asp)


```Javascript
var x1 = 0; // A global variable, because it is not in any function
let x2 = 0; // Also global, this time because it is not in any block

function f() {
  var z = 'foxes', r = 'birds'; // 2 local variables
  m = 'fish'; // global, because it wasn't declared anywhere before

  function child() {
    var r = 'monkeys'; // This variable is local and does not affect the "birds" r of the parent function.
    z = 'penguins'; // Closure: Child function is able to access the variables of the parent function.
  }

  twenty = 20; // This variable is declared on the next line, but usable anywhere in the function, even before, as here
  var twenty;

  child();
  return x1 + x2; // We can use x1 and x2 here, because they are global
}

f();

console.log(z); // This line will raise a ReferenceError exception, because the value of z is no longer available

for (let i = 0; i < 10; i++)
  console.log(i); // throws a ReferenceError: i is not defined

for (const i = 0; i < 10; i++) 
  console.log(i); // throws a TypeError: Assignment to constant variable

const pi; // throws a SyntaxError: Missing initializer in const declaration
```


**The JavaScript language provides six primitive data types:**
* Undefined:

  The value of "undefined" is assigned to all uninitialized variables, and is also returned when checking for object properties that do not exist. 
  ```Javascript
  var t;                         // variable declared, but not defined, ...
  ```

* Number

  Numbers are represented in binary as IEEE-754 floating point doubles.
  ```Javascript
  console.log(0.2 + 0.1 === 0.3); // displays false
  console.log(0.94 - 0.01);       // displays 0.9299999999999999

  345;    // an "integer", although there is only one numeric type in JavaScript
  34.5;   // a floating-point number
  3.45e2; // another floating-point, equivalent to 345
  0b1011; // a binary integer equal to 11
  0o377;  // an octal integer equal to 255
  0xFF;   // a hexadecimal integer equal to 255, digits represented by the ...
          // ... letters A-F may be upper or lowercase
  ```

* BigInt

  used for arbitrarily large integers.

* String

  A string in JavaScript is a sequence of characters.
  ```Javascript
  var x = "World";
  var compare1 = ("Hello, " +x == "Hello, World"); // Here compare1 contains true.
  var compare2 = ("Hello, " +x == "hello, World"); // Here compare2 contains false.

  var s1 = new String("Hello !");
  var s2 = new String("Hello !");
  s1 == s2; // Is false, because they are two distinct objects.
  s1.valueOf() == s2.valueOf(); // Is true.
  ```

* Boolean

  JavaScript provides a Boolean data type with true and false literals.

* Symbol

  New in ECMAScript6. A Symbol is a unique and immutable identifier.(Haven't used so far)


***
### _**2. Data Structures and Libraries**_

JavaScript has primitive and non-primitive data structures. Primitive data structures and data types are native to the programming language. These include boolean, null, number, string, etc.

Non-primitive data structures are not defined by the programming language but rather by the programmer. These include linear data structures, static data structures, and dynamic data structures, like queue and linked lists.

* **Array**

  an array stores data in memory for later use. Each array has a fixed number of cells decided on its creation, and each cell has a 
  corresponding numeric index used to select its data.

  ```Javascript
  const cars = ["Saab", "Volvo", "BMW"];

  const cars = [];
  cars[0]= "Saab";
  cars[1]= "Volvo";
  cars[2]= "BMW";

  const cars = ["Saab", "Volvo", "BMW"];
  let x = cars[0];    // x = "Saab"
  ```

  <img src = "https://www.educative.io/api/page/6094484883374080/image/download/5163503745761280" width="600" height="150">

  _Advantages_

  > Simple to create and use.

  > Foundational building block for complex data structures

  _Disadvantages_

  > Fixed size

  > Expensive to insert/delete or resequence values

  > Inefficient to sort


* **Queues**

  Queues are conceptually similar to stacks; both are sequential structures, but queues process elements in the order they were entered 
  rather than the most recent element.

  Effective as a buffer when receiving frequent data; Convenient way to store order-sensitive data such as stored voicemails; Ensures the 
  oldest data is processed first

   ```Javascript
   var stack = [];
   stack.push(2);       // stack is now [2]
   stack.push(5);       // stack is now [2, 5]
   var i = stack.pop(); // stack is now [2]
   alert(i);            // displays 5

   var queue = [];
   queue.push(2);         // queue is now [2]
   queue.push(5);         // queue is now [2, 5]
   var i = queue.shift(); // queue is now [5]
   alert(i);              // displays 2
   ```

  <img src = "https://www.educative.io/api/page/6094484883374080/image/download/4608256413532160" width="600" height="300">

  _Advantages_

  > Dynamic size

  > Orders data in the order it was received

  > Low runtime

  _Disadvantages_

  > Can only retrieve the oldest element


* **Linked List**

  linked lists use a referencing system: elements are stored in nodes that contain a pointer to the next node, repeating until all nodes 
  are linked.

  This system allows efficient insertion and removal of items without the need for reorganization. Best used when data must be added and 
  removed in quick succession from unknown locations

  ```Javascript
  // User defined class node
  class Node {
    // constructor
    constructor(element)
    {
      this.element = element;
      this.next = null
    }
  }

  // linkedlist class
  class LinkedList {
    constructor()
    {
      this.head = null;
      this.size = 0;
    }
  }
  ```

  <img src = "https://www.educative.io/api/page/6094484883374080/image/download/4536246505308160" width="600" height="250">

  _Advantages_

  > Efficient insertion and removal of new elements

  > Less complex than restructuring an array

  _Disadvantages_

  > Uses more memory than arrays

  > Inefficient to retrieve a specific element

  > Inefficient to traverse the list backward



* **Trees**

  Specialize in representing hierarchical structures; Able to store hierarchical data such as a file location; Binary search trees are 
  excellent for tasks needing searching or ordering of data.

  ```Javascript
  class TreeNode {
    constructor(value) {
      this.value = value;
      this.descendants = [];
      this.parent = null
    }
  }
  ```

  <img src = "https://www.educative.io/api/page/6094484883374080/image/download/4860454879887360" width="600" height="450">

  _Advantages_

  > Ideal for storing hierarchical relationships

  > Dynamic size

  > Quick at insert and delete operations

  > In a binary search tree, inserted nodes are sequenced immediately.

  > Binary search trees are efficient at searches; length is only O(height)O(height).

  _Disadvantages_

  > Slow to rearrange nodes

  > Child nodes hold no information about their parent node

  > Binary search trees are not as fast as the more complicated hash table

  > Binary search trees can degenerate into linear search (scanning all elements) if not implemented with balanced subtrees.


* **Graphs**

  Graphs are a relation-based data structure helpful for storing web-like relationships. Mainly used for Network representations
  and Modeling social networks, such as Facebook.

   ```Javascript
   class Graph {
     constructor(edgeDirection = Graph.DIRECTED) {
       this.nodes = new Map();
       this.edgeDirection = edgeDirection;
     }
     // ...
   }
   ```

  <img src = "https://www.educative.io/api/page/6094484883374080/image/download/4912691077447680" width="600" height="450">

  _Advantages_

  > Can quickly convey visuals over text

  > Usable to model a diverse number of subjects so long as they contain a relational structure

  _Disadvantages_

  > At a higher level, text can be time-consuming to convert to an image

  > It can be difficult to see the existing edges or how many edges a given vertex has connected to it


* **Hashtable / map**

  Complex data structure capable of storing large amounts of information and retrieving specific elements efficiently. Useful in 
  circumstances like Database storage and Address lookups by name.

  ```Javascript
  var map = {};
  // add a item
  map[key1] = value1;
  // or remove it
  delete map[key1];
  // or determine whether a key exists
  key1 in map;
  ```

  <img src = "https://www.educative.io/api/page/6094484883374080/image/download/6745911163092992" width="600" height="200">

  _Advantages_

  > Key can be in any form, while array’s indices must be integers

  > Highly efficient search function

  > Constant number of operations for each search

  > Constant cost for insertion or deletion operations

  _Disadvantages_

  > Collisions: an error caused when two keys convert to the same hash code or two hash codes point to the same value.

  > These errors can be common and often require an overhaul of the hash function.

**Some Popular JavaScript Libraries**
  * jQuery library.
  * React library.
  * D3.js library.
  * Underscore library.
  * Lodash library.
  * Algolia Places library.
  * Anime.js library.
  * Animate On Scroll library.

***

### _**3. Supported Paradigms**_

<_Image from Dr. Derek Austin "What Are JavaScript Programming Paradigms?"_>
<img src = "https://miro.medium.com/max/5514/1*Auy48pC39ps3AXEk-9WseA.png" width="800" height="300">


**JavaScript supports functional programming**

Functional programming follows a simple principle: programs are built mostly with a handful of very small, very reusable, very predictable pure functions. Pure function will always return the same output regardless of the number of times the function is called, can be safely applied with no side-effects.

Functional programming brings many benefits to your programs:

* There are no commands, only side-effect free expressions
* Code is much shorter, less error-prone, and much easier to prove correct
* There is more inherent parallelism, so good compilers can produce faster code
* The ability to change implementation without impacting the rest of the program
* The ability to move code around freely between files, modules, projects, and so on

```Javascript
// Return function from other function
function doSomething() {
  return function () {
    console.log('Hello There!')
  }
}

// Asign function to a variable
const hello = function () {
  console.log('Hello There!')
}
```

**JavaScript supports prototype-based object-oriented programming**

The program is written as a collection of classes and object which are meant for communication. The smallest and basic entity is object and all kind of computation is performed on the objects only.

```Javascript
// a function has a default prototype property as follow
{
  constructor: ƒ doSomething(),
  __proto__: {
    constructor: ƒ Object(),
    hasOwnProperty: ƒ hasOwnProperty(),
    isPrototypeOf: ƒ isPrototypeOf(),
    propertyIsEnumerable: ƒ propertyIsEnumerable(),
    toLocaleString: ƒ toLocaleString(),
    toString: ƒ toString(),
    valueOf: ƒ valueOf()
  }
}
```

**JavaScript supports event-driven programming**

Event-driven programming is a programming paradigm in which the flow of the program is determined by events such as user actions (mouse clicks, key presses), sensor outputs, or messages from other programs or threads.
JavaScript language itself doesn’t support I/O but relied on host environments. To coordinate events, user interaction, scripts, rendering, networking, and so forth, host environments must use event loop.


***

### _**4. Under the Hood**_

For example, since Javascript is a functional programming language where everything is just a function, in order to have a class like (creating a blueprint for the objects to be created) functionality in javascript, constructor functions are used:

```Javascript
function Vehicle(make, model, color) {
     this.make = make,
     this.model = model,
     this.color = color,
     this.getName = function () {
         return this.make + " " + this.model;
     }
}
```

When we write `new Vehicle()`, what Javascript engine does under-the-hood is that it makes a copy of our Vehicle constructor function for each of our objects, each and every property and method is copied to the new instance of the Vehicle.

Here’s a general overview of how a JS engine works:

<img src = "https://coralogix.com/wp-content/uploads/2021/02/image2-700x374.png" width="600" height="300">

Behind the scenes, JS always runs in a certain environment, most common ones are:

1. Browser (by far the most common)
2. Node.js (which is a runtime environment which allows you to run JS outside of the browser, usually in servers)

* When you write code in JS, you write it in human-readable syntax, with alphabets and numbers. As mentioned, a machine can not understand this type of code. The engine’s job is to take that code and transform it into machine code which can eventually be run by the computer processor.

* The first thing the engine does upon executing your code is check the code using the parser. The parser knows JS syntax and rules, and its job is to go through the code line by line and check if the syntax of the code is correct.

* AST is a data structure, which is not unique to JS but actually used by a lot of other languages (some of them are Java, C#, Ruby, Python). An AST is simply a tree representation of your code, and the main reason the engine creates an AST instead of compiling directly to a machine code is that it’s easier to convert to machine code when you have the code inside a tree data structure.

* The Interpreter’s job is to take the AST that has been created and transform it into an Intermediate Representation of the code (IR).

* An IR is a data structure or code which represents the source code. Its role is to be an intermediate step between code that’s written in an abstract language such as JS and machine code. There are 2 primary reasons why Engines use IR as an intermediate step between high-level code and machine code: 
  > Mobility — when code gets compiled to machine code, it needs to match the hardware that it’s run on.

  > Optimizations — it’s easier to run optimizations with IR compared to machine code, this is true both from code optimizations point of 
    view and hardware optimizations.

  <img src = "https://coralogix.com/wp-content/uploads/2021/02/image6.png" width="600" height="250">

* The compiler’s job is to take the IR which the interpreter created, which is in our case Bytecode, and transform it into a machine code with certain optimizations.