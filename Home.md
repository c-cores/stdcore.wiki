### Simple Containers
* <code><a href="pair">pair</a></code> is a basic structure for quickly grouping values together.
* <code><a href="implier">implier</a></code> is a key-value pair that enables mapped value containers.
* <code><a href="fill">fill</a></code> contains N duplicates of one value.
    * <code><a href="fill-const_iterator">const_iterator</a></code>
* <code><a href="range">range</a></code> contains a set of consecutive values.
    * <code><a href="range-const_iterator">const_iterator</a></code>
* <code><a href="sparse_range">sparse_range</a></code> contains a set of consecutive values separated by a certain step size.
    * <code><a href="sparse_range-const_iterator">const_iterator</a></code>

### Standard Containers
These containers implement standard ways to store and interact with different kinds of data.
* <code><a href="array">array</a></code> implements a dynamically allocated array.
    * <code><a href="array-iterator">iterator</a></code>
    * <code><a href="array-const_iterator">const_iterator</a></code>
* <code><a href="list">list</a></code> implements a doubly linked list.
    * <code><a href="list-end_item">end_item</a></code>
    * <code><a href="list-item">item</a></code>
    * <code><a href="list-iterator">iterator</a></code>
    * <code><a href="list-const_iterator">const_iterator</a></code>
* <code><a href="index_list">index_list</a></code> implements a doubly linked list with indexed elements.
    * <code><a href="index_list-end_item">end_item</a></code>
    * <code><a href="index_list-item">item</a></code>
    * <code><a href="index_list-iterator">iterator</a></code>
    * <code><a href="index_list-const_iterator">const_iterator</a></code>
* <code><a href="map">map</a></code> uses a linked list of impliers with binary search.
* <code><a href="hash_set">hash_set</a></code> uses a list of values indexed by an array of iterators.
    * <code><a href="hash_set-iterator">iterator</a></code>
    * <code><a href="hash_set-const_iterator">const_iterator</a></code>
* <code><a href="hash_map">hash_map</a></code> uses a hash_set of impliers.
* <code><a href="graph">graph</a></code> implements a basic graph with unlabeled directed arcs.

### Interface Containers
These containers serve to apply a different interface to an existing container. 
* <code><a href="slice">slice</a></code> provides a way to operate on sections of another container.
    * <code><a href="slice-iterator">iterator</a></code>
    * <code><a href="slice-const_iterator">const_iterator</a></code>

### Specialized Containers
* <code><a href="string">string</a></code> specialized container for dealing with text.
* <code><a href="bits">bits</a></code> specialized container for dealing with arbitrary binary strings.

### Input/Output
* <code><a href="file">file</a></code> wrapper of c FILE.
* <code><a href="ascii_stream">ascii_stream</a></code> buffered stream for text output.
* <code><a href="binary_stream">binary_stream</a></code> buffered stream for binary output.

### Algorithm
* <code><a href="algorithm">algorithm</a></code> basic algorithms and arithmetic on containers.
* <code><a href="sort">sort</a></code> sorting algorithms for containers.
* <code><a href="search">search</a></code> searching algorithms for containers.