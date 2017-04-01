[std/slice.h](https://github.com/nbingham1/stdcore/blob/master/std/slice.h)

* [Member Types](#member-types)
* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)
    * [Utility](#utility)
    * [Accessors](#accessors)
    * [Iteration](#iteration)
    * [Comparison](#comparison)
    * [Slicing](#slicing)
    * [Modifiers](#modifiers)
* [Examples](#examples)

***
[slice](slice)
 * `struct iterator : container::iterator`

Wraps an iterator from the base container to point to a location in a slice.

## Member Types
 * <code>typedef container::iterator::type iter_type</code> is a quick alias to get to the original iterator's data type.
 * <code>typedef <a href="https://github.com/nbingham1/stdcore/wiki/slice#non-member-types">elem_type</a>&lt;container::iterator::type&gt;::type type</code> so that generic wrappers can access the parent container's `value_type`

## Member Functions

### Constructor

```c++
iterator()
```
The default constructor. `root` is set to `NULL` and `index` to `0`.

```c++
iterator(array<value_type> *root, int index)
```
This sets `root` and `index` directly. It's protected member that should only be used by the parent container.

### Utility
`operator bool()`
checks whether this iterator points to a valid value in the array container.

### Accessors

`value_type &operator*()`
returns this iterator's value.

`value_type *operator->()`
The dot operator for this iterator's value.

`value_type *ptr()`
returns a pointer to this iterator's value.

`value_type &get()`
returns this iterator's value.

`iterator &ref()`
This is a placeholder function. It just returns the same iterator.

`int idx()`
returns the current index of this iterator. `value - start`

### Iteration

`iterator &operator++()`
Increments the iterator to the next `index`.

`iterator &operator--()`
Decrements the iterator to the previous `index`.

`iterator &operator+=(int n)`
Increments the iterator by `n`.

`iterator &operator-=(int n)`
Decrements the iterator by `n`.

`iterator operator+(int n)`
Returns the iterator `n` elements ahead of this one.

`iterator operator-(int n)`
Returns the iterator `n` elements behind this one.

### Comparison

```c++
bool operator==(iterator i)
bool operator!=(iterator i)
bool operator<(iterator i)
bool operator>(iterator i)
bool operator<=(iterator i)
bool operator>=(iterator i)
bool operator==(const_iterator i)
bool operator!=(const_iterator i)
bool operator<(const_iterator i)
bool operator>(const_iterator i)
bool operator<=(const_iterator i)
bool operator>=(const_iterator i)
```
Comparison operations between iterators compares `index`.

```c++
int operator-(iterator i)
int operator-(const_iterator i)
```
Returns the number of elements between `i` and this iterator.

### Slicing

```c++
slice<range<iterator> > sub(int length)
array<value_type> subcpy(int length)
```
Returns a slice or copy starting at this iterator for a given `length`.

```c++
slice<range<iterator> > sub()
array<value_type> subcpy()
```
Returns a slice or copy from this iterator to the end of the container.

### Modifiers

```c++
void alloc(int n = 1)
```
allocate `n` new spaces at this index. The new spaces appear <b>before</b> the current value at this index.

```c++
void drop(int n = 1)
```
Deletes all elements in the range [this, this+n).

```c++
array<value_type> pop(int n = 1)
```
Pull all elements in the range [this, this+n) out of this array and into their own.

```c++
void push(value_type v)
```
Places the value `v` into the array before the element pointed at by this iterator so that `v` is located at this iterator.

```c++
void append(const container &c)
```
Places all of the elements in `c` into the array before the element pointed at by this iterator so that the first one is located at this iterator.

```c++
void replace(int n, value_type v)
void replace(int n, const container &c)
```
replace the elements in the range [this, this+n) with the value `v` or the elements in `c`.

```c++
void swap(iterator_type i)
```
swap the values between these two iterators. The iterators are left unchanged.

```c++
iterator &operator=(iterator i)
```
set the index of this iterator equal to the index of another.

## Examples

```c++
#include <std/ascii_stream.h>
#include <std/array.h>

using namespace core;

int main()
{
    array<int> arr = array<int>::values(8, 9, 2, 4, 6, 4, 2, 8, 7);
    for (array<int>::iterator i = arr.begin(); i != arr.end(); i++)
        cout << i.idx() << ": " << *i << endl;
    arr.at(3).drop(3);
    cout << arr << endl;
    return 0;
}
```

```
0: 9
1: 2
2: 4
3: 6
4: 4
5: 2
6: 8
7: 7
{9, 2, 4, 8, 7}
```