## Menu Challenge


### Christmas Tree

```
def christmasTree(n):
  a=n-1
  b=1
  for i in range(n):
    for i in range (a):
      print(' ', end = '')
    for i in range(b):
      print('*', end='')
    for i in range(a):
      print(' ', end = '')
    b+=2
    a-=1
    print()

christmasTree(5)
```

This code will print a tree that looks like:
```   
    *   
   ***
  *****
 ******* 
*********
```

It does this using three variables: a, b, and n. A determines where the spaces are put. After it prints every line, we subtract one from the variable so that it will print one less space on each line. B determines where the stars are put, we add two to this variable after each line so that it prints two more stars each line. N determines how many lines the tree will be. Since we picked 5, the tree will be 5 lines tall. 