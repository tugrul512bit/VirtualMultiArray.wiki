With below methods, any number of elements can be written-to and read-from virtual array. This avoids more of locking latency and increases average bandwidth compared to reading/writing elements one by one.

```cpp
std::vector<Obj> vec;
vec.push_back(Obj(1));
vec.push_back(Obj(1));

// write all vector elements to vArray starting from 500th index of vArray
vArray.writeOnlySetN(i,vec);

// reading same 2 elements back
std::vector<Obj> result = vArray.readOnlyGetN(i,2)

// write only last element of vector to vArray
vArray.writeOnlySet(i,vec,1 /* vector index */, 1 /* number of elements to write */)
```

## Consistency

- Concurrent (non-overlapping) bulk write + bulk write: consistent
- Concurrent (overlapping or not) bulk read + bulk read: no problem
- Concurrent (overlapping) bulk write + read: explicit thread-safety needed
- Concurrent (overlapped) bulk write + bulk write: explicit thread-safety needed

A bulk read/write operation may span over multiple pages and this causes multiple page-in/page-out operations to graphics cards. This means atomicity is not preserved outside a page. Still all elements in one page always updated atomically (due to page-lock mechanism) but multiple pages are not synchronized with each other during bulk r/w. User needs to do either non-overlapped bulk operations (with or without bulk/scalar other operations).

If bulk reads are perfectly matching with paging (start index = index % pageSize, range = pageSize), then there is no need to do any explicit thread-safety. 

Bulk region can be any sized with any range but their methods are single-threaded so using too small page-size and too big bulk region creates too many recursion steps of methods. Since it is **tail-recursion**, C++ compiler (g++, visual C++, ...) can optimize it. Another side-effect of bulk operation is "diminishing returns". Too big bulk means very little multi-threading. Too small bulk means approaching to scalar get/set performance (which is low for scalar elements like char,int,double).