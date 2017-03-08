[std/pair.h](https://github.com/nbingham1/stdcore/blob/master/std/pair.h)

* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)
* [Non-Member Variables](#non-member-variables)
    * [Comparison](#comparison)

***
`template <class type1, class type2> struct pair`

Contains two values of different types to facilitate comparison, search, and sorting.

## Member Variables
* `type1 first`
* `type2 second`

## Member Functions
### Constructor
Constructs a pair, initializing its contents depending on the constructor version used.
#### `pair()`
is the default constructor, calling the default constructors of `first` and `second`.

#### `pair(type1 f, type2 s)`
sets `first` to `f` and `second` to `s`.

## Non-Member Functions
### Comparison
#### pair/pair
```c++
operator==(pair<type1, type2> p1, pair<type1, type2> p2)
operator!=(pair<type1, type2> p1, pair<type1, type2> p2)
operator<(pair<type1, type2> p1, pair<type1, type2> p2)
operator>(pair<type1, type2> p1, pair<type1, type2> p2)
operator<=(pair<type1, type2> p1, pair<type1, type2> p2)
operator>=(pair<type1, type2> p1, pair<type1, type2> p2)
```
Compares two pairs by comparing `first` followed by `second`.
