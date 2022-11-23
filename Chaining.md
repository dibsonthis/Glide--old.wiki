A core feature of Glide is the ability to chain multiple statements together using the _->_ (injection) operator.

You can inject values into both operators and functions.

# Operator Injection

Values can be injected into an operator _as long as it is partial_, meaning that at least one of its operands is missing. Injecting into a fully formed operator will result in an error.

```c++
5 -> *2 // 10
10 -> /4 // 2.5
10 -> 4/ // 0.4
(10, 10) -> + // 20
```

# Function Injection

Values can also be injected into functions. Each injection will latch that value to the first available function parameter, until all parameters are met and the function is evaluated. This is covered in more detail in the [Functions](https://github.com/dibsonthis/Glide/wiki/Functions) section.

```c++
10 -> double // 20
10 -> double -> add_5 // 25
10 -> double -> add_5 -> subtract[2] // 23
```