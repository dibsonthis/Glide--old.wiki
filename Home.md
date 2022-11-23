This wiki is currently under construction, and will periodically be updated with documentation and when new features are released.

# Core

* [Lists](https://github.com/dibsonthis/Glide/wiki/Lists)
* [Objects](https://github.com/dibsonthis/Glide/wiki/Objects)
* [Functions](https://github.com/dibsonthis/Glide/wiki/Functions)
* [Branching](https://github.com/dibsonthis/Glide/wiki/Branching)
* [Loops](https://github.com/dibsonthis/Glide/wiki/Loops)
* [Chaining](https://github.com/dibsonthis/Glide/wiki/Chaining)

## Built-in Functions

* **_import_** - imports a Glide module into the current file as an object
* **_use_** - imports a Glide module's local scope into the current scope
* **_print_** - prints to standard out
* **_type_** - returns a variable's type
* **_address_** - returns a variable's memory address as an integer
* **_shape_** - returns an object containing the core details of either an object or a function
* **_var_** - creates a variable dynamically in the local scope
* **_var_out_** - creates a variable dynamically in the outer frame (useful if we need to create a variable from within a function in the caller scope
* **_delete_** - deletes a variable from the local scope
* **_delete_prop_** - deletes a property from an object
* **_out_** - places a value on the outer frame stack (useful when outputting a value from inside a block)
* **_to_string_** - casts a value as a string
* **_to_int_** - casts a value as an integer
* **_to_float_** - casts a value as a float
* **_to_list_** - casts a value as a list
* **_time_** - returns the current Unix time (in ms) as an integer
* **_read_** - reads a specified file and returns a string
* **_write_** - writes to a specified file, overwriting any preexisting content
* **_append_** - appends to a specified file without overwriting any preexisting content
* **_frame_** - returns an object containing the current frame's state, including the local and global scope, as well as the stack


# Standard Library