There are two different types of loop in Glide: for loops and while loops.

Both types of loops can be ended early using the _break_ keyword.

# While loops

```c++
i = 0

while [i < 100] => {
  i += 1
}
```

# For loops

For loops require a list to loop through.

### Simple For loop

```c++
l = [1 2 3 4 5]
for [l] => {
   print["hello\n"]
}
```

### For loop with index

```c++
l = [1 2 3 4 5]
for [l index] => {
   print[index "\n"]
}
```

### For loop with index and value

```c++
l = [1 2 3 4 5]
for [l index value] => {
   print[index "-" value "\n"]
}
```