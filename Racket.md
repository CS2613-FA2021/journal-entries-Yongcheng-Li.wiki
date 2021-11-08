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

<img src = "https://beautifulracket.com/explainer/data-structures.html#a_2sf74" width="600" height="500">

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
A library is module declaration for use by multiple programs. Racket further groups libraries into collections. Typically, collections are added via packages (see Package Management in Racket); the package manager works outside of the Racket core, but it configures the core run-time system through collection links files.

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
Racket includes a rich set of libraries, covering the full range from web server apps to mathematics and scientific simulation software. In Racket, programmers define their own loops with powerful macros. Indeed, these macros are so powerful that programmers make entire domain-specific languages as libraries.

# _**3. Supported Paradigms**_
Racket supports multiple paradigms: functional programming, object-oriented programming, Functional Reactive Programming (FRP) and Language Oriented Programming with powerful macros and parsing libraries.
## Functional programing paradigm

## Object
In the context of the class system, an object is a collection of bindings for fields that are instantiated according to a class description.

The class system allows a program to define a new class (a derived class) in terms of an existing class (the superclass) using inheritance, overriding, and augmenting:

A class can implement any number of interfaces. A derived class automatically implements any interface that its superclass implements. An interface is a collection of method names to be implemented by a class, combined with a derivation requirement.