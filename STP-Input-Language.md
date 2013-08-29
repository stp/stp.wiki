# Introduction

STP is an efficient decision procedure for the validity (or satisfiability) of formulas from a quantifier-free many-sorted theory of fixed-width bitvectors and (non-extensional) one-dimensional arrays. The functions in STP's input language include concatenation, extraction, left/right shift, sign-extension, unary minus, addition, multiplication, (signed) modulo/division, bitwise Boolean operations, if-then-else terms, and array reads and writes. The predicates in the language include equality and (signed) comparators between bitvector terms.

The basic architecture of STP essentially follows the idea of word-level preprocessing followed by translation to SAT (We use MINISAT and CRYPTOMINISAT). In particular, we introduce several new heuristics for the preprocessing step, including abstraction-refinement in the context of arrays, a new bitvector linear arithmetic equation solver, and some interesting simplifications. These heuristics help us achieve several magnitudes of order performance over other tools, and also over straight-forward translation to SAT. STP has been heavily tested on thousands of examples sourced from various real-world applications such as program analysis and bug-finding tools like EXE, and equivalence checking tools and theorem-provers.

The file based input formats that STP reads are the: CVC, SMT-LIB1, and SMT-LIB2 formats. The SMT-LIB2 format is the recommended file format, because it is parsed by all modern bitvector solvers. STP implements a subset of the SMT-LIB2 language; not all SMT-LIB2 features are implemented.

# Input Formats accepted by STP

STP uses the file extension to select the appropriate parser, but this can be overridden by command line options (use `-h` to see the command line options). Files with a *cvc* extension automatically cause STP to use the CVC parser, the *smt* extension triggers the SMT-LIB1 parser, and the *smt2* extension triggers the SMT-LIB2 parser.

## SMT-LIB2 language

STP supports the SMT-LIB1 and SMT-LIB2 formats. See the SMT-LIB [website](http://combination.cs.uiowa.edu/smtlib/) for a formal description of the languages. We give some of the SMT-LIB2 bitvector operations below. The bitvector operations and all of their semantics are given at the SMT-LIB2 website [here](http://goedel.cs.uiowa.edu/smtlib/logics/QF_BV.smt2).

### Header

The SMT-LIB2 format uses a header to tell the solver which type of problem is coming,  the header needed is:

```
(set-logic QF_ABV)
(set-info :smt-lib-version 2.0)
```

`QF_BV` is for bit-vector problems, `QF_ABV` is for bit-vector and array problems. 


### Declarations

Bit-vector expressions (or terms) are constructed out of bit-vector constants, bit-vector variables and the functions listed below. In STP all variables have to declared before the point of use. An example declaration of a bit-vector variable of length, say 32, is as follows:

```
(declare-fun x () (_ BitVec 32))
```

An example of an array declaration with 32 bit indices, and 7 bit results is:

```
(declare-fun a () (Array (_ BitVec 32) (_ BitVec 7)))
```

### Functions and Terms

Bit-vector variables (or terms) of length 0 are not allowed. Bit-vector constants can be represented in binary or hexadecimal format. The rightmost bit is called the least significant bit (LSB), and the leftmost bit is the most significant bit (MSB). The index of the LSB is 0, and the index of the MSB is *n*-1 for an *n*-bit constant. This convention naturally extends to all bit-vector expressions. Following are some examples of bit-vector constants:

```
#b0000111101010000
#x0f50.
```

The Bit-vector implementation in STP supports a very large number of functions and predicates. The functions are categorized into word-level functions, bitwise functions, and arithmetic functions. Let *t*1, *t*2, ..., *tm* denote some arbitrary bitvector terms. 

**The word level functions are:**

| Name           | Symbol       | Example                        |
| -------------- | ------------ | ------------------------------ |
| Concatenation  | `concat`     | `(concat (_ bv0 16) x)`        |
| Extraction     | `extract`    | `((_ extract 7 0) o277135888)` |
| Left shift     | `bvlshl`     | `(bvlshl x y)`                 |
| Right shift    | `bvlshr`     | `(bvlshr x y)`                 |
| Sign extension | `sign_extend | `((_ sign_extend 24) x)`       |
| Array read     | `select`     | `(select e829 v817)`           |
| Array write    | `store`      | `(store a x y)`                |

For extraction terms, say `((_ extract i j) t)`, *n* > *i* >= *j* >= 0, where *n* is the length of *t*.

For left shift terms, `t << k` is equal to *k* 0's appended to *t*. The length of `t << k` is *n*.

For right shift terms, say `t >> k`, the term is equal to the bitvector obtained by *k* 0's followed by `t[n-1:k]`. The length of `t >> k` is *n*.


**The bitwise functions are:**

| Name        | Symbol  | Example                |
| ----------- | ------- | ---------------------- |
| Bitwise AND | `bvand` | `(bvand o1 o6)`        |
| Bitwise OR  | `bvor`  | `(bvor var29 var30)`   |
| Bitwise NOT | `bvnot` | `(bvnot (_ bv0 2000))` |
| Bitwise XOR | `bvxor` | `(bvxor e7015 e7019)`  |

The arguments of bitwise functions have the same length.

### Footer

After defining the problem, tell STP what to do. Usually this is to check the satisfiability, then to exit:

```
(check-sat)
(exit)
```

### Examples

There are many SMT-LIB2 format examples in STP's source code repository. Look for files with a *.smt2* extension [here](https://github.com/stp/stp/tree/master/tests).


## The CVC Language

In this section we describe the input language that STP expects by default.

### Declarations

Bit-vector expressions (or terms) are constructed out of bit-vector constants, bit-vector variables and the functions listed below. In STP all variables have to declared before the point of use. An example declaration of a bit-vector variable of length, say 32, is as follows:

```
x : BITVECTOR(32);
```

An example of an array declaration is as follows:

```
x_arr : ARRAY BITVECTOR(32) OF BITVECTOR(5000);
```

### Functions and Terms

Bit-vector variables (or terms) of length 0 are not allowed. Bit-vector constants can be represented in binary or hexadecimal format. The rightmost bit is called the least significant bit (LSB), and the leftmost bit is the most significant bit (MSB). The index of the LSB is 0, and the index of the MSB is *n*-1 for an *n*-bit constant. This convention naturally extends to all bit-vector expressions. Following are some examples of bit-vector constants:

```
0bin0000111101010000
0hex0f50
```

The Bit-vector implementation in STP supports a very large number of functions and predicates. The functions are categorized into word-level functions, bitwise functions, and arithmetic functions. Let *t*1, *t*2, ..., *tm* denote some arbitrary bitvector terms. 


**The word level functions are:**

| Name           | Symbol       | Example                        |
| -------------- | ------------ | ------------------------------ |
| Concatenation  | `@`          | `t1@t2@...@tm`                 |
| Extraction     | `[i:j]`      | `x[31:26]`                     |
| Left shift     | `<<`         | `0bin0011 << 3 = 0bin0011000`  |
| Right shift    | `>>`         | `0bin1000 >> 3 = 0bin0001`     |
| Sign extension | `BVSX(bv, n) | `BVSX(0bin100, 5) = 0bin11100` |
| Array read     | `[index]`    | `x_arr[t1]`                    |
| Array write    | `WITH`       | `x_arr WITH [index] := value`  |

For extraction terms, say `((_ extract i j) t)`, *n* > *i* >= *j* >= 0, where *n* is the length of *t*.

For left shift terms, `t << k` is equal to *k* 0's appended to *t*. The length of `t << k` is *n*.

For right shift terms, say `t >> k`, the term is equal to the bitvector obtained by *k* 0's followed by `t[n-1:k]`. The length of `t >> k` is *n*.


**The bitwise functions are:**

| Name         | Symbol   | Example                   |
| ------------ | -------- | ------------------------- |
| Bitwise AND  | `&`      | `t1 & t2 & t3 & ... & tm` |
| Bitwise OR   | `|`      | `t1 | t2 | t3 | ... | tm` |
| Bitwise NOT  | `~`      | `~t1`                     |
| Bitwise XOR  | `BVXOR`  | `BVXOR(t1, t2)`           |
| Bitwise NAND | `BVNAND` | `BVNAND(t1, t2)`          |
| Bitwise NOR  | `BVNOR`  | `BVNOR(t1, t2)`           |
| Bitwise XNOR | `BVXNOR` | `BVXNOR(t1, t2)`          |

It is required that all the arguments of bitwise functions have the same length


**The arithmetic functions are:**

| Name                    | Symbol     | Example                      |
| ----------------------- | ---------- | ---------------------------- |
| Bitvector add           | `BVPLUS`   | `BVPLUS(n, t1, t2, ..., tm)` |
| Bitvector multiply      | `BVMULT`   | `BVMULT(n, t1, t2)`          |
| Bitvector subtract      | `BVSUB`    | `BVSUB(n, t1, t2)`           |
| Bitvector unary minus   | `BVUMINUS` | `BVUMINUS(t1)`               |
| Bitvector divide        | `BVDIV`    | `BVDIV(n, t1, t2)` (*t*1 is the dividend, *t*2 is the divisor) |
| Signed bitvector divide | `SBVDIV`   | `SBVDIV(n, t1, t2)` (*t*1 is the dividend, *t*2 is the divisor) |
| Bitvector modulo        | `BVMOD`    | `BVMOD(n, t1, t2)` (*t*1 is the dividend, *t*2 is the divisor) |
| Signed bitvector modulo | `SBVMOD`   | `SBVMOD(n, t1, t2)` (*t*1 is the dividend, *t*2 is the divisor) |

The number of output bits must be specified (except for unary minus).

Inputs *t*1, *t*2, ..., *tm* must be of the same length.

`BVUMINUS(t)` is short-hand for `BVPLUS(n, ~t, 0bin1)` where *n* is the length of *t*.

Bitvector subtraction `BVSUB(n, t1, t2)` is shorthand for `BVPLUS(n, t1, BVUMINUS(t2))`.

STP also supports conditional terms (`IF cond THEN t1 ELSE t2 ENDIF`) where *cond* is a boolean term, *t*1 and *t*2 can be bitvector terms. This allows us to simulate multiplexors. And example is:

```
x, y : BITVECTOR(1);
QUERY(x = IF 0bin0=x THEN y ELSE BVUMINUS(y));
```

### Predicates

Following are the predicates supported by STP:

| Name                            | Symbol  | Example         |
| ------------------------------- | ------- | --------------- |
| Equality                        | `=`     | `t1 = t2`       |
| Less than                       | `BVLT`  | `BVLT(t1, t2)`  |
| Greater than                    | `BVGT`  | `BVGT(t1, t2)`  |
| Less than or equal to           | `BVLE`  | `BVLE(t1, t2)`  |
| Greater than or equal to        | `BVGE`  | `BVGE(t1, t2)`  |
| Signed less than                | `SBVLT` | `SBVLT(t1, t2)` |
| Signed greater than             | `SBVGT` | `SBVGT(t1, t2)` |
| Signed less than or equal to    | `SBVLE` | `SBVLE(t1, t2)` |
| Signed greater than or equal to | `SBVGE` | `SBVGE(t1, t2)` |


STP requires that in atomic formulas such as `x = y`, *x* and *y* are expressions of the same length. STP accepts boolean combinations of atomic formulas.

### Comments

Any line whose first character is `%` is a comment.

### Counterexamples

For invalid inputs, the `COUNTEREXAMPLE` command can be used to generate appropriate counterexamples. The generated counter example is essentially a bitwise assignment to the variables in the input.


### Some Examples

**Example 1** ilustrates the use of arithmetic, word-level, and bitwise NOT operations:

```
x : BITVECTOR(5);
y : BITVECTOR(4);
yy : BITVECTOR(3);
QUERY(
 BVPLUS(9, x@0bin0000, (0bin000@(~y)@0bin11))[8:4] = BVPLUS(5, x, 0bin000@~(y[3:2]))   
);
```

**Example 2** illustrates the use of arithmetic, word-level, and multiplexor terms:

```
bv : BITVECTOR(10);
a : BOOLEAN;
QUERY(
0bin01100000[5:3]=(0bin1111001@bv[0:0])[4:2] 
AND 
0bin1@(IF a THEN 0bin0 ELSE 0bin1 ENDIF)=(IF a THEN 0bin110 ELSE 0bin011 ENDIF)[1:0]
);
```

**Example 3** illustrates the use of bitwise operations:

```
x, y, z, t, q : BITVECTOR(1024);

ASSERT(x=~x);
ASSERT(x&y&t&z&q = x);
ASSERT(x|y = t);
ASSERT(BVXOR(x,~x)=t);
QUERY(FALSE);
```

**Example 4** illustrates the use of predicates and all the arithmetic operations:

```
x, y : BITVECTOR(8);

ASSERT(x=0hex05);
ASSERT(y = 0bin00000101);
QUERY(
BVMULT(8,x,y)=BVMULT(8,y,x)
AND
NOT(BVLT(x,y))
AND
BVLE(BVSUB(8,x,y), BVPLUS(8, x, BVUMINUS(x)))
AND 
x = BVSUB(8, BVUMINUS(x), BVPLUS(8, x,0hex01))
);
```

**Example 5** illustrates the use of shift functions

```
x, y : BITVECTOR(8);
z, t : BITVECTOR(12);

ASSERT(x=0hexff);
ASSERT(z=0hexff0);
QUERY(z = x << 4);
```