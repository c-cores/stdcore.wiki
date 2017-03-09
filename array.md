[std/array.h](https://github.com/nbingham1/stdcore/blob/master/std/array.h)

* [Member Types](#member-types)
* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)
    * [Utility](#utility)
    * [Iterators](#iterators)
    * [Accessors](#accessors)
    * [Slicing](#slicing)
    * [Modifiers](#modifiers)
* [Non-Member Variables](#non-member-variables)
    * [Comparison](#comparison)
* [Examples](#examples)

***
`template <class value_type> struct array`

This structure implements dynamic array.

## Member Types
* `typedef value_type type` so that generic wrappers can access this containers `value_type`
* [array::iterator](array-iterator)
* [array::const_iterator](array-const_iterator)

## Member Variables
* `value_type *data` is a pointer to the data in memory.
* `int count` keeps track of the number of elements stored in this array.
* `int capacity` keeps track of the number of elements we can store at this location in memory.

## Member Functions

### Constructor

#### `array()`
The default constructor, initializes `data` to `NULL`, `count` to `0` and `capacity` to `0`.

#### Copy Constructors
```c++
array(const value_type &value)
array(const container_type &store)
array(const array<value_type> &store)
```

#### Range Constructor
```c++
array(iterator left, iterator right)
array(const_iterator left, const_iterator right)
array(typename container_type::iterator left, typename container_type::iterator right)
array(typename container_type::const_iterator left, typename container_type::const_iterator right)
```

### Utility
Basic functions necessary for algorithm execution.
#### `int size()`
returns the number of values in this range: `finish-start`.

### Iterators
#### `const_iterator begin()`
returns an iterator to the first element.

#### `const_iterator end()`
returns an iterator to one after the last element.

#### `const_iterator rbegin()`
returns an iterator to the last element.

#### `const_iterator rend()`
returns an iterator to one before the first element.

#### `const_iterator at(int i)`
returns an iterator to the `i`th element.

### Accessors
#### `value_type front()`
Returns the value of the first element: `start`.

#### `value_type back()`
Returns the value of the last element: `finish-1`.

#### `value_type get(int i)`
Returns the value of the `i`th element: `start+i`.

#### `value_type operator[](int i)`
Returns the value of the `i`th element: `start+i`.

### Slicing
#### `slice<range<value_type> > deref()`
wraps this range with a [slice](slice). This is particularly useful if an algorithm gives you a container filled with iterators. You can convert it into a [slice](slice) with a single call to this function.

#### `range<int> idx()`
This is orthogonal to `deref()`. If this container is filled with iterators, it returns the index of each iterator.

#### `slice<range<iterator> > sub(int start, int end)`
returns a [slice](slice) of this container of the elements within the range [`start`,`end`).

#### `slice<range<iterator> > sub(int start)`
returns a [slice](slice) of this container of the elements after `start`.

#### `slice<range<iterator> > sub()`
returns a [slice](slice) of all the elements in this container.

#### `static slice<range<const_iterator> > sub(const_iterator start, const_iterator end)`
returns a [slice](slice) of all the elements within the range [`start`,`end`) of a range container.

#### `range<value_type> subcpy(int start, int end)`
see above. This returns a copy instead of a [slice](slice).

#### `range<value_type> subcpy(int start)`
see above. This returns a copy instead of a [slice](slice).

#### `range<value_type> subcpy()`
see above. This returns a copy instead of a [slice](slice).

#### `range<typename container::iterator> sample(container &c)`
uses the values of the range container as indices into `c`. Returns another range container with the indexed value from `c`.

### Modifiers
#### `void swap(range<value_type> &root)`
swaps the contents of this range container with another.

#### `range<value_type> &operator=(const range<value_type> &root)`
sets the contents of this range container equal the contents of another.

## Non-Member Functions
### Comparison

#### range/range
```c++
bool operator==(range<value_type1> s1, range<value_type2> s2)
bool operator!=(range<value_type1> s1, range<value_type2> s2)
bool operator<(range<value_type1> s1, range<value_type2> s2)
bool operator>(range<value_type1> s1, range<value_type2> s2)
bool operator<=(range<value_type1> s1, range<value_type2> s2)
bool operator>=(range<value_type1> s1, range<value_type2> s2)
```
Compares two range containers by comparing `start` followed by `finish`.

#### range/slice
```c++
bool operator==(range<value_type1> s1, core::slice<container2> s2)
bool operator!=(range<value_type1> s1, core::slice<container2> s2)
bool operator<(range<value_type1> s1, core::slice<container2> s2)
bool operator>(range<value_type1> s1, core::slice<container2> s2)
bool operator<=(range<value_type1> s1, core::slice<container2> s2)
bool operator>=(range<value_type1> s1, core::slice<container2> s2)
bool operator==(core::slice<container1> s1, range<value_type2> s2)
bool operator!=(core::slice<container1> s1, range<value_type2> s2)
bool operator<(core::slice<container1> s1, range<value_type2> s2)
bool operator>(core::slice<container1> s1, range<value_type2> s2)
bool operator<=(core::slice<container1> s1, range<value_type2> s2)
bool operator>=(core::slice<container1> s1, range<value_type2> s2)
```

Compares a range container to a generic slice by calling `compare()`.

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
