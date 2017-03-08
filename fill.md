# fill <[std/fill.h](https://github.com/nbingham1/stdcore/blob/master/std/fill.h)>

`template <class value_type> struct fill`

This structure stores a counted number of duplicate elements.

```c++
#include <std/ascii_stream.h>
#include <std/fill.h>

using namespace core;

int main()
{
    fill<int> f(0, 10);
    cout << f << endl;
    return 0;
}
```

## Member Types

* [fill::iterator](fill_const_iterator)
* [fill::const_iterator](fill_const_iterator)

## Member Variables

* `value_type value`
* `int count`

## Member Functions

* [fill()](fill.fill())
* [size()](fill.size())
* [at()](fill.at())
* [get()](fill.get())
* [operator[]()](fill.operator[]())
* [deref()](fill.deref())
* [sample()](fill.sample())
* [idx()](fill.idx())
* [front()](fill.front())
* [back()](fill.back())
* [begin()](fill.begin())
* [end()](fill.end())
* [rbegin()](fill.rbegin())
* [rend()](fill.rend())
* [sub()](fill.sub())
* [subcpy()](fill.subcpy())
* [swap()](fill.swap())
* [operator=()](fill.operator=())

## Non-Member Functions

* [compare()](fill.compare())