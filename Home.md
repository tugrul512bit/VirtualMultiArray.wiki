VirtualMultiArray uses all graphics cards that support OpenCL to accomodate storage for virtual array of objects, in C++. Sometimes we don't have time to upgrade stuff or just all slots already filled and then there is that low-end graphics card doing nothing while coding. So why not leverage the economical advantages of some "virtual"ness while keeping a few write-cycles out of our SSD life span? Or just for fun? 


Anyway, on a system with just 4GB RAM (with half of it taken by developer tools, ides, etc already), responsiveness is not lost when working on 4GB "seamless" data:

```cpp

GraphicsCardSupplyDepot depot;

const size_t n = 500000000; // integer multiple of pageSize
const size_t pageSize=100000; // don't make this too big (if object size(like double here) is big too)
const int maxActivePagesPerGpu = 1; // caching per virtual gpu

// 50 opencl command queues per graphics card, interleaved on different page accesses
// supports maximum 150(50+50+50) cpu threads (but not as effective since cards have only 1-2 async copy engines)
// only 120MB RAM is used for paging (page size * sizeof(double) * (total command queues = 50+50+50))
// 4GB data stored on 3 graphics cards
VirtualMultiArray<double> arr(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu,{50,50,50});

#pragma omp parallel for
for(size_t i=0;i<n;i++) 
{ 
    arr[i]=(double)i;
}
```

it just works (for both Windows and Linux) much faster than HDD but limited by only total vram size of system. ```{50,50,50}``` integer vector elements can be tuned for data distribution ratio of graphics cards like ```{0,10,100}```, ```{1,2,1}``` etc which also equally affects bandwidth usage on cards. 1 means only 1 OpencL command queue for that card(similar to cuda-stream). { M > 1, N > 1, ..} means all cards have multiple command queues that overlap data transfers of both directions. Increasing this number makes better load balancing between elements by increasing possibility of two accessed elements going through different channels. 

some VRAM + some cpu cycles = increased SSD lifespan for repeated temporary work