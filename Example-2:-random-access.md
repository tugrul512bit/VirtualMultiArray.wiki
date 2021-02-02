This is worst case due to the randomness defeating the caching of active pages. Only 3-5 MB/s for "DoctorInfo" class below:

```
// author: huseyin tugrul buyukisik
// Virtual Object Array that uses all graphics cards in system as storage
// to achieve seamless concurrent access to all elements
// example: 4.5GB "Particle" array distributed to 3 graphics cards, each serving 1.5GB of its VRAM
//                 RAM only used for paging system, it can be altered to use more/less of it (number of active pages parameter)
// v1.0:
//		only get() set() methods, no defragmentation, no prefetching
//		array size needs to be integer multiple of page size
//		object size can be anything (4kB object size makes random access performance much better than an average SSD)
//									(44byte object needs sequential access to be fast)

#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"

// testing
#include <iostream>
#include <fstream>
#include <complex>

#include<random>
#include<atomic>


struct DoctorInfo
{
	//char autobiography[3000];
	char name[64];
	char address[128];
	char jobDescription[64];
	float skillLevel;
	//char padding[836];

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

This (with ```pageSize=1```) gets 15x more bandwidth(50MB/s in my system). Size of DoctorInfo with autobiography field is 3260 bytes and it is not an exact power of 2. Having power-of-2 sized objects is better for memory layout:

```
struct DoctorInfo
{
	char autobiography[3000];
	char name[64];
	char address[128];
	char jobDescription[64];
	float skillLevel;
	char padding[836]; <-------------- to make size 4096 bytes

	DoctorInfo(){  skillLevel=-1.0f;}

	DoctorInfo(float skill)
	{
		skillLevel=skill;
	}
};
```

Result is 77MB/s which is 54% higher than 3260-byte version despite the 25% extra data.  (```pageSize=1```)