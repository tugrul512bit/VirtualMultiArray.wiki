This is worst case due to the randomness defeating the caching of active pages. Only 3-5 MB/s for "DoctorInfo" class below:

```
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"

// testing
#include <iostream>
#include<random>

struct DoctorInfo
{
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

int main(int argC, char ** argV)
{
		GraphicsCardSupplyDepot depot;


		// n needs to be integer multiple of pageSize !!!!
		const size_t n = 10000;
		const size_t pageSize=100;
		const int maxActivePagesPerGpu = 3;

		VirtualMultiArray<DoctorInfo> floatArray(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu);


		#pragma omp parallel for
		for(size_t i=0;i<n;i++)
		{
			floatArray.set(i,DoctorInfo());
		}
		std::random_device rd;
		std::mt19937 rng(rd());
		std::uniform_real_distribution<float> rnd(0,n-1);

		std::chrono::milliseconds t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());
		#pragma omp parallel for
		for(size_t i=0;i<n;i++)
		{
			floatArray.set(rnd(rng),DoctorInfo(rnd(rng)));
		}

		float totalSkill=0;
		#pragma omp parallel for reduction(+: totalSkill)
		for(size_t i=0;i<n;i++)
		{
			DoctorInfo val = floatArray.get(rnd(rng));
			totalSkill+=val.skillLevel;
		}
		std::chrono::milliseconds t2 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());


		std::cout<<(t2.count()-t1.count())<<"ms"<<std::endl;
		std::cout<<(    (n*sizeof(DoctorInfo)*2/((t2.count()-t1.count())/1000.0))/1000000.0    )<<"MB/s "<<std::endl;
		std::cout<<"Combined skills of all doctors: "<<totalSkill<<std::endl;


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