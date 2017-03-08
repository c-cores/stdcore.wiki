[std/fill.h](https://github.com/nbingham1/stdcore/blob/master/std/fill.h)

* [Member Types](#member-types)
* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)
    * [Utility](#utility)
    * [Iterators](#iterators)
    * [Accessors](#accessors)
    * [Slicing](#slicing)
    * [Modifiers](#modifiers)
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

## Examples

```c++
#include <std/ascii_stream.h>
#include <std/fill.h>

using namespace core;

int main()
{
    fill<int> f(10, 5);
    cout << f << endl;
    return 0;
}
```

```
{5, 5, 5, 5, 5, 5, 5, 5, 5, 5}
```