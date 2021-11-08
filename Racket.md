# Syntax and Sementics
The syntax of Racket is not defined directly in terms of character streams. Instead, the syntax is determined by two layers:
- a reader layer, which turns a sequence of characters into lists, symbols, and other constants; and
- an expander layer, which processes the lists, symbols, and other constants to parse them as an expression.