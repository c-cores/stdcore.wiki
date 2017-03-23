[std/map.h](https://github.com/nbingham1/stdcore/blob/master/std/map.h)

* [Member Functions](#member-functions)
* [Examples](#examples)

***
<pre>
template &lt;class ktype, class vtype&gt;
struct map : <a href="list">list</a>&lt;<a href="implier">implier</a>&lt;ktype, vtype&gt; &gt;
</pre>

This structure implements a mapping from keys to values. In this structure, multiple values can be mapped to the same key.

## Member Functions

```c++
map()
```
The default constructor, calls the default constructor of `list`.

```c++
iterator insert(ktype key, vtype value)
```
Places a key-value implier into the map in order sorted by the `key`.

```c++
iterator find(ktype key)
```
Returns an iterator to the first implier with the given `key`. 

```c++
vtype &operator[](ktype key)
```
Finds the value mapped to the given `key` and returns it. If there isn't one, a value is inserted with the given key using the default constructor.

## Examples

```c++
#include <std/ascii_stream.h>
#include <std/map.h>

using namespace core;

int main()
{
    map<int, int> m;
    m.insert(5, 3);
    m.insert(3, 10);
    m.insert(8, 2);
    cout << m << endl;
    return 0;
}
```
