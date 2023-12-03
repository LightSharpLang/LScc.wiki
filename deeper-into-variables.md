# operators

Operators can have any names and can be created in any precompiled libs.

```
in any .pclslib file

[return type] operator [name without space]([type] parameter1, [type] parameter2):
  code in assembly
end

EXAMPLE:

int operator +(int a, int b):
  mov rax, a
  mov rdx, b
  add rax, rdx
end
```

basic operators are defined into <a href="https://github.com/LightSharpLang/LSstd">the LS standard library</a>

```
<=(any a, ptr b)  retrieve a value from a pointer
<-(any a, any b)  assign an addresss to a pointer
->(any a, any b)  assigna value to an address

+(int a, int b)  add two integers
-(int a, int b)  substract
*(int a, int b)  multiply
/(int a, int b)  divide

+(float a, float b) add two floats
-(float a, float b) substract
*(float a, float b) multiply
/(float a, float b) divide
```

in addition, operators can be used in two different ways:
- variable assignation
- mathematical expressions

```
int i = 0
i + 1
assignation of i to i + 1
modify the value of i

int j = 0
j = i + 1
mathematical expression of i + 1
doesn't modify the value of i
```

# strings

As you saw Light Sharp uses strings as comments, so how to define strings?

```
str variable = "hello world"
or
variable = "hello world"
```

and that's it