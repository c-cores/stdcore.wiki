[std/fill.h](https://github.com/nbingham1/stdcore/blob/master/std/fill.h)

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

Points to a location in a fill container.

## Member Types
* `typedef value_type type` so that generic wrappers can access the parent container's `value_type`

## Member Variables
* `const fill<value_type> *root` is a pointer to the parent container.
* `int index` is the location that this iterator points to.

## Member Functions

### Constructor
Constructs a fill, initializing its contents depending on the constructor version used. There is no default constructor.
#### `const_iterator()`
The default constructor. `root` is set to `NULL` and `index` to `0`.

#### `const_iterator(const fill<value_type> *root, int index)`
This sets `root` and `index` directly. It's protected member that should only be used by the parent container.

### Utility
Basic functions necessary for algorithm execution.
#### `operator bool()`
check's whether this iterator points to a valid position in the fill container.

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
return's `index`.

### Iteration

#### `const_iterator &operator++()`
Increments the iterator to the next `index` value.

#### `const_iterator &operator--()`
Decrements the iterator to the previous `index` value.

#### `const_iterator &operator+=(int n)`
Increments the iterator by `n`.

#### `const_iterator &operator-=(int n)`
Decrements the iterator by `n`.

#### `const_iterator operator+(int n)`
Returns the iterator `n` elements ahead of this one.

#### `const_iterator operator-(int n)`
Returns the iterator `n` elements behind this one.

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

#### `fill<value_type> subcpy(int length)`
Returns a fill copy of length `length`.

#### `slice<range<const_iterator> > sub()`
Returns a slice from this iterator to the end of the container.

#### `fill<value_type> subcpy()`
Returns a fill copy from this iterator to the end of the container.

## Examples

```c++
#include <std/ascii_stream.h>
#include <std/fill.h>

using namespace core;

int main()
{
    fill<int> f(10, 5);
    for (fill<int>::iterator i = f.begin(); i != f.end(); i++)
        cout << i.idx() << ": " << *i << endl;
    return 0;
}
```

```
0: 5
1: 5
2: 5
3: 5
4: 5
5: 5
6: 5
7: 5
8: 5
9: 5
```