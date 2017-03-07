# [pair](pair) operators <[std/pair.h](https://github.com/nbingham1/stdcore/blob/master/std/pair.h)>


```
operator==(pair<type1, type2> p1, pair<type1, type2> p2)
operator!=(pair<type1, type2> p1, pair<type1, type2> p2)
operator<(pair<type1, type2> p1, pair<type1, type2> p2)
operator>(pair<type1, type2> p1, pair<type1, type2> p2)
operator<=(pair<type1, type2> p1, pair<type1, type2> p2)
operator>=(pair<type1, type2> p1, pair<type1, type2> p2)
```

First, `p1.first` and `p2.first` are compared, then `p1.second` and `p2.second`.