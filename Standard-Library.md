A standard library is currently being built (in Glide) for Glide. Below are some of the main standard library functions:

_This section assumes the standard library has been imported as "std"._

### map[ func|op list ]

We can map through a list and apply either an operation or a function to each element to produce a new list. Map does _not_ mutate the existing list.

```c++
l = [1 2 3 4]

l -> std.map[*2] // [2 4 6 8]
```

```c++
l = [1 2 3 4]

l -> std.map[[x] => { x / 2 }] // [0.5 1 1.5 2]
```

We can expose the index value of each element:

```c++
l = [1 2 3 4]

l -> std.map[[x i] => { x + i }] // [1 3 5 7]
```

We can also expose the current list:

```c++
l = [1 2 3 4]

l -> std.map[[x i l] => { x + i + l.length }] // [5 7 9 11]
```

### filter[ func|op list ]

We can filter a list by applying either an operation or a function to each of its elements. Filter does _not_ mutate the existing list.

```c++
l = [1 2 3 4]

l -> std.filter[>2] // [3 4]
```

```c++
l = [1 2 3 4]

l -> std.filter[[x] => { x != 2 }] // [1 3 4]
```

We can expose the index value of each element:

```c++
l = [1 2 3 4]

l -> std.filter[[x i] => { i > 0 }] // [2 3 4]
```

We can also expose the current list:

```c++
l = [1 2 3 4]

l -> std.filter[[x i l] => { i < (l.length - 1) }] // [1 2 3]
```