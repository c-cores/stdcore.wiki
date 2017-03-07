# array <[std/array.h](https://github.com/nbingham1/stdcore/blob/master/std/array.h)>

`template <class value_type> struct array`

This is a dynamically allocated array structure.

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

## Structures

* [array::iterator](array_iterator)
* [array::const_iterator](array_const_iterator)

## Member Variables

* `value_type data`
* `int count`
* `int capacity`

## Member Functions

* [array()](array.array())
* [values()](array.values())
* [size()](array.size())
* [at()](array.at())
* [get()](array.get())
* [ptr()](array.ptr())
* [operator[]()](array.operator[]())
