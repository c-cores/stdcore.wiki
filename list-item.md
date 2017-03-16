[std/list.h](https://github.com/nbingham1/stdcore/blob/master/std/list.h)

* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)

***
[list](list)
* `struct item` : [end_item](list end_item)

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

