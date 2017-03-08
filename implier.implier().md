# [implier](implier)::implier() <[std/implier.h](https://github.com/nbingham1/stdcore/blob/master/std/implier.h)>

## Construct implier

Constructs an implier, initializing its contents depending on the constructor version used:

```c++
implier()
implier(ktype k, vtype v)
```

### Parameters

* **k** An object of ktype to set **key**
* **v** An object of vtype to set **value**

### Data Races

**k** and **v** are read.
