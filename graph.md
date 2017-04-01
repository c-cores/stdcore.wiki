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

## Member Types
 * `struct iterator`
 * `struct const_iterator`
 * <code>typedef <a href="array">array</a>&lt;iterator&gt; links</code>
 * <code>typedef <a href="array">array</a>&lt;const_iterator&gt; const_links</code>
 * <code>typedef <a href="array">array</a>&lt;iterator&gt;::<a href="array-iterator">iterator</a> link_iterator</code>
 * <code>typedef <a href="array">array</a>&lt;const_iterator&gt;::<a href="array-iterator">iterator</a> const_link_iterator</code>
 * <code>typedef <a href="array">array</a>&lt;iterator&gt;::<a href="array-const_iterator">const_iterator</a> link_const_iterator</code>
 * <code>typedef <a href="array">array</a>&lt;const_iterator&gt;::<a href="array-const_iterator">const_iterator</a> const_link_const_iterator</code>

## Member Variables
* `value_type *data` is a pointer to the data in memory.
* `int count` keeps track of the number of elements stored in this array.
* `int capacity` keeps track of the number of elements we can store at this location in memory.

## Member Functions

### Constructor

```c++
array()
```
The default constructor, initializes `data` to `NULL`, `count` to `0` and `capacity` to `0`.

```c++
array(const value_type &value)
array(const container &store)
array(const array<value_type> &store)
```
Copy the contents of another container into this array.

```c++
array(iterator left, iterator right)
array(const_iterator left, const_iterator right)
array(container::iterator left, container::iterator right)
array(container::const_iterator left, container::const_iterator right)
```
copy the elements within the iterator range [left,right) into this array.

### Utility
`static array<value_type> values(int n, ...)`
initializes and returns an array given `n` values.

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

### Slicing
```c++
slice<array<value_type> > deref()
```
wraps this array with a [slice](slice). This is particularly useful if an algorithm gives you a container filled with iterators. You can convert it into a [slice](slice) with a single call to this function.

```c++
array<int> idx()
```
If this container is filled with iterators, it returns the index of each iterator.

```c++
slice<range<iterator> > sub(int start, int end)
slice<range<const_iterator> > sub(int start, int end) const
array<value_type> subcpy(int start, int end) const
```
returns a [slice](slice) or copy of the elements within the range [`start`,`end`).

```c++
slice<range<iterator> > sub(int start)
slice<range<const_iterator> > sub(int start) const
array<value_type> subcpy(int start) const
```
returns a [slice](slice) or copy of this container of the elements after `start`.

```c++
slice<range<iterator> > sub()
slice<range<const_iterator> > sub() const
array<value_type> subcpy()
```
returns a [slice](slice) or copy of all the elements in this container.

```c++
static slice<range<const_iterator> > sub(iterator start, iterator end)
static slice<range<const_iterator> > sub(const_iterator start, const_iterator end)
```
returns a [slice](slice) of all the elements within the range [`start`,`end`) of a range container.

```c++
array<container::iterator> sample(container &c)
array<container::const_iterator> sample(const container &c)
```
uses the values of the range container as indices into `c`. Returns another range container with the indexed value from `c`.

### Modifiers
```c++
void alloc_front(unsigned int n = 1)
void alloc_back(unsigned int n = 1)
```
This expands the array `n` elements into the pre-allocated `capacity` if there is enough, placing the new elements at the beginning or end of the array. Otherwise, it reallocates the array with some additional `capacity`.

```c++
void alloc_back_unsafe(unsigned int n = 1)
```
This assumes that there is enough `capacity` to expand the array size without reallocation. This is used internally.

```c++
static void drop(iterator start, iterator end)
```
This deletes a range of array iterators from its parent container.

```c++
void drop(int start, int end)
```
This deletes a range of elements from this array from `start` to `end`.

```c++
void drop_back(int n = 1)
void drop_front(int n = 1)
```
deletes `n` elements from the beginning or end of the array.

```c++
static array<value_type> pop(iterator start, iterator end)
```
removes a range of elements from its parent array and places them in a new array which is then returned to the user.

```c++
array<value_type> pop(int start, int end)
```
removes a range of elements from this array and places them in a new array which is then returned to the user.

```c++
array<value_type> pop_back(int n = 1)
array<value_type> pop_front(int n = 1)
```
removes `n` elements from the front or back of this array and places them in a new array which is then returned to the user.

```c++
void push_back(value_type v)
void push_front(value_type v)
```
place a new element on the front or back of the array, resizing the array if necessary. See `alloc_front()` and `alloc_back()`.

```c++
void push_back_unsafe(value_type v)
```
place a new element on the back of the array, assuming that there is enough space. See `alloc_back_unsafe()`.

```c++
void append_back(const container &c)
void append_front(const container &c)
```
place all of the elements in `c` on the front or back of the array, resizing the array if necessary.

```c++
void append_back_unsafe(const container &c)
```
place all of the elements in `c` on the back of the array assuming there is enough space. See `alloc_back_unsafe`.

```c++
static void replace(iterator start, iterator end, value_type v)
static void replace(iterator start, iterator end, const container &c)
```
replace the elements in the range [start,end) in their parent container with either the value `v` or all of the elements in the container `c`.

```c++
void replace(int start, int end, value_type v)
void replace(int start, int end, const container &c)
```
replace the elements in the range [start,end) in this array with either the value `v` or all of the elements in the container `c`.

```c++
void replace_back(int n, const value_type &v)
void replace_back(int n, const container &c)
void replace_front(int n, const value_type &v)
void replace_front(int n, const container &c)
```
replace the first or last `n` elements of this array with either the value `v` or all of the elements in the container `c`.

```c++
void swap(array<value_type> &arr)
```
swaps the contents of this container with another.

```c++
void resize(int n, const value_type &v = value_type())
```
resize the container to a `count` of `n` elements, adding elements of `v` on the back or deleting elements from the back if necessary.

```c++
void reserve(int n)
```
ensure that the `capacity` of this array is at least `n` by allocating more memory if necessary.

```c++
void extend(int n)
```
add `n` to the current `capacity` by allocating more memory.

```c++
void clear()
```
clear all of the elements out of the array. The array stays allocated.

```c++
void release()
```
clear all of the elements out of the array and de-allocate it.

```c++
array<value_type> &operator=(const container &c)
array<value_type> &operator=(const array<value_type> &c)
```
sets the contents of this container equal the contents of another.

## Non-Member Functions
### Arithmetic
```c++
array<value_type> &operator<<(array<value_type> &os, const container &c)
array<value_type> &operator<<(array<value_type> &os, const value_type &v)
```
insert either the value `v` or all of the elements of the container `c` onto the end of the array.

```c++
array<value_type> operator+(const array<value_type> &os, const container &c)
array<value_type> operator+(const array<value_type> &os, const value_type &v)
```
combine the elements of two containers and return the result. This doesn't affect either container.

### Comparison
```c++
bool operator==(array<value_type1> a1, array<value_type2> a2)
bool operator!=(array<value_type1> a1, array<value_type2> a2)
bool operator<(array<value_type1> a1, array<value_type2> a2)
bool operator>(array<value_type1> a1, array<value_type2> a2)
bool operator<=(array<value_type1> a1, array<value_type2> a2)
bool operator>=(array<value_type1> a1, array<value_type2> a2)
```
Compares two arrays by comparing each element from the beginning until a difference is found.

```c++
bool operator==(array<value_type1> a1, core::slice<container2> a2)
bool operator!=(array<value_type1> a1, core::slice<container2> a2)
bool operator<(array<value_type1> a1, core::slice<container2> a2)
bool operator>(array<value_type1> a1, core::slice<container2> a2)
bool operator<=(array<value_type1> a1, core::slice<container2> a2)
bool operator>=(array<value_type1> a1, core::slice<container2> a2)
bool operator==(core::slice<container1> a1, array<value_type2> a2)
bool operator!=(core::slice<container1> a1, array<value_type2> a2)
bool operator<(core::slice<container1> a1, array<value_type2> a2)
bool operator>(core::slice<container1> a1, array<value_type2> a2)
bool operator<=(core::slice<container1> a1, array<value_type2> a2)
bool operator>=(core::slice<container1> a1, array<value_type2> a2)
```
Compares an array to a generic slice by comparing each element from the beginning until a difference is found.

```c++
bool operator==(array<value_type1> a1, range<value_type2> a2)
bool operator!=(array<value_type1> a1, range<value_type2> a2)
bool operator<(array<value_type1> a1, range<value_type2> a2)
bool operator>(array<value_type1> a1, range<value_type2> a2)
bool operator<=(array<value_type1> a1, range<value_type2> a2)
bool operator>=(array<value_type1> a1, range<value_type2> a2)
bool operator==(range<value_type1> a1, array<value_type2> a2)
bool operator!=(range<value_type1> a1, array<value_type2> a2)
bool operator<(range<value_type1> a1, array<value_type2> a2)
bool operator>(range<value_type1> a1, array<value_type2> a2)
bool operator<=(range<value_type1> a1, array<value_type2> a2)
bool operator>=(range<value_type1> a1, array<value_type2> a2)
```
Compares an array to a range by comparing each element from the beginning until a difference is found.

## Examples

```c++
#include <std/ascii_stream.h>
#include <std/array.h>

using namespace core;

int main()
{
    array<int> arr = range<int>(0, 10);
    cout << arr << endl;
    return 0;
}
```
