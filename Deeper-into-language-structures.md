## loops

### while

``` C
int i;
while(i < x) {
  code
  i++;
}
```
```py
int i = 0

$while_check = i < x
label(for_loop)
$while_check$ code
$while_check$ i + 1
$while_check$ goto(for_loop)
```

### do while
``` C
int i;
do {
  code
  i++;
}while(i < x);
```
```py
int i = 0

$do_while_check= i < x
label(for_loop)
code
i + 1
$do_while_check$ goto(for_loop)
```