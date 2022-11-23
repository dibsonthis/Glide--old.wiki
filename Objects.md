Objects in Glide are similar in many aspects to objects found in other languages like Javascript. An object can have both properties and functions.

## Creating objects

Objects are created using the @{} syntax. The reason for this distinction, and instead of using {}, is because {} denotes a scoped block of code.

```c++
x = @{
   name: "John"
   age: 45
   say_hi: [] => { print["Hi!"] }
}
```

Object keys can be either identifiers or strings, so the below is also valid:

```c++
x = @{
   "name": "John"
   "age": 45
   "say_hi": [] => { print["Hi!"] }
}
```

This allows for dynamic object creation via string casting:

```c++
key = "height"

x = @{
   name: "John"
   age: 45
   to_string[key]: 149
}
```

## Accessing properties

Properties can be accessed through dot notation or through dot bracket notation:

```c++
x.name // John
x.["age"] // 45
```

Accessing a property that does not exist returns an Empty value:

```c++
x.address // Empty
```

## Mutating objects

Objects in Glide are mutable and their properties can be updated at any time:

```c++
x.name = "David"
x.name // David
```

Assigning a value to a property that does not exist will create that property on the object:

```c++
x.address =  "123 Test St."
x.address // 123 Test St.
```

This can be useful in situations where we need to create a property if it doesn't exist, or append to it if it does, for example:

```c++
count = @{
   a: 1
   b: 4
}

count.a += 1 // adds 1 to count.a
count.c += 1 // creates the property c as 1
```

The above works because in Glide, if we add an Empty value to a defined value, we simply return back the defined value. So adding count.c (which is empty) to 1 simply yields 1.

## Nesting

Objects can also be nested:

```c++
x = @{
   address: @{
       street: "123 Test"
       postcode: 1234
   }
}
```

## Exposed variables

Objects in Glide expose a few helper variables: _keys, _values, _items, _name

```c++
x = @{
   name: "John"
   age: 45
}

x._keys // ["name" "age"]
x._values // ["John" 45]
x._items // [@{name: "John"} @{age: 45}]
x._name // x
```

## _this_ context variable

When defining functions inside an object, these functions expose the variable _this_ which refers to the object itself. This allows functions to reference the current object and its properties:

```c++
x = @{
   first: "John"
   last: "Smith"
   get_name: [] => { this.first + " " + this.last }
}

x.get_name[] // John Smith
```