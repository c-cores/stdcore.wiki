[std/hash_set.h](https://github.com/nbingham1/stdcore/blob/master/std/hash_set.h)

* [Member Types](#member-types)
* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)
    * [Utility](#utility)
    * [Iterators](#iterators)
    * [Accessors](#accessors)
    * [Modifiers](#modifiers)

***
<pre>
template &lt;class key_type, uint32_t (*hash_func)(const char *,int,uint32_t)&gt;
struct hash_set : <a href="list">list</a>&lt;<a href="pair">pair</a>&lt;int, key_type&gt; &gt;
</pre>

This structure implements hash set. It uses a linked list of keys bucketed using a dynamic array of list iterators.

## Member Types
* <code>typedef <a href="list">list</a>&lt;<a href="pair">pair</a>&lt;int, key_type&gt; &gt; super</code>  allows generic wrappers to access this container's inherited class type.
* <code>typedef key_type type</code> allows generic wrappers to access this container's `key_type`
* <code>hash_set::<a href="hash_set-iterator">iterator</a></code> allows you to step through the elements in this set in hash value order.
* <code>hash_set::<a href="hash_set-const_iterator">const_iterator</a></code> allows you to step through the elements in this set in hash value order.

## Member Variables
* <code><a href="array">array</a>&lt;<a href="#member-types">super</a>::<a href="list-iterator">iterator</a>&gt; buckets</code> keeps track of the locations of each bucket in the list.
* <code>uint32_t salt</code> is a random value added onto each hash to increase hashing security for sensitive applications.
* <code>int shift</code> represents the number of bits to shift the hash value down to get a bucket index.
* <code>int count</code> keeps track of the number of elements in this set.

## Member Functions

### Constructor

```c++
hash_set()
```
The default constructor, initializes `buckets` to a size of `16` elements pointing to `begin()`, producing a `shift` of `28` bits. `count` is initialized to `0` and `salt` is given a random value using `rand()`. 

### Utility
`int size()`
Returns `count`.

### Iterators
```c++
iterator begin()
const_iterator begin() const
```
Returns an iterator to the first element.

```c++
iterator end()
const_iterator end() const
```
returns an iterator to one after the last element.

```c++
iterator rbegin()
const_iterator rbegin() const
```
returns an iterator to the last element.

```c++
iterator rend()
const_iterator rend() const
```
returns an iterator to one before the first element.

```c++
iterator at(int i)
const_iterator at(int i) const
```
returns an iterator to the `i`th element.

### Accessors
`value_type &front()`
Returns the value of the first element.

`value_type &back()`
Returns the value of the last element.

`value_type &get(int i)`
Returns the value of the `i`th element.

`value_type *ptr(int i)`
Returns a pointer to the `i`th element.

`value_type &operator[](int i)`
Returns the value of the `i`th element.

### Modifiers
```c++
iterator insert(const key_type &key)
```
This places the given key into the hash set. It calculates the hash using `hash_func`, then uses the hash to look up the associated bucket. It then places the key into the list within the bucket range in sorted order with respect to the hash. This also increases the number of buckets if necessary, re-bucketing the keys.

```c++
iterator find(const key_type &key)
const_iterator find(const key_type &key)
```
This looks for a particular key in the set using a hash computed using `hash_func`.

```c++
int count_all(const key_type &key)
```
Computes the number of elements in this set equal to `key`.

```c++
bool contains(const key_type &key)
```
Checks to see if an element of `key` can be found in this set.

