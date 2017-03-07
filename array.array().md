# [array](array)::array() <[std/array.h](https://github.com/nbingham1/stdcore/blob/master/std/array.h)>

## Construct array

Constructs an array, initializing its contents depending on the constructor version used:

```c++
// default
array()

// copy
array(const value_type &value)
array(const container_type &store)
array(const array<value_type> &store)

// range
array(iterator left, iterator right)
array(const_iterator left, const_iterator right)
array(typename container_type::iterator left, typename container_type::iterator right)
array(typename container_type::const_iterator left, typename container_type::const_iterator right)
```

### Parameters

* **value** A single value to put into the array
* **store** A container to fill the array
* **left**, **right** a range of iterators [left,right) to fill the array

### Complexity

* **default** is constant time, no allocation
* **copy** is linear time with respect to input container size, single allocation, calls container_type::size()
* **range** is linear time with respect to the input range size, single allocation, calls container_type::iterator::operator-(container_type::iterator)

### Iterator Validity

Unaffected.

### Data Races

All input elements are read, size of input container is calculated.
