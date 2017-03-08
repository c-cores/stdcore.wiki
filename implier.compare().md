# [implier](implier) operators <[std/implier.h](https://github.com/nbingham1/stdcore/blob/master/std/implier.h)>


```
operator==(implier<ktype, vtype> i0, implier<ktype, vtype> i1)
operator!=(implier<ktype, vtype> i0, implier<ktype, vtype> i1)
operator<(implier<ktype, vtype> i0, implier<ktype, vtype> i1)
operator>(implier<ktype, vtype> i0, implier<ktype, vtype> i1)
operator<=(implier<ktype, vtype> i0, implier<ktype, vtype> i1)
operator>=(implier<ktype, vtype> i0, implier<ktype, vtype> i1)

operator==(implier<ktype, vtype> i0, ktype i1)
operator!=(implier<ktype, vtype> i0, ktype i1)
operator<(implier<ktype, vtype> i0, ktype i1)
operator>(implier<ktype, vtype> i0, ktype i1)
operator<=(implier<ktype, vtype> i0, ktype i1)
operator>=(implier<ktype, vtype> i0, ktype i1)

operator==(ktype i0, implier<ktype, vtype> i1)
operator!=(ktype i0, implier<ktype, vtype> i1)
operator<(ktype i0, implier<ktype, vtype> i1)
operator>(ktype i0, implier<ktype, vtype> i1)
operator<=(ktype i0, implier<ktype, vtype> i1)
operator>=(ktype i0, implier<ktype, vtype> i1)
```

Only `i0.key` and `i1.key` are compared.