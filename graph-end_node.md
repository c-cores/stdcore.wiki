[std/graph.h](https://github.com/nbingham1/stdcore/blob/master/std/graph.h)

* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)

***
[graph](graph)
* `struct end_node`

A placeholder node to represent the boundaries of a linked list of graph nodes.

## Member Variables
* `end_item *left, *right` are pointers to the contents of the list.
* `int index` is the index of this item.

## Member Functions

### Constructor

```c++
end_item()
```
The default constructor. `left` and `right` are both set to `this` to create a cycle and `index` is set to `-1`. This way if someone tries to iterate beyond the boundaries of the list, they repeatedly just end up at the boundary.
