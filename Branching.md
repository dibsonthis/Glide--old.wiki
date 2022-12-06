Glide supports branching through if statements/blocks.

# If Statement

```c++
x = 12

if [x > 10] => { print["YAY"] }
```

# If Block

If blocks act as switch statements and if/else if/else blocks combined. Once a case is matched, the code block is evaluated and the if block exits. If no matching statement is found, the default code block is evaluated.

The _default_ case can also be omitted altogether.

```c++
x = 12

if => {
   x < 10: { print["Lower"] }
   x > 10: { print["Higher"] }
   default: { print["Exact"] }
}
```

# Using If Statements/Blocks to assign variables

You can use if statements/blocks to assign variables based on the result of the conditional:

```c++
x = 0
y = if [x < 10] => { 100 }
```

It's advised you avoid using an if statement alone to define a new variable, because if the conditional is not met, an error will be raised. Always prefer to use an if block with a default case:

```c++
x = 0
y = if => {
      x < 10: { 100 }
      x > 10: { 200 }
      default: { 0 }
}
```