## Introduction

The language is compiled directly in assembly, making it a lowlevel languages.
It is defined by the fact that all types of variables are convertibles and has an 8 bytes size.
The language is customisable with the operator overloading system.

# Basic learning

L# (Simplified into LS) is made in three basic occurences:
- variables
- conditions
- functions

in LS we want to simplify coding by removing tokens when we can and make a little harmony of functions.

## Variables

What is a programming language without variables? So in LS we indeed have variables.

Variables are semi typeless, but the operators needs a type to be identified, so they are easily convertible from any type to an other:
```
"""The following code explains how variable works"""

"""defining a variable of type int without specifying the type"""
name = 0

"""defining a variable of type 'any' by specifying the type"""
any name = 0

"""converting a variable from type ptr to int"""
ptr pointer_a = 0
int pointer_a = pointer_a
```

speaking of types, here is all the types LS have:

```
any         size: 8 bytes
int         size: 8 bytes
float       size: 8 bytes
str         size: 8 bytes (is a pointer to the ascii string)
ptr         size: 8 bytes
```

you cannot define other types than those yet, and arrays aren't supported yet.

### fixed types

You can fix a type of a variable, use fix()
```
int i = 0
fix(i)

i = 0.5 <= Error
```

fix() can have multiple parameters

```
int i = 0
int j = 0
int k = 0
int l = 0

fix(i, j, k, l)
```

### signed / unsigned

You can sign and unsign a variable by using sign() and unsign() functions

```
int i = 0
sign(i)
unsign(i)
```
and seek those attributes by using the is() function

```
int i = 0
sign(i)
is(UNSIGNED, i) <= return false
in(SIGNED, i) <= return true
```

## Functions

The function definition uses the keyword 'def' and 'end' like so:
```
def start():
  code
end
```

and to call them you need to specify the name and the parameters

```
foo(param1, param2, ...)
```

### child function

A child function is a function that has a parent object:

```
int a = 0
a.foo()
```

the parent object is passed automatically as the first argument.
A chils can be declared as any types and can support any types as parameters.
yet, only one child can have a name:

```
def child toFloat(int a):
end

def child toFloat(str a):
end
```

A L# child is semi interpreted: which means that the output is different be the arguments' type

```
def child toFloat(any a):
  $isInt = a is int """ the operator 'is' is a interpreted operator,  which means that the condition will be compiled only if true """
  $isStr = a is str
  
  $isInt$ rax = intToFloat(a) """ rax is the default return variable as return() in child end the caller function """
  $isStr$ rax = strToFloat(a)
end
```

only the first defined will be found by the compiler.

To define a child in a precompiled .pclslib files you need to specify the output type:

```
float child toFloat(str a):
end
```

## Conditions:

Conditions are the center pillar of any programming language, it is what makes it dynamic and not fixed.
A condition in LS is defined and do not takes any place in memory, is it dynamic and reusable.
```
"""The following code explains the condition definition system"""

$condition_name = a == b

"""Warning a condition IS NOT a variable!"""
int a = condition_name
"""throws an error because a condition is NOT in memory nor a function!"""
```

using a condition has two different syntaxes: inline and multiline

```
int i = 1
$condition_name = 1 == i
$condition_name$ i = 2

$condition_name
 i = 3
$
```

### Else

The else statement is more like a 'not':

```
int i = 1
$condition_name = 1 == i
$!condition_name$ i = 1

means:
if (!(i == 1)) {
  i = 1
}
```

## Headings

LS have two types of headers: precompiled and normal headers
they can by included with two different keywords:

```
with "file.pclslib"
"""for precompiled headers"""

include "file.ls"
"""for classic headers in light sharp"""
```

## String Escapes

the supported string espaces characters are:
```
\n
\\
\t
\v
\'
\b
\"
\r
\0
\f
\a
```

strings are 1 bytes per character