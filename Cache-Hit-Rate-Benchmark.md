Active pages are updated with Least-Recently-Used eviction algorithm. This lets all recently visited pages remain in cache and be as fast as RAM or L1,L2,L3 caches depending on size of LRU cache and the access pattern.

![](https://snipboard.io/4OploW.jpg)
![](https://snipboard.io/E5zGjR.jpg)

The decrease after 100% hit ratio is caused by low-associativiy of cache. Every LRU cache in array is interleaved between pages. The less number of pages accessed repeatedly by multiple threads, the higher the page-lock contention. For single-thread, it uses full L1 cache bandwidth which is 500+MB/s when accessing only few pages repeatedly.

Benchmark code:
```cpp
#include "GraphicsCardSupplyDepot.h"
#include "VirtualMultiArray.h"
#include "PcieBandwidthBenchmarker.h"
#include "CpuBenchmarker.h"

// testing
#include <random>
#include <iostream>
#include "omp.h"
#include <fstream>

constexpr bool TEST_BANDWIDTH=true;
constexpr bool TEST_LATENCY=false;
constexpr bool testType = TEST_BANDWIDTH;

constexpr int TEST_OBJ_SIZE = 65536;

class Object
{
public:
	Object():id(-1){}
	Object(int p):id(p){}
	const int getId() const {return id;}

private:

	char data[TEST_OBJ_SIZE-sizeof(int)];
	int id;
};

int main()
{
	std::vector<int> numLRU = PcieBandwidthBenchmarker().bestBandwidth(3);
	int totalLRUs = 0;
	for(const auto& e:numLRU)
		totalLRUs += e;
	const long long pageSize = 5;
	const int pagesPerLRU = 5;
	int numElementsForAllLRUs = totalLRUs*pagesPerLRU * pageSize;
	const long long n = numElementsForAllLRUs*100;
	std::cout<<"total array size = "<<n*sizeof(Object)<<" bytes"<<std::endl;
	std::cout<<"total cache size = "<<numElementsForAllLRUs*sizeof(Object)<<" bytes"<<std::endl;
	VirtualMultiArray<Object> test(n,GraphicsCardSupplyDepot().requestGpus(),pageSize,pagesPerLRU,numLRU);


	// init
	std::cout<<"init..."<<std::endl;
	struct Graph2D
	{
		float x;
		float y;
		Graph2D():x(0),y(0){}
		Graph2D(float a, float b):x(a),y(b){}
	};
	std::vector<Graph2D> log1;
	std::vector<Graph2D> log2;
	#pragma omp parallel for num_threads(64)
	for(long long j=0;j<n;j++)
	{
			test.set(j,Object(j));
	}
	std::cout<<"...complete"<<std::endl;


	// benchmark
	for(double size = n-1; size>=2; size*=0.99)
	{

		double hitRatio = (numElementsForAllLRUs / (double)size)*(100.0);
		int numTestsPerThread = 25;
		if(hitRatio>100.0)
			numTestsPerThread*=100;
		std::string benchString;
		if(hitRatio<100.001)
		{
			benchString = std::string("hit-rate=")+std::to_string(hitRatio)+std::string("%");
		}
		else
		{
			benchString = std::string("cache size=")+std::to_string((hitRatio/100.0))+std::string("x of data set");
		}

		double seconds = 0;
		{
			CpuBenchmarker bench(64ull*numTestsPerThread * sizeof(Object),benchString);
			bench.addTimeWriteTarget(&seconds);
			#pragma omp parallel for num_threads(64)
			for(int i=0;i<64;i++)
			{
				std::random_device rd;
				std::mt19937 rng(rd());
				std::uniform_real_distribution<float> rnd(0,size);
				{

					for(int k=0;k<numTestsPerThread;k++)
					{
						int rndIndex = rnd(rng);
						Object obj = test.get(rndIndex);
						if(obj.getId()!=rndIndex)
						{
							throw std::invalid_argument("Error: index != data");
						}
					}
				}
			}
		}
		// MB/s per hit ratio
		log1.push_back(Graph2D(hitRatio,(64ull*numTestsPerThread * sizeof(Object)/seconds)/1000000.0));

		// MB/s per data set size
		log2.push_back(Graph2D(size,(64ull*numTestsPerThread * sizeof(Object)/seconds)/1000000.0));
	}

	std::ofstream logFile("logfileHitRatioVsBandwidth.txt", std::ios_base::app | std::ios_base::out);
	for(const auto& point:log1)
	{
		std::string line;
		line += std::to_string(point.x);
		line += std::string(" ");
		line += std::to_string(point.y);
		line += std::string("\r\n");
		logFile<< std::string(line);
	}
	std::ofstream logFile2("logfileDataSetSizeVsBandwidth.txt", std::ios_base::app | std::ios_base::out);
	for(const auto& point:log2)
	{
		std::string line;
		line += std::to_string(point.x);
		line += std::string(" ");
		line += std::to_string(point.y);
		line += std::string("\r\n");
		logFile2<< std::string(line);
	}
	return 0;
}

```