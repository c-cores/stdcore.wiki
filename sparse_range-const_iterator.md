[std/sparse_range.h](https://github.com/nbingham1/stdcore/blob/master/std/sparse_range.h)

* [Member Types](#member-types)
* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)
    * [Utility](#utility)
    * [Accessors](#accessors)
    * [Iteration](#iteration)
    * [Comparison](#comparison)
    * [Slicing](#slicing)
* [Examples](#examples)

***
`struct const_iterator`

Points to a location in a range container.

## Member Types
* `typedef value_type type` so that generic wrappers can access the parent container's `value_type`

## Member Variables
* `const sparse_range<value_type, step_type> *root` is a pointer to the parent container.
* `value_type value` is the location of this iterator designated by value.

## Member Functions

### Constructor

#### `const_iterator()`
The default constructor. `root` is set to `NULL`.

#### `const_iterator(const sparse_range<value_type, step_type> *root, value_type value)`
This sets `root` and `value` directly. It's protected member that should only be used by the parent container.

### Utility
Basic functions necessary for algorithm execution.
#### `operator bool()`
check's whether this iterator points to a valid value in the range container.

### Accessors

#### `value_type operator*()`
return's this iterator's value.

#### `const value_type *operator->()`
The dot operator for this iterator's value.

#### `const value_type *ptr()`
return's a pointer to this iterator's value.

#### `value_type get()`
return's this iterator's value.

#### `const_iterator &ref()`
This is a placeholder function. It just returns the same iterator.

#### `int idx()`
return's the current index of this iterator. `value - start`

### Iteration

#### `const_iterator &operator++()`
Increments the iterator to the next `value` by adding `step`.

#### `const_iterator &operator--()`
Decrements the iterator to the previous `value` by subtracting `step`.

#### `const_iterator &operator+=(int n)`
Increments the iterator by `n` `step`s.

#### `const_iterator &operator-=(int n)`
Decrements the iterator by `n` `step`s.

#### `const_iterator operator+(int n)`
Returns the iterator `n` `step`s ahead of this one.

#### `const_iterator operator-(int n)`
Returns the iterator `n` `step`s behind this one.

### Comparison

#### `bool operator==(const_iterator i)`
Checks equality between iterators.

#### `bool operator!=(const_iterator i)`
Checks inequality between iterators.

#### `int operator-(const_iterator i)`
Returns the number of elements between `i` and this iterator.

### Slicing

#### `slice<range<const_iterator> > sub(int length)`
Returns a slice starting at this iterator with length `length`.

#### `range<value_type> subcpy(int length)`
Returns a range copy starting at this iterator of length `length`.

#### `slice<range<const_iterator> > sub()`
Returns a slice from this iterator to the end of the container.

#### `range<value_type> subcpy()`
Returns a range copy from this iterator to the end of the container.

## Examples

```c++
#include <std/ascii_stream.h>
#include <std/sparse_range.h>

using namespace core;

int main()
{
    sparse_range<int> f(3, 15, 3);
    for (sparse_range<int>::iterator i = f.begin(); i != f.end(); i++)
        cout << i.idx() << ": " << *i << endl;
    return 0;
}
```

```
0: 3
1: 6
2: 9
3: 12
```