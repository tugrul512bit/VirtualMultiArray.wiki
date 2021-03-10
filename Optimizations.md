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

So, a simple dual-array usage can reduce performance of big object to 25% of its original value. To overcome this issue, relevant objects with same operation (all read-only, all write-only, not mixed) should be joined into a bigger object like this:


```
VirtualMultiArray<float> x(..),y(..),z(..); // BAD
VirtualMultiArray<Coordinate3D> xyz(..); // Good
```

But not when they trade values between neighboring pixels:

```
// Good
VirtualMultiArray<RawImageData> imgSource(..); // uniform reading
VirtualMultiArray<ProcessedImageData> imgDestination(..);  // uniform writing

// BAD
VirtualMultiArray<BothImageData> srcDst(..);  // reading invalidates writing, writing invalidates reading, through pcie which is slow
```

Since graphics cards have latency problems (not as bad as HDD but still worse than SSD), the access pattern should be as local as possible to do "tiled" computing, similar to the optimizations made for cuda/opencl kernels to be run in GPUs. So in some ways, it can be a lot faster:

```
// 1000x1000 pixels Gaussian Blur (each pixel needs 10 closest neighbor pixels values to compute blurring)

// BAD (1x1000 pixels on each object)
VirtualMultiArray<ScanLinesOfPixels> lines(1000 lines, 2 active pages..); // accesses VRAM through pcie frequently

for(int i=.. rows..)
{
   auto row = lines.get(i); // not cached
   last_row = lines.get(i-1); // not cached
   the_row_before_that = lines.get(i-2); // not cached
   ..
   ninth_row_before = lines.get(i-9) // not cached
   tenth_row_before = lines.get(i-10) // not cached
}

// Good (10x10 pixels on each object)
VirtualMultiArray<TwoDimensionalPatchesOfPixels> tiles(10000 tiles, 20 active pages..);  // rarely needs VRAM

for(int i=..)
{
   int z = zOrder[i];
   auto tile = tiles.get(z); // interior of each tile is computed for free
   // every neighbor of tile is cached as active pages if they are computed next
   // spatial locality
   for(...all 8 neighbor tiles of current tile...)
   {
        auto tile = tiles.get(z + offset2d); // all cached
   }
}
```

***

* Choosing ```numActivePage``` parameter of ```VirtualMultiArray```'s constructor as ```1``` disables LRU eviction policy and every different page access causes a page fault (pcie data transmission) per virtual gpu.

* Choosing ```numActivePage``` parameter of ```VirtualMultiArray```'s constructor between values ```2```-```12``` enables vector&sort based LRU eviction policy. This works faster than map&list version.

* Choosing ```numActivePage``` parameter of ```VirtualMultiArray```'s constructor greater than ```12``` enables map&list based LRU eviction policy so that increased cache size per virtual gpu does not increase latency much.