# _**1. Syntax and Sementics**_
The syntax of Racket is not defined directly in terms of character streams. Instead, the syntax is determined by two layers:
- a reader layer, which turns a sequence of characters into lists, symbols, and other constants;
- an expander layer, which processes the lists, symbols, and other constants to parse them as an expression.

## Some Datatypes in Racket followed by examples: (from [Racket Documentation](https://docs.racket-lang.org/index.html))
### Equality
Equality is the concept of whether two values are “the same.” Racket supports a few different kinds of equality by default, though equal? is preferred for most use cases.
```Racket
> (equal? 'yes 'no)
#f
> (equal? (* 6 7) 42)
#t
> (equal? 1 #t)
#f
> (equal? 1 1.0)
#t
...
```

### Booleans
True and false booleans are represented by the values #t and #f, respectively, though operations that depend on a boolean value typically treat anything other than #f as true.
```Racket
> (boolean? #f)
#t
> (boolean? #t)
#t
> (boolean? 'true)
#f

> (not #f)
#t
> (not #t)
#f
...
```
### Numbers
All numbers are complex numbers. Some of them are real numbers, and all of the real numbers that can be represented are also rational numbers, except for +inf.0, +inf.f, -inf.0, -inf.f, +nan.0 (not-a-number), and +nan.f. Among the rational numbers, some are integers, because round applied to the number produces the same number.
```Racket
> (number? 1)
#t
> (number? 2+3i)
#t
> (number? "hello")
#f
> (number? +nan.0)
#t

> (real? 1)
#t
> (real? 2+3i)
#f
> (integer? 1)
#t
> (integer? 2.3)
#f

> (positive? -10)
#f
> (positive? 0.0)
#f
> (negative? -10)
#t
> (negative? -0.0)
#f
> (even? 10.0)
#t
> (even? 11)
#f
> (odd? 10.0)
#f
> (odd? 11)
#t
...
```
### Strings
A string is a fixed-length array of characters. Two strings are equal? when they have the same length and contain the same sequence of characters.
```Racket
> (string? "Apple")
#t
> (string? 'apple)
#f

> (string-length "Apple")
5
> (string-ref "Apple" 0)
#\A
> (string-upcase "abc!")
"ABC!"
...
```
Additional String Functions:
```Racket
> (string-append* "a" "b" '("c" "d"))
"abcd"

> (string-split "  foo bar  baz \r\n\t")
'("foo" "bar" "baz")

> (string-join '("one" "two" "three" "four"))
"one two three four"

> (string-join '("one" "two" "three" "four") ", ")
"one, two, three, four"
...
```
### Characters
Characters range over Unicode scalar values, which includes characters whose values range from #x0 to #x10FFFF, but not including #xD800 to #xDFFF.
```Racket
> (char->integer #\A)
65
> (integer->char 65)
#\A

> (char-upcase #\a)
#\A

> (char>? #\A #\a)
#f
> (char>? #\a #\A)
#t
...
```
# _**2. Data Structures and Libraries**_
The Racket language provides a variety of ready-to-use data structures and containers, however each such container has advantages and disadvantages when it comes to performance. Racket’s data struc­tures have distinct char­ac­ter­is­tics that often recom­mend one over another for a partic­ular job:

### Pairs and Lists
A pair joins two arbitrary values. The cons procedure constructs pairs, and the car and cdr procedures extract the first and second elements of the pair, respectively. The pair? predicate recognizes pairs.
Some pairs print by wrapping parentheses around the printed forms of the two pair elements, putting a ' at the beginning and a . between the elements.
```Racket
> (cons 1 2)
'(1 . 2)
> (cons (cons 1 2) 3)
'((1 . 2) . 3)
> (car (cons 1 2))
1
> (cdr (cons 1 2))
2
> (pair? (cons 1 2))
#t
```
A list is a combination of pairs that creates a linked list. More precisely, a list is either the empty list null, or it is a pair whose first element is a list element and whose second element is a list. The list? predicate recognizes lists. The null? predicate recognizes the empty list.
A list normally prints as a ' followed by a pair of parentheses wrapped around the list elements.
```Racket
> null
'()
> (cons 0 (cons 1 (cons 2 null)))
'(0 1 2)
> (list? null)
#t
> (list? (cons 1 (cons 2 null)))
#t
> (list? (cons 1 2))
#f
```

### Vectors
A vector is a fixed-length array of arbitrary values. Unlike a list, a vector supports constant-time access and update of its elements.
A vector prints similar to a list—as a parenthesized sequence of its elements—but a vector is prefixed with # after ', or it uses vector if one of its elements cannot be expressed with quote.
```Racket
> #("a" "b" "c")
'#("a" "b" "c")
> #(name (that tune))
'#(name (that tune))
> #4(baldwin bruce)
'#(baldwin bruce bruce bruce)
> (vector-ref #("a" "b" "c") 1)
"b"
> (vector-ref #(name (that tune)) 1)
'(that tune)
```

### Hash Tables
A hash table implements a mapping from keys to values, where both keys and values can be arbitrary Racket values, and access and update to the table are normally constant-time operations. Keys are compared using equal?, eqv?, or eq?, depending on whether the hash table is created with make-hash, make-hasheqv, or make-hasheq.
```Racket
> (define ht (make-hash))
> (hash-set! ht "apple" '(red round))
> (hash-set! ht "banana" '(yellow long))
> (hash-ref ht "apple")
'(red round)
> (hash-ref ht "coconut")
hash-ref: no value found for key
  key: "coconut"
> (hash-ref ht "coconut" "not there")
"not there"

> (define ht (hash "apple" 'red "banana" 'yellow))
> (hash-ref ht "apple")
'red

> (define ht #hash(("apple" . red)
                   ("banana" . yellow)))
> (hash-ref ht "apple")
'red
```

### Boxes
A box is like a single-element vector. It can print as a quoted #& followed by the printed form of the boxed value. A #& form can also be used as an expression, but since the resulting box is constant, it has practically no use.
```Racket
> (define b (box "apple"))
> b
'#&"apple"
> (unbox b)
"apple"
```

### Void and Undefined
The void procedure takes any number of arguments and returns #<void>. (That is, the identifier void is bound to a procedure that returns #<void>, instead of being bound directly to #<void>.)
```Racket
> (void)
> (void 1 2 3)
> (list (void))
'(#<void>)
```
The undefined constant, which prints as #<undefined>, is sometimes used as the result of a reference whose value is not yet available.
```Racket
(define (fails)
  (define x x)
  x)
 
> (fails)
x: undefined;
 cannot use before initialization
```

## Racket libraries
A library is module declaration for use by multiple programs. Racket further groups libraries into collections. Typically, collections are added via packages (see [Package Management in Racket](https://docs.racket-lang.org/pkg/index.html)); the package manager works outside of the Racket core, but it configures the core run-time system through collection links files.

Libraries in collections are referenced through lib paths (see require) or symbolic shorthands. For example, the following module uses the "getinfo.rkt" library module from the "setup" collection, and the "cards.rkt" library module from the "games" collection’s "cards" subcollection:

```Racket
#lang racket
(require setup/getinfo
         games/cards/cards)
....

#lang racket
(require racket/date)
(printf "Today is ~s\n"
        (date->string (seconds->date (current-seconds))))
```
E.g. the one we used for Q1, this would print a black square.
```Racket
#lang slideshow
(define (square n)
  (filled-rectangle n n))
(square 50)
```
Racket includes a rich set of libraries, covering the full range from web server apps to mathematics and scientific simulation software. In Racket, programmers define their own loops with powerful macros. Indeed, these macros are so powerful that programmers make entire domain-specific languages as libraries.

# _**3. Supported Paradigms**_
Racket supports multiple paradigms: functional programming, object-oriented programming, Functional Reactive Programming (FRP) and Language Oriented Programming with powerful macros and parsing libraries.
## Functional programing paradigm
Functional programming is a programming paradigm in which we try to bind everything in pure mathematical functions style. It is a declarative type of programming style.

_Concepts of functional programming:_ 
- Pure functions
- Recursion
- Referential transparency
- Functions are First-Class and can be Higher-Order
- Variables are Immutable

e.g. function to calculate the length of a list use recursion
```Racket
(define (my-length lst)
  ; local function iter:
  (define (iter lst len)
    (cond
     [(empty? lst) len]
     [else (iter (rest lst) (+ len 1))]))
  ; body of my-length calls iter:
  (iter lst 0))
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

## Object-oriented programming paradigm
Typed Racket provides support for object-oriented programming with the classes and objects provided by the racket/class library.

Racket’s GUI framework is like that of many object-oriented languages. It provides a number of useful base classes with which programmers can create simple GUI programs, but for even moderately interesting interfaces, a programmer must derive a new class from one (or several) of these base classes in order to implement the desired behavior.

Here is a careful deconstruction of this class instantiation used in Functional GUIs:
```Racket
(define a-world
  (new world%
       [state0 10]
       [to-draw render]
       [width 220]
       [height 220]
       [on-mouse less1]
       [on-key less1]))

> (send a-world start)
... see screenshot ...

> (get-field width a-world)
220
> (set-field! width a-world 440)
> (get-field width a-world)
440
```
<img src = "https://felleisen.org/matthias/Class/programming-with-class/screenshot.png" width="300" height="300">

## Functional reactive programming 
Functional reactive programming (FRP) is the combination of functional and reactive paradigms. In other words, it is reacting to data streams using the functional paradigm. FRP is not a utility or a library — it changes the way you architect your applications and the way you think about your applications.

e.g. Synchronization [Document source](https://github.com/zyrolasting/kinda-ferpy/tree/master/scribblings/kinda-ferpy.scrbl)

Every cell that depends on asynchronous I/O should assume that the value won’t be immediately available.
```Racket
(define %content-modifier
  (stateful-cell
   (define reader (%file-content-read))
   (λ ()
     (define content (reader))
     (string-append "Got from file: " content))))
```
%content-modifier depends on %file-content-read, but does not block waiting for the file’s contents. Once something finally applies the procedure that waits for values, then it will get the latest content.

## Language-oriented program­ming
Language-oriented program­ming (LOP) is really an inter­face-design tech­nique. It’s unbeat­able for tasks that demand minimum nota­tion while preserving maximum preci­sion. Racket is ideal for LOP because of its macro system. Macros are indis­pens­able for making languages because they make compiler-style code trans­for­ma­tions easy. Racket’s macro system is better than any other.

For instance, Racket has an elab­o­rate web-appli­ca­tion library. But it’s also possible to spin up a simple web server quickly with the web-server/insta language:
```Racket
#lang web-server/insta
(define (start request)
  (response/xexpr
   '(html (body "Hello LOP World"))))
```
LOP offers a similar oppor­tu­nity: to raise our expec­ta­tions for what program­ming languages can do for us. Languages are not black boxes. They are inter­faces that we can design. In so doing, we open up new possi­bil­i­ties for what we can accom­plish with programs.




# _**4. Under-the-hood**_
## Function definition
For example in function definitions, Under the hood a function definition is really the same as a non-function definition, and a function name does not have to be used in a function call. A function is just another kind of value, though the printed form is necessarily less complete than the printed form of a number or string.
```Racket
(define pie 3)             ; defines pie to be 3
(define (piece str)        ; defines piece as a function
  (substring str 0 pie))   ;  of one argument

> piece
#<procedure:piece>
> substring
#<procedure:substring>
```

## #lang 
Another example would be the #lang line
- Every Racket source file begins with a #lang line. (#lang is pronounced hash-lang.)
- The #lang line spec­i­fies what language should be used to inter­pret the source code in the file.
- There can be only one #lang line per source file. It’s always the first line of code (though it can be preceded by white­space or comments).
- Most often, the simple #lang name nota­tion is used to invoke a language, for instance: 
```Racket
#lang br
#lang br/quicklang
#lang racket/base
#lang pollen/pre
#lang datalog
#lang scribble/manual
```
Under the hood, the #lang line works by discov­ering the reader for the language, which is a Racket func­tion. Racket passes all the source code after the #lang line to the reader func­tion, which returns code describing a module. Racket then replaces the source code with this new module code, and eval­u­a­tion continues from there.


In fact, every Racket source file consists of a single module expres­sion at the top level. This is why in Racket lingo, a source file is also known as a module.

Thus, even though the #lang line is highly idiomatic, it’s not tech­ni­cally required. In a Racket source file, you can always use a module expres­sion instead of a #lang line. In prac­tice, there’s no reason to do this, but we can use this to demys­tify what’s happening.

These two programs are the same, and will both print 42:
```Racket
#lang racket/base
(* 6 7)
(module mod-name racket/base
  (* 6 7))
```

## Making DSLs
Language-oriented program­ming (aka LOP) is the idea of solving a program­ming problem by making a new program­ming language, and then writing a program with the new language. Often, these “little languages” are known as domain-specific languages or DSLs. Imple­menting a DSL in Racket is faster, cheaper, and easier than the alter­na­tives.

Under the hood, every DSL in Racket is actu­ally a source-to-source compiler that converts the nota­tion and seman­tics of the DSL into the equiv­a­lent Racket program. For this reason, a Racket DSL isn’t going to run as fast as one written in hand-carved C. But it also makes all of Racket’s tooling and libraries acces­sible in every Racket DSL. So what you lose in perfor­mance, you get back many times over in conve­nience. And when DSLs are conve­nient and cheap, they become a real­istic option for a much wider range of prob­lems.
