Since page uploads are going through pcie and pcie having a fixed minimum latency to work, it is better to do less pcie transfers for all virtual arrays. For example

class Particle
{
public:
   int buffer[1024];
}

```
VirtualMultiArray<Particle> test1(...10 elements per page);
VirtualMultiArray<int> test2(...10 elements per page);
```

Test1 and test2 will move 40kB and 40bytes repectively for every page update. If minimum pcie latency is 10 microseconds, then "int" array will have only 4MB/s in a random-access (indexing with a mersenne twister etc) scenario while "Particle" will have 4GB/s (if pcie/ram is that fast).

Also when using arrays concurrently (since its the intended usage case), every different instance of virtual array means another pcie communication contention. This means, mixing a big object with a small object reduces overall bandwidth considerably especially in case of sequential access.

```
VirtualMultiArray<Particle> test1(...10 elements per page);
VirtualMultiArray<int> test2(...10000 elements per page);

#pragma omp parallel for
for(...)
{
  test1.set(..) // 500 MB/s
}

#pragma omp parallel for
for(...)
{
  test2.set(..) // 100 MB/s
}

#pragma omp parallel for
for(...)
{
  // only half of pcie operations(not bandwidth, but ops/s) are left to test1 (250MB/s): latency=x
  // remaining time is consumed on test2 (which decreases test1's time-based-average down to 125MB/s)
  test2.set(..); test1.set(..) 
}

```

So, a simple dual-array usage can reduce performance of big object to 25% of its original value. To overcome this issue, relevant objects should be joined into a bigger object like this:


```
VirtualMultiArray<float> x(..),y(..),z(..); // BAD
VirtualMultiArray<Coordinate3D> xyz(..); // Good

// BAD
VirtualMultiArray<RawImageData> img(..); 
VirtualMultiArray<ProcessedImageData> pro(..); 

// Good
VirtualMultiArray<BothImageData> proImg(..); 
```

Since graphics cards have latency problems (although less than HDD but much more than SSD), the access pattern should be as local as possible.