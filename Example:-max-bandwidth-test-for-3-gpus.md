Following program uses array of objects with object size of 120KB to push pcie bridge to limits for this topology:

* card1: pcie v2.0 4x (theoretical maximum bandwidth: 2000 MB/s)
* card2: pcie v2.0 8x (theoretical maximum bandwidth: 4000 MB/s)
* card3: pcie v2.0 4x (theoretical maximum bandwidth: 2000 MB/s)

memMult parameter given to VirtualMultiArray constructor: ```{5 /* 4x pcie */, 10 /* 8x pcie */, 5 /* 4x pcie */}```

**Achieved total bandwidth: 3866 MB/s**

Due to development computer having only single channel ddr3 RAM at 1333MHz, the "Doctor" class instance construction, its movement and destruction takes some bandwidth too. Theoretical maximum bandwidth of DDR3 RAM at 1333MHz is 10600 MB/s. Even just constructing and destroying each class instance is equivalent to 5300MB/s. These operations are not for free. Both vram-pcie-ram transfers and ram-ram transfers share the same RAM bandwidth of 10600MB/s. 

Current version also supports auto-tuning multipliers(i.e. {5,10,5}) by a benchmarking class in ```#include "PcieBandwidthBenchmarker.h"``` header(https://github.com/tugrul512bit/VirtualMultiArray/wiki/Auto-tuning-combined-bandwidth). 


```cpp
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"
#include "PcieBandwidthBenchmarker.h"

// testing
#include <iostream>
#include <fstream>
#include <complex>

#include<random>
#include<atomic>
#include<omp.h>

struct DoctorInfo
{
	char autobiography[120000];
	char name[64];
	char address[128];
	char jobDescription[64];
	float skillLevel;

	DoctorInfo(){  skillLevel=0.0f;}

	DoctorInfo(float skill)
	{
		skillLevel=skill;
	}
};

int main(int argC, char ** argV)
{
	std::cout<<sizeof(DoctorInfo)<<std::endl;
		GraphicsCardSupplyDepot depot;


		// n needs to be integer multiple of pageSize !!!!
		const size_t n = 10000;
		const size_t pageSize=1;
		const int maxActivePagesPerGpu = 1;

		VirtualMultiArray<DoctorInfo> floatArray(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu,PcieBandwidthBenchmarker().bestBandwidth(10));


		#pragma omp parallel for
		for(size_t i=0;i<n;i++)
		{
			floatArray.set(i,DoctorInfo());
		}


		std::chrono::milliseconds t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
		#pragma omp parallel for num_threads(32)
		for(size_t i=0;i<32;i++)
		{
			std::random_device rd;
			std::mt19937 rng(rd());
			std::uniform_real_distribution<float> rnd(0,n-1);

			for(int j=0;j<n;j++)
				floatArray.set(rnd(rng),DoctorInfo(rnd(rng)));

			for(int j=0;j<n;j++)
			{
				DoctorInfo tmp = floatArray.get(rnd(rng));
				if(tmp.skillLevel<0.0f)
				{
					std::cout<<"error!"<<std::endl;
				}
			}
		}

		std::chrono::milliseconds t2 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
		std::cout<<(t2.count()-t1.count())<<"ms"<<std::endl;
		std::cout<<(    (n*sizeof(DoctorInfo)*8.0*2.0/((t2.count()-t1.count())/1000.0))/1000000.0    )<<"MB/s "<<std::endl;

	return 0;
}

```
