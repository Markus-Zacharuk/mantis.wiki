# Built-In Types

Run the program in a terminal and use it as a calculator:

    > 2 + 4;
    6
    > 1000*3000*4000+123/2;
    12000000061
    > (2**65) * (2**66);
    2722258935367507707706996859454145691648

Use a '.' to create floats like 2.3 or even .3 and 2..
Create rationals:

    > q(1,3);
    1/3

Don't mix types in operations:

    > q(129,128) + 23;
    TypeError: Operator '+'

Instead cast to the type you want:

    > int(q(129,128)) + 23;
    24

Use the functions int(..), flt(..), q(..) (= rat(..)) for casting.
Create lists and dictionaries:

    > a = [1, 2.3, q(123,24), [5, 6]];
    > a;
    [1, 2.3, 41/8, [5, 6]]
    > b = [a, []];
    > b;
    [[1, 2.3, 41/8, [5, 6]], []]
    > c = {"a list": b, "another list": a, 123: 12.8};
    > c;
    {123: 12.8, a list: [[1, 2.3, 41/8, [5, 6]], []], another list: [1, 2.3, 41/8, [5, 6]]}

## Precision with Floats

While integers and rationals dynamically scale and increase their size as needed, the precision of the mantissa of floats can be defined. Here's the important stuff:
Function | Effect
------------ | -------------
set_precision(..) or sp(..)        | Set the mantissa to .. bits.
set_precision_digits(..) spd(..)   | Set the mantissa to .. (decimal) digits (internally converted to bits).
get_precision(..) or gp(..)        | Get the current precision of the mantissa.
set_output_precision(..) sop(..)   | Set the precision of printing floats to .. digits.
set_output_precisiond(..) sopd(..) | Set the precision of printing floats to .. digits and set the mantissa to .. (decimal) digits.

It's good to remember sp, spd, gp, sop, sopd.
Setting the precision dynamically allows for fast prototyping by making the mantissa small.

# Subscripts

Use python-style subscripts for lists: list[*from*:*to*:*step*], but note a difference: to is inclusive.

    > l = [0,1,2,3,4,5,6,7,8,9];
    > l[0];
    0
    > l[-1];
    9
    > l[2:];
    [2, 3, 4, 5, 6, 7, 8, 9]
    > l[:2];
    [0, 1, 2]
    > l[1:2]; [1,2]
    > l[1:5:2];
    [1, 3, 5]
    > l[-1:-5:-2];
    [9, 7, 5]

Chain subscripts with ",":

    > l[1,3,-1];
    [1, 3, 9]
    > l[2:4, -1:5, ::3];
    [2, 3, 4, 9, 8, 7, 6, 5, 0, 3, 6, 9]

Manipulate lists with '=':

    > l[2] = 22;
    > l;
    [0, 1, 22, 3, 4, 5, 6, 7, 8, 9]
    > l[2,4] = [222, 444];
    > l;
    [0, 1, 222, 3, 444, 5, 6, 7, 8, 9]

Manipulate dictionaries with indexing:

    > d = {1:2, 2:3};
    > d[1]=[12,13];
    {1: [12, 13], 2: 3}
    > d[2]=d;
    > d;
    {1: [12, 13], 2: {1: [12, 13], 2: 2}}

# Functions and Control-Flow

Functions can be defined by simple operations:

    > add(x, y) = x + y;
    > add(2,3);
    5
    > mean(x, y) = (flt(x) + flt(y)) / 2.;
    > mean(10,20);
    15

A for-loop works like a C-loop, but with less brackets: for init; comparison; end {...}. Let's see a loop, that prints the numbers 1 to 10 (don't execute yet):

    for i=1; i<=10; i=i+1; { print(i); }

Create imperative-style functions with blocks enclosed with '{...}'. Let's put the counter into a function.

    > count(from, to) = { for i=from; i<=to; i=i+1; { print(i); } }
    > count(1,3);
    1
    2
    3

*init* and *end* can be left out:

    > count2(from, to, step) = { for ; from<=to; ; { print(from); from = from + step; } }
    > count2(1,5,2);
    1
    3
    5

If statements have the form: if *condition*: *evaluation* elif *condition*: *evaluation* ... else: *evaluation* ; Note, that *condition* and *evaluation* don't need a ';' but the if-statement does. Example:

    > faculty(x) = if x == 1: return x elif x < 1: return -1 else: return faculty(x-1) * x 123 
Let's create the faculty function as a more elaborate example: 

    > faculty(x) = { if x <= 2: return x; result = 2; for i=3; i<=x; i=i+1; { result = result*i;} return result; }
    > faculty(10);
    3628800
    > 10!;
    > faculty(x) = { if x <= 2: return x; result = 2; for i=3; i<=x; i=i+1; { result = result*i;} return result; }
    > faculty(10);
    3628800
    > 10!;
    3628800