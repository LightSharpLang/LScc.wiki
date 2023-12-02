# parameters

The parameters are processed between the parentheses in the function definition

```
def foo(parameters):
end
```

comas are not required

```
def foo(int var1 int var2):
end

foo(1 2)
```

types are not required (type 'any' assumed)

```
def foo(var1, var2):
end
```

# functions

Light Sharp have different functions by default like:
```
return() Takes 0 or 1 argument
nop() Takes 0 arguments
int() Takes 1 argument
syscall() Takes 0 arguments
label() Takes 1 argument
goto() Takes 1 argument

-- What do they do?

return() returns a value and exits the function
nop() does nothing
int() call a software interrupt
syscall() call a syscall
label() creates a label
goto() jumps to a label

```