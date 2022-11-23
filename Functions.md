Functions in Glide are all lambdas, there is currently no other way to define a function. This is done to make the language more concrete and concise.

# Declaring a function

```c++
func1 = [] => { print["Hello"] }

func2 = [x] => { print[x] }

func3 = [x y] => { x + y }
```

Notice that functions do not need a return statement. They simply return whatever is on the function frame stack.

# Calling functions

Glide allows you to call functions in two different ways:

### Bracket notation

```c++
add_5 = [a] => { a + 5 }

add_5[4] // 9
```

### Injection

```c++
add_5 = [a] => { a + 5 }

4 -> add_5 // 9
```

You can inject multiple values into a function through a comma separated list:

```c++
add = [a b] => { a + b }

(4, 5) -> add // 9
```

# Currying

Functions in Glide can be partial, meaning that we can load them with fewer than required arguments and return a partial function:

```c++
add = [a b] => { a + b }

add_5 = add[5]
```

In the example above, the function _add_ was loaded with the argument 5, which attached itself to the first parameter _a_. But no argument for parameter _b_ was provided. This operation will return back a partial function that expects 1 more argument before evaluation:

```c++
add_5[10] // 15
```

Once the required number of arguments are provided, the function gets evaluated and returns a result.

