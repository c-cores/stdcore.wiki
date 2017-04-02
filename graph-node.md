[std/graph.h](https://github.com/nbingham1/stdcore/blob/master/std/graph.h)

* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)

***
[graph](graph)
* <code>struct node : <a href="graph-end_node">end_node</a></code>

A node in a graph.

## Member Variables
* `value_type value` is the value that this node contains.
* `links next` the outgoing arcs of this node.
* `links prev` the incoming arcs of this node.

## Member Functions

### Constructor

```c++
node()
```
The default constructor calls the default constructor of `end_node` and leaves value unset.

```c++
node(const value_type &value)
```
Calls the default constructor of `end_node` and sets `value` directly.

