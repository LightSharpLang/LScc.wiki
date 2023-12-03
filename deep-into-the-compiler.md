# interpreting

The compiler have an three different phases:
- tokenization
- interpretation
- compilation

The tokenization phase separate the characters in the file into a list.
Tokens follows this rule:
- if it is _[a-z][A-Z][0-9] it is a single word, a "constant"
- if it is another character it is a single word, symbols
- if is has two " or two ' is is a single word, strings
- a space always separate two words
- even an end of line is in a string, multiline strings.

The interpretation phase assign to each tokens a value

here are all the tokens and their values (C++ enum class)

```cpp
map <string, Tokentypes> tokens_dict = {
    { "def", Tokentypes::definition },
    { "end", Tokentypes::end },
    { "$", Tokentypes::condition },
    { "global", Tokentypes::global },
    { "extern", Tokentypes::_extern },
    { "include", Tokentypes::_include },
    { "with", Tokentypes::with },
    { "operator", Tokentypes::_operator }
    };
```

I omitted the ones that arent yet used or utile at this level of learning.

the interpretation of the compiler also makes the comprehension of the program better like detecting a mathematical operation and an assignation

```
with "stdlang.pclslib"

def start():
  int i = 1
  i + 1
  "is equal to typing i = i + 1"

  int j = i + 1
  "doesn't modify the value of i because it is a mathematical expression"
end
```

The compalation phase is where the program is translated in assembly, there is nothing more to say about this phase.

# options

The compiler by default shows all the options when typing

```lscc```

into the command line
but i will explain them a bit more

```
-f

choose the format between elf64, elf32, win64 and win32
for 32 bits OSes, windows and linux.

-cc

choose the calling convention between M64, SysV and SysVi386
you are free to choose them:
windows uses M64 (Microsoft 64)
Linux uses either SysV or SysVi386
```

the use of LScc is
```
lscc [a single file] (options)
```

LScc choses the best options for your system:
the format: win if lscc is executed on a windows and elf is executed on a linux
and 32 of 64 bits depends of the architecture of the host.

The start() function is the default function.
For windows a WinMain() function will be placed if the start() function is present.

# structure of the language

The structure of the language is very flexible:
- comas
- identation
-semi colon
- types...

How does that works?

## comas

comas are treated as 'separator' by the tokenizer, it is only for human interpretation, for better reading.
for a function foo() with three parameters A B and C:

```
def foo(A B C):
end
```

the compiler finds the 'def' token, then store the name of the function 'foo' then find the first parenthesis and collects constants (_[a-z][A-Z]) types and comas are ignored.

## ident

identation isn't necessary at all, as you saw, the syntax is made so we don't need identation de separate code blocks:

```
def foo():
code
end

$condition
code
$
```

## types

types are not necessary, by default a variable is of type 'any', and the type is deducted from the given value:
```
var = 0 "deducted int"
var = var2 "deducted type of var2"
var = "hello" "deducted str"
var = 0.5 "deducted float"
var = foo() "deducted any"
```