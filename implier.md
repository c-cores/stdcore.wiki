[std/implier.h](https://github.com/nbingham1/stdcore/blob/master/std/implier.h)

* [Member Variables](#member-variables)
* [Member Functions](#member-functions)
    * [Constructor](#constructor)
* [Non-Member Variables](#non-member-variables)
    * [Comparison](#comparison)

***
`template <class ktype, class vtype> struct implier`

Contains a key and value of different types to facilitate comparison, search, and sorting of mapped elements.

## Member Variables
* `ktype key` is used to index value
* `vtype value`

## Member Functions
### Constructor
Constructs a pair, initializing its contents depending on the constructor version used.
* `implier()` is the default constructor, calling the default constructors of `key` and `value`.
* `implier(ktype k, vtype v)` sets `key` to `k` and `value` to `v`.

## Non-Member Functions
### Comparison
Compares two impliers by comparing their `key` member variables.
* `operator==(implier<ktype, vtype> i0, implier<ktype, vtype> i1)`
* `operator!=(implier<ktype, vtype> i0, implier<ktype, vtype> i1)`
* `operator<(implier<ktype, vtype> i0, implier<ktype, vtype> i1)`
* `operator>(implier<ktype, vtype> i0, implier<ktype, vtype> i1)`
* `operator<=(implier<ktype, vtype> i0, implier<ktype, vtype> i1)`
* `operator>=(implier<ktype, vtype> i0, implier<ktype, vtype> i1)`

Compare an implier's `key` to another key of the same type.
* `operator==(implier<ktype, vtype> i0, ktype i1)`
* `operator!=(implier<ktype, vtype> i0, ktype i1)`
* `operator<(implier<ktype, vtype> i0, ktype i1)`
* `operator>(implier<ktype, vtype> i0, ktype i1)`
* `operator<=(implier<ktype, vtype> i0, ktype i1)`
* `operator>=(implier<ktype, vtype> i0, ktype i1)`
* `operator==(ktype i0, implier<ktype, vtype> i1)`
* `operator!=(ktype i0, implier<ktype, vtype> i1)`
* `operator<(ktype i0, implier<ktype, vtype> i1)`
* `operator>(ktype i0, implier<ktype, vtype> i1)`
* `operator<=(ktype i0, implier<ktype, vtype> i1)`
* `operator>=(ktype i0, implier<ktype, vtype> i1)`