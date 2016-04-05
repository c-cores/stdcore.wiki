# The Standard Core

A library for standard containers and their associated algorithms. There are three major differences between this project and the C++ Standard Library.

First, this project provides slices. These slices make the API significantly cleaner and easier to use while introducing very little overhead. 
```c++
array<int> arr = range<array<int> >(10, 0, -1);
cout << arr << endl;
reverse(arr.sub(2, 8));
cout << arr << endl;
```
```
[10 9 8 7 6 5 4 3 2 1]
[10 9 2 3 4 5 6 7 8 1]
```
Second, iterators now have full capability to modify their parent container by inserting, replacing, and removing the elements around it. 
```c++
arr.at(5).push(3, 22);
cout << arr << endl;
arr.at(3).drop(-2);
cout << arr << endl;
cout << arr.at(7).pop(-3) << endl;
cout << arr << endl;
```
```
[10 9 2 3 4 22 22 22 5 6 7 8 1]
[10 3 4 22 22 22 5 6 7 8 1]
[22 22 5]
[10 3 4 22 6 7 8 1]
```
Finally, all algorithmic functions (sort, unique, reverse, etc) can be run either in place or on a copy of the container in line.
```c++
cout << sort_quick(arr) << endl;
cout << arr << endl;
sort_quick(arr.ref());
cout << arr << endl;
```
```
[1 3 4 6 7 8 10 22]
[10 3 4 22 6 7 8 1]
[1 3 4 6 7 8 10 22]
```
