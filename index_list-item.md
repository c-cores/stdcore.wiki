[std/index_list.h](https://github.com/nbingham1/stdcore/blob/master/std/index_list.h)

* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)

***
[index_list](index_list)
* `struct item` : [end_item](index_list-end_item)

A node which contains an element in the linked list.

## Member Variables
* `value_type value` is the value that this node contains.

## Member Functions

### Constructor

```c++
item()
```
The default constructor calls the default constructor of `end_item` and leaves value unset.

```c++
item(const value_type &value)
```
Calls the default constructor of `end_item` and sets `value` directly.

