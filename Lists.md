List in Glide are containers that can hold any arbitrary data type.

```c++
l = [ 1 2 4 "hello" 9 12 @{ count: 4 } [ 4 3 2 ] ]
```

List elements are not separated by commas, but must be separated by whitespace.

## Accessing list elements

The dot bracket syntax is used to access list elements:

```c++
l = [1 2 3 4]
l.[0] // 1
```

If we try to access an index which is out of range, we simply return an Empty value:

```c++
l = [1 2 3 4]
l.[45] // Empty
```

## Mutating lists

Lists are mutable and list elements can be modified at any time:

```c++
l = [1 2 3 4]
l.[1] = 100 // [1 100 3 4]
```

## Adding to lists

The most efficient way to prepend/append to a list, is via using an out of range index:

```c++
l = [1]
l.[10] = 2 // [1 2]
l.[-10] = 10 // [10 1 2]
```

Lists can also be inserted into through addition:

```c++
l = [1]
l = l + 3 // [1 3]
l = 10 + l // [10 1 3]
```

**Note: **The standard library also includes functions such as append, prepend and insert which allow for list modification.

## Length

You can access the length of a list via the _length_ property:

```c++
l = [1 2 3]
l.length // 3
```

This is useful for efficient list insertion:

```c++
l = [1]
l.[l.length] = 14 // [1 14]
```