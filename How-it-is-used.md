Currently (v1.0), it needs a vector of device objects that is created like:

```
GraphicsCardSupplyDepot depot;
std::vector<ClDevice> gpus = depot.requestGpus();
```

or

```
ClPlatform platform; // gets all platforms (nvidia, amd, intel, etc)
std::vector<ClDevice> device;
unsigned int n = platform.size();
for(unsigned int i=0;i<n;i++)
{
    ClDevice dev(platform.id(i)); // gets all gpus of a platform
    auto dl = dev.generate();     // creates multiple single-device instances out of a multiple-device instance
    for(auto e:dl)
       device.push_back(e);       // add to the device vector
}
```

then it is created like this:

```
// usage on VRAM
const size_t n = 1024*100000;

// less = lowers performance. more = uses more RAM.
const int maxActivePagesPerGpu = 100; 
const size_t pageSize=1024; // needs to be an exact divisor of n

VirtualMultiArray<Particle> testArray(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu);
VirtualMultiArray<int> anotherTestArray(n,device,pageSize,maxActivePagesPerGpu);
```

If sample class (Particle) costs 44 bytes per instance, then 100M elements need 4.5GB. Virtual array distributes data evenly to all graphics cards. So some asymmetric system setups may see overflowing data on one of cards to OS(Ubuntu?) paging system due to over-allocating in VRAM. I tested this only on three 2GB cards in same system. 

Device, platform, etc objects automatically release OpenCL related memory when they are out of scope, so the virtual array needs to be in their scope. "usingAllGraphicsCards" function was added to maintain scope during tests:

```
	auto f = [&](std::vector<ClDevice> device){

		// n needs to be integer multiple of pageSize !!!!
		const size_t n = 1024*10000;
		const size_t pageSize=1024;
		const int maxActivePagesPerGpu = 100;

		VirtualMultiArray<Particle> test(n,device,pageSize,maxActivePagesPerGpu);

		#pragma omp parallel for
		for(int i=0;i<n;i++)
		{
			// seamless access to i index
			// create a particle with id=i and write to array
			test.set(i,Particle(i));
		}


	};

	usingAllGraphicsCards(f);



```