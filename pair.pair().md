# [pair](pair)::pair() <[std/pair.h](https://github.com/nbingham1/stdcore/blob/master/std/pair.h)>

## Construct pair

Constructs a pair, initializing its contents depending on the constructor version used:

```c++
pair()
pair(type1 f, type2 s)
```

### Parameters

* **f** An object of type1 to set **first**
* **s** An object of type2 to set **second**

### Data Races

**f** and **s** are read.
