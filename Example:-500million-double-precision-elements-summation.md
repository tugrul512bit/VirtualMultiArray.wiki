With virtual array, this achieves ~390MB/s on development computer that has 3 pcie2.0 cards(with 4x,8x,4x lanes), staying responsive.

Using std::vector and resizing it to 4GB(development computer has 4GB RAM + 4GB swap file on Ubuntu 18.04), same code achieves 16MB/s and system becomes unresponsive due to a slow HDD.

```cpp
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"

// testing
#include <iostream>
#include<omp.h>

int main(int argC, char ** argV)
{
		GraphicsCardSupplyDepot depot;

		const size_t n = 500000000;
		const size_t pageSize=100000;
		const int maxActivePagesPerGpu = 1;

		VirtualMultiArray<double> arr(n,depot.requestGpus(),pageSize,maxActivePagesPerGpu,{50,75,75});
		//std::vector<double> arr;
		//arr.resize(n);

		std::chrono::milliseconds t1 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());

                // development machine has 8 cores, but 7 gave best results
                // due to number of async copy engines of cards and pcie specs 
		#pragma omp parallel for num_threads(7)
		for(size_t i=0;i<n;i++)
		{
			arr[i]=(double)i;
			if(i%((size_t)(n/100.0f))==0)
			{
				std::cout<<(i/(float)n)*100.0f<<"%"<<std::endl;
			}
		}

		for(int i=0;i<10;i++) std::cout<<"-------------"<<std::endl;

		double sumTotal=0;
		#pragma omp parallel for num_threads(7) reduction(+: sumTotal)
		for(size_t j=0;j<8;j++)
		{
			double sum = 0.0;
			const size_t i0 = j*(n/8);
			const size_t i1 = i0+(n/8);
			for(size_t i=i0;i<i1;i++)
			{
				double var = arr[i];
				sum += var;
				if(i%((size_t)(n/100.0f))==0)
				{
					std::cout<<(i/(float)n)*100.0f<<"%"<<std::endl;
				}
			}
			sumTotal+=sum;
		}
		std::cout<<"sum from 1 to 500000000 = "<<sumTotal<<std::endl;
		std::chrono::milliseconds t2 =  std::chrono::duration_cast< std::chrono::milliseconds >(std::chrono::system_clock::now().time_since_epoch());

		std::cout<<(t2.count()-t1.count())<<"ms"<<std::endl;
		std::cout<<((sizeof(double)*2.0*n/((t2.count()-t1.count())/1000.0))/1000000.0    )<<"MB/s "<<std::endl;

	return 0;
}
```

When object size (8 bytes for ```double``` on this test) is increased to 128kB (with only 20000-30000 elements in array), the bandwidth on same computer reaches 3500MB/s (see https://github.com/tugrul512bit/VirtualMultiArray/wiki/Example:-max-bandwidth-test-for-3-gpus).