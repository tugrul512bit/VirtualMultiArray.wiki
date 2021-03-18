With virtual array, following program (using only 8-byte sized elements) achieves 700-800 MB/s on development computer(@3.6GHz) that has 3 pcie2.0 cards(with 4x,8x,4x lanes), staying responsive.

Using std::vector and resizing it to 4GB(development computer has 4GB RAM + 4GB swap file on Ubuntu 18.04), same code achieves 16MB/s and system becomes unresponsive due to a slow HDD.

```cpp
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"
#include "CpuBenchmarker.h"
// testing
#include <iostream>
#include<omp.h>

int main(int argC, char ** argV)
{
		GraphicsCardSupplyDepot depot;

		const size_t n = 500000000;
		const size_t pageSize=25000;
		const int maxActivePagesPerGpu = 2;

		VirtualMultiArray<double> arr(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu,{32,32,32,32,32,32,32,32,32},VirtualMultiArray<double>::MemMult::UseDefault,true,true);
		//std::vector<double> arr;
		//arr.resize(n);

		{
			CpuBenchmarker bench(n*sizeof(double),"set",n);

			#pragma omp parallel for num_threads(100)
			for(size_t j=0;j<100;j++)
			{
				double sum = 0.0;
				const size_t i0 = j*(n/100);
				const size_t i1 = i0+(n/100);
				for(size_t i=i0;i<i1;i++)
				{
					arr[i] = (double)i;
				}
			}
		}


		double sumTotal=0;
		{
			CpuBenchmarker bench(n*sizeof(double),"get",n);
			#pragma omp parallel for num_threads(100) reduction(+: sumTotal)
			for(size_t j=0;j<100;j++)
			{
				double sum = 0.0;
				const size_t i0 = j*(n/100);
				const size_t i1 = i0+(n/100);
				for(size_t i=i0;i<i1;i++)
				{
					double var = arr[i];
					sum += (size_t)var;
				}
				sumTotal+=sum;
			}
		}

		std::cout<<"summation from 1 to 499999999: "<<sumTotal<<std::endl;
		std::cout<<"cache hit ratio="<<arr.getTotalCacheHitRatio()<<std::endl;

	return 0;
}


```

output:

```
set: 5386726890 nanoseconds     (bandwidth = 742.57 MB/s)      (throughput = 10.77 nanoseconds per iteration) 
get: 4758987500 nanoseconds     (bandwidth = 840.51 MB/s)      (throughput = 9.52 nanoseconds per iteration) 
summation from 1 to 499999999: 124999999750000000.00
cache hit ratio=1.00
```

When object size is increased to 128kB (with only 20000-30000 elements in array) and opencl-channel numbers are tuned (to use the card with 8x pcie better), the bandwidth on same computer reaches 3500MB/s (see https://github.com/tugrul512bit/VirtualMultiArray/wiki/Example:-max-bandwidth-test-for-3-gpus).