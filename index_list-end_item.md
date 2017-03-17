[std/index_list.h](https://github.com/nbingham1/stdcore/blob/master/std/index_list.h)

* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)

***
[index_list](index_list)
* `struct end_item`

A placeholder item to represent the boundaries of a linked list.

## Member Variables
* `end_item *next, *prev` are pointers to the contents of the list.
* `int index` is the index of this item.

## Member Functions

### Constructor

```c++
end_item()
```
The default constructor. `next` and `prev` are both set to `this` to create a cycle and `index` is set to `-1`. This way if someone tries to iterate beyond the boundaries of the list, they repeatedly just end up at the boundary.
