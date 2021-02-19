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

#include<memory>
#include<dvec.h>
#include<execution>
#include<xmmintrin.h>
int main(int argC, char** argV)
{

	
	PcieBandwidthBenchmarker bench;
	GraphicsCardSupplyDepot depot;

	// n needs to be integer multiple of pageSize !!!!
	const size_t n = 1024*1000000;
	const size_t pageSize = 1024*10;
	const int maxActivePagesPerGpu = 5;

	VirtualMultiArray<unsigned char> arr(n, depot.requestGpus(), pageSize, maxActivePagesPerGpu, {5,5,5}, VirtualMultiArray<unsigned char>::MemMult::UseDefault);

	std::chrono::milliseconds t1 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
	
	#pragma omp parallel for num_threads(8)
	for (long long int i = 0; i < 8; i++)
	{
		arr.mappedReadWriteAccess(i * (n / 8), (n / 8), [&](unsigned char* ptr) {
			unsigned char * __restrict__ const ptr2 = ptr + (i * (n / 8));
			const int j0 = 0;
			const int j1 = j0 + (n / 8);

			unsigned char ptr0[16] = { 15,15,15,15,15,15,15,15,15,15,15,15,15,15,15,15 };
			unsigned char ptr1[16] = { 1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1 };
			__m128i vec0 = _mm_loadu_epi8(ptr0);
			__m128i vec1 = _mm_loadu_epi8(ptr1);
			unsigned char ctr[16] = { 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15 };
			__m128i vecI = _mm_loadu_epi8(ctr);
	
			for (int j = j0; j < j1; j+=16)
			{											
					__m128i vec = _mm_and_si128(vecI, vec0); // tmp = i&15
					_mm_storeu_epi8(ptr2 + j, vec);          // ptr2[i]=tmp
		    	                vecI = _mm_add_epi8(vecI, vec1);	// i++
					
			}		
		}, false, false, true);		
	}
	
	std::chrono::milliseconds t2 = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::system_clock::now().time_since_epoch());
	std::cout << (t2.count() - t1.count()) << "ms" << std::endl;
	std::cout << ((n * sizeof(unsigned char) * 1.0 * 1.0 / ((t2.count() - t1.count()) / 1000.0)) / 1000000.0) << "MB/s " << std::endl;

	return 0;
}
```