[std/graph.h](https://github.com/nbingham1/stdcore/blob/master/std/graph.h)

* [Member Types](#member-types)
* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)
    * [Utility](#utility)
    * [Iterators](#iterators)
    * [Accessors](#accessors)
    * [Slicing](#slicing)
    * [Modifiers](#modifiers)
* [Non-Member Functions](#non-member-functions)
    * [Arithmetic](#arithmetic)
    * [Comparison](#comparison)
* [Examples](#examples)

***
<pre>
template &lt;class value_type&gt;
struct graph
</pre>

This structure implements a graph of labeled nodes with unlabeled arcs. The nodes are stored as a linked list and the arcs are stored as an array of iterators at each graph node.

> We use a linked list to store the nodes so that the arcs aren't invalidated every time we add or remove a node. Furthermore, the arcs are unlabeled because a graph with labeled arcs can be implemented by a bipartite graph with unlabeled arcs.

## Member Types
 * <code>struct <a href="graph-iterator">iterator</a></code>
 * <code>struct <a href="graph-const_iterator">const_iterator</a></code>
 * <code>typedef <a href="array">array</a>&lt;iterator&gt; links</code>
 * <code>typedef <a href="array">array</a>&lt;const_iterator&gt; const_links</code>
 * <code>typedef <a href="array">array</a>&lt;iterator&gt;::<a href="array-iterator">iterator</a> link_iterator</code>
 * <code>typedef <a href="array">array</a>&lt;const_iterator&gt;::<a href="array-iterator">iterator</a> const_link_iterator</code>
 * <code>typedef <a href="array">array</a>&lt;iterator&gt;::<a href="array-const_iterator">const_iterator</a> link_const_iterator</code>
 * <code>typedef <a href="array">array</a>&lt;const_iterator&gt;::<a href="array-const_iterator">const_iterator</a> const_link_const_iterator</code>
 * `struct end_node`
 * `struct node`

## Member Variables
* `end_node left, right` implements the linked list of nodes

## Member Functions

### Constructor

```c++
graph()
```
The default constructor sets up the linked list of nodes the same way <code><a href="index_list">index_list</a></code> does.

```c++
graph(const graph<value_type> &copy)
```
Copy the contents of another graph into this one.

### Utility
`void clear()`
Deletes all of the nodes in this graph, making it empty.

`int size()`
Returns the number of nodes in this graph.

### Iterators
```c++
iterator begin()
const_iterator begin() const
```
Returns an iterator to the first node in the list.

```c++
iterator end()
const_iterator end() const
```
returns an iterator to one after the last node in the list.

```c++
iterator rbegin()
const_iterator rbegin() const
```
returns an iterator to the last node in the list.

```c++
iterator rend()
const_iterator rend() const
```
returns an iterator to one before the first node in the list.

```c++
links next(const links &curr)
const_links next(const const_links &curr)
```
Get the nodes proceeding one or more nodes in `curr` in the graph by following outgoing arcs.

```c++
links prev(const links &curr)
const_links prev(const const_links &curr)
```
Get the nodes preceding one or more nodes in `curr` in the graph by following incoming arcs.

```c++
map<iterator, array<link_iterator> > next_conj(links curr)
```
Map each node proceeding one or more nodes in `curr`, to the nodes it proceeds.

```c++
map<iterator, array<link_iterator> > prev_conj(links curr)
```
Map each node preceding one or more nodes in `curr`, to the nodes it preceeds.

### Modifiers
```c++
iterator insert(const value_type &value)
```
Create a new node in the graph.

```c++
graph<value_type> &operator=(const graph<value_type> &copy)
```
Copy one graph to another.

```c++
void update_index(end_node *loc)
```
Update the node indices after modifying the graph.
