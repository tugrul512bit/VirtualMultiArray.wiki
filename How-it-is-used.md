Currently (v1.0), it needs a vector of device objects that is created like:

```
ClPlatform platform;
std::vector<ClDevice> device;
unsigned int n = platform.size();
for(unsigned int i=0;i<n;i++)
{
    ClDevice dev(platform.id(i));
    auto dl = dev.generate();
    for(auto e:dl)
    device.push_back(e);
}
```

then it is created like this:

```
const size_t n = 1024*100000;
const size_t pageSize=1024;
const int maxActivePagesPerGpu = 100;

VirtualMultiArray<Particle> test(n,device,pageSize,maxActivePagesPerGpu);
```

If sample class (Particle) costs 44 bytes per instance, then 100M elements need 4.5GB. Virtual array distributes data evenly to all graphics cards. So some asymmetric system setups may see overflowing data on one of cards to OS(Ubuntu?) paging system due to over-allocating in VRAM. I tested this only on three 2GB cards in same system. 