This is worst case due to the random access pattern defeating the caching of active pages and object size being only 260 bytes. Only ~15 MB/s for "DoctorInfo" class below:

```cpp
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"

// testing
#include <iostream>
#include <fstream>
#include <complex>

#include<random>
#include<atomic>
#include<omp.h>

struct DoctorInfo
{
	//char autobiography[3000];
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
		const int maxActivePagesPerGpu = 5;

		VirtualMultiArray<DoctorInfo> floatArray(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu);


		#pragma omp parallel for
		for(size_t i=0;i<n;i++)
		{
			floatArray.set(i,DoctorInfo());
		}


		std::chrono::milliseconds t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
		#pragma omp parallel for
		for(size_t i=0;i<8;i++)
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

But when objects are bigger, pcie bandwidth is more efficiently used:

```
struct DoctorInfo
{
	char autobiography[3000]; <---------- extra data
	char name[64];
	char address[128];
	char jobDescription[64];
	float skillLevel;

	DoctorInfo(){  skillLevel=-1.0f;}

	DoctorInfo(float skill)
	{
		skillLevel=skill;
	}
};
```

This (with ```pageSize=1```) gets more bandwidth(~180MB/s for 2xK420 + 1xGT1030). If object size is much bigger like 128kB, then bandwidth goes up to 3.5GB/s for development computer.