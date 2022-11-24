Welcome to the Glide documentation wiki! Here you will find everything you need to know to start writing Glide programs.

**Disclaimer**: Glide is still a work in progress and by no means a complete language. So this documentation is bound to change as the language is developed.

# Core

* [Lists](https://github.com/dibsonthis/Glide/wiki/Lists)
* [Objects](https://github.com/dibsonthis/Glide/wiki/Objects)
* [Functions](https://github.com/dibsonthis/Glide/wiki/Functions)
* [Branching](https://github.com/dibsonthis/Glide/wiki/Branching)
* [Loops](https://github.com/dibsonthis/Glide/wiki/Loops)
* [Chaining](https://github.com/dibsonthis/Glide/wiki/Chaining)

## Types

* _int_ - integer type (implemented as a long long)
* _float_ - float type (implemented as a double)
* _bool_ - boolean type [true | false]
* _string_ - string type
* _list_ - list type ([more information](https://github.com/dibsonthis/Glide/wiki/Lists))
* _comma_list_ - comma list type, has similarities to the list type but is mainly used when dealing with multiple value injection
* _object_ - object type ([more information](https://github.com/dibsonthis/Glide/wiki/Objects))
* _function_ - function type
* _empty_ - empty type

## Built-in Functions

* _import[path]_ - imports a Glide module into the current file as an object
* _use[path]_ - imports a Glide module's local scope into the current scope
* _print[x]_ - prints to standard out
* _type[x]_ - returns a variable's type
* _address[x]_ - returns a variable's memory address as an integer
* _shape[x]_ - returns an object containing the core details of either an object or a function
* _var[name value]_ - creates a variable dynamically in the local scope
* _var_out[name value]_ - creates a variable dynamically in the outer frame (useful if we need to create a variable from within a function in the caller scope
* _delete[var_name]_ - deletes a variable from the local scope
* _delete_prop[prop_name object]_** - deletes a property from an object
* _out[x]_ - places a value on the outer frame stack (useful when outputting a value from inside a block)
* _to_string[x]_ - casts a value as a string
* _to_int[x]_ - casts a value as an integer
* _to_float[x]_ - casts a value as a float
* _to_list[x]_ - casts a value as a list
* _time[]_ - returns the current Unix time (in ms) as an integer
* _read[path]_ - reads a specified file and returns a string
* _write[path content]_ - writes to a specified file, overwriting any preexisting content
* _append[path content]_ - appends to a specified file without overwriting any preexisting content
* _frame[]_ - returns an object containing the current frame's state, including the local and global scope, as well as the stack


# Standard Library
* [map[ func|op list ]](https://github.com/dibsonthis/Glide/wiki/Standard-Library#map-funcop-list-)
* [filter[ func|op list ]](https://github.com/dibsonthis/Glide/wiki/Standard-Library#filter-funcop-list-)
* [reduce[ func|op list ]](https://github.com/dibsonthis/Glide/wiki/Standard-Library#reduce-funcop-list-)
* [zip[ func|op list_a list_b ]](https://github.com/dibsonthis/Glide/wiki/Standard-Library#zip-funcop-list-)