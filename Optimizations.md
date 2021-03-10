Since page uploads are going through pcie and pcie having a fixed minimum latency to work, it is better to do less pcie transfers for all virtual arrays. For example

```
class Particle
{
public:
   int buffer[1024];
}


VirtualMultiArray<Particle> test1(...10 elements per page);
VirtualMultiArray<int> test2(...10 elements per page);
```

Test1 and test2 will move 40kB and 40bytes repectively for every page update. If minimum pcie latency is 10 microseconds, then "int" array will have only 4MB/s in a random-access (indexing with a mersenne twister etc) scenario while "Particle" will have 4GB/s (if pcie/ram is that fast). 

***

### Bandwidth Optimizations
* With 8 logical cores on a math-heavy problem, up to 64 (openmp,std::thread, etc) threads can be used to hide i/o latencies. Once a thread starts waiting for VRAM data, it yields execution to another thread so that math-compute can continue. This is automatically handled by event-based waiting instead of clFinish command for opencl so that different vendors(nvidia/amd/intel) with different clFinish waiting policy(spin-wait vs idle-wait) can reach same performance.


### Latency Optimizations
* When virtual array is used as linear-streaming-only, it doesn't need caching. Setting ```numActivePage=1``` disables caching so that each element can be accessed quicker.


***

* Choosing ```numActivePage``` parameter of ```VirtualMultiArray```'s constructor as ```1``` disables LRU eviction policy and every different page access causes a page fault (pcie data transmission) per virtual gpu.

* Choosing ```numActivePage``` parameter of ```VirtualMultiArray```'s constructor between values ```2```-```12``` enables vector&sort based LRU eviction policy. This works faster than map&list version.

* Choosing ```numActivePage``` parameter of ```VirtualMultiArray```'s constructor greater than ```12``` enables map&list based LRU eviction policy so that increased cache size per virtual gpu does not increase latency much.