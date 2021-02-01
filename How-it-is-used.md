Currently (v1.0), it needs a vector of device objects that is created like:

```
GraphicsCardSupplyDepot depot;
std::vector<ClDevice> gpus = depot.requestGpus();
```

then it is used like this:

```
// usage on VRAM
const size_t n = 1024*100000;

// less = lowers performance. more = uses more RAM.
const int maxActivePagesPerGpu = 100; 
const size_t pageSize=1024; // needs to be an exact divisor of n

VirtualMultiArray<Particle> testArray(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu);
VirtualMultiArray<int> anotherTestArray(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu);
```

If sample class (Particle) costs 44 bytes per instance, then 100M elements need 4.5GB. Virtual array distributes data evenly to all graphics cards. So some asymmetric system setups may see overflowing data on one of cards to OS(Ubuntu?) paging system due to over-allocating in VRAM. I tested this only on three 2GB cards in same system. 

Device, platform, etc, all OpenCL-related objects automatically release memory when they are out of scope, so the virtual array needs to be in scope of GraphicsCardSupplyDepot object.